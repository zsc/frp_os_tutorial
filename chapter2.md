# 第 2 章：FRP 基础与内核态实现约束

## 2.1 开篇：思维模式的倒转

在传统操作系统开发中，我们习惯于**指令式编程（Imperative Programming）**。思维模式是：“CPU 现在在哪里？下一步执行哪条指令？锁在哪里？谁在持有数据？”这是一种以**控制流（Control Flow）**为中心的视角。

而在 Functional Reactive Programming (FRP) 重构的操作系统中，思维模式必须倒转：**“数据从哪里产生？它要流向哪里？谁对这个数据的变化感兴趣？”** 这是一种以**数据流（Dataflow）**为中心的视角。

本章是全书的理论基石。我们将建立一套通用的词汇表，并在“内核态”这个对资源极度敏感的严苛环境中，重新定义这些词汇的实现方式。我们不仅要学习 FRP，还要学习**Zero-Cost FRP**——一种没有垃圾回收（GC）、没有动态内存分配、甚至没有深层栈调用的反应式编程。

**学习目标：**
1.  **原语映射**：深刻理解 Signal（连续信号）与 Stream（离散事件流）与物理硬件特性的对应关系。
2.  **内核约束**：掌握在禁止 `malloc` 和栈空间仅 4KB 的环境下，如何实现流式处理。
3.  **算子语义**：将内核常见模式（如 NAPI 轮询、锁等待、协议栈解析）映射为标准 FRP 算子。
4.  **背压模型**：理解内核稳定性之源——如何在 Push 和 Pull 之间建立弹性的背压机制。

---

## 2.2 核心模型：时间与变化

在 FRP 内核中，静态的数据是不存在的，存在的只有“随时间变化的值”。

### 2.2.1 两大支柱：Stream vs Signal

任何操作系统内的实体都可以归类为以下两种形态之一：

#### 1. Event Stream (散事件流)
*   **定义**：一个随时间发生的**离散**事件序列。
*   **数学语义**：`Stream<T> = [(t1, v1), (t2, v2), ...]`，其中 `t` 是单调递增的。
*   **内核映射**：
    *   **中断**：`Stream<IRQ>`（硬件产生的瞬间脉冲）。
    *   **网络包**：`Stream<Packet>`（到达网卡的帧）。
    *   **按键**：`Stream<KeyCode>`（按下/抬起）。
    *   **页错误**：`Stream<PageFault>`（异常发生的那一刻）。
*   **关键特性**：你无法“查询”一个流的当前值，你只能“响应”它的下一次发生。

#### 2. Signal / Behavior (连续信号)
*   **定义**：一个随时间**连续**变化的值。
*   **数学语义**：`Signal<T> = Time -> T`。在任意时刻 `t`，都有一个确定的值。
*   **内核映射**：
    *   **系统负载**：`Signal<LoadAvg>`。
    *   **内存水位**：`Signal<FreePages>`。
    *   **TCP 状态**：`Signal<TcpState>` (LISTEN -> SYN_RCVD -> ESTABLISHED)。
    *   **设备电源态**：`Signal<PowerState>` (D0, D1, D3)。
*   **关键特性**：总是有一个“当前值”。它通常由 Stream 经过处理（累积）而来。

**ASCII 图解：Stream 与 Signal 的转换**

```text
[转换关系：Stream --(scan)--> Signal --(sample)--> Stream]

1. Stream (Source): 键盘按键流 (Stream<Char>)
   Events:      ---'a'-------'b'-----------'backspace'----> Time

2. Operator:    scan((buffer, char) => logic(buffer, char))

3. Signal:      当前行缓冲区内容 (Signal<String>)
   Value:       "" "a"       "ab"          "a"            (连续状态)
                ^  ^         ^             ^
   (状态在两个事件之间是保持不变的 / Continuous hold)

4. Operator:    sample(TimerStream(1s))  <-- 定时器采样

5. Stream (Sink): 自动保存流 (Stream<String>)
   Events:      ---------------------------"a"------------> Time
```

### 2.2.2 交互模式：Push vs Pull

在内核设计中，区分推（Push）和拉（Pull）决定了系统的延迟和吞吐特性

| 模式 | 驱动力 | 数据流向 | 典型场景 | FRP 对应物 | 优缺点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Push** | **生产者** | 上游 -> 下游 | 中断、硬件事件、Panic | `Observable` / `Subject` | **低延迟**，但容易淹没消费者（需要背压）。 |
| **Pull** | **消费者** | 下游 <- 上游 | `read()` 系统调用、轮询 | `Iterable` / `Future` | **可控性强**，但可能导致空转或阻塞等待。 |

**Rule of Thumb (经验法则)**：
> **内核是推拉转换器**。
> 硬件侧通常是 **Push** (中断)；应用侧通常是 **Pull** (系统调用)。
> 反应式内核的任务是建立一个中间层（Buffer/Queue/Reactor），将硬件的 Push 转换为应用的 Pull，或者在 Async I/O 场景下，将硬件的 Push 路由到应用的 Push (回调/Signal)。

---

## 2.3 内核态 FRP 的三大实现约束

这是本教程与普通 RxJava/RxJS 教程最大的不同点。在内核中，我们不仅要正确，还要“活下来”。

### 2.3.1 零分配原则 (The Zero-Allocation Rule)

**问题**：在常规 FRP 中，每产生一个事件通常意味着 `new Event(data)`。在内核中断上下文（ISR），动态内存分配（`kmalloc`）不仅慢，而且可能被禁止（因为可能导致睡眠或锁竞争），甚至导致碎片化。

**解决方案：侵入式流 (Intrusive Streams) 与 环形对象池**

1.  **侵入式数据结构**：
    事件数据结构本身包含了链表节点指针。数据就是节点，不需要额外的包装器（Wrapper）。
    *   *传统*：`List<Node<Packet>>`
    *   *内核 FRP*：`Packet { data, next_observer_ptr }`

2.  **静态拓扑 (Static Topology)**：
    很多流的结构（算子连接图）在启动时（Boot time）或驱动加载时就固定了。这允许我们预分配所有算子所需的内存，运行时零分配。

3.  **对象池 (Ring Buffer / Slab)**：
    对于高频事件（如网络包），使用预分配的 Ring Buffer。事件的生产只是移动读写指针，不涉及内存分配。

### 2.3.2 栈空间保护 (Stack Safety)

**问题**：FRP 鼓励链式调用：`source.map().filter().scan().subscribe()`。这在机器码层面是一层套一层的函数调用。内核栈通常只有 4KB~8KB。一个深层的流处理链加上中断嵌套，极易引发 **Kernel Stack Overflow**，导致系统崩溃。

**解决方案：蹦床调度 (Trampolining) 与 延续传递 (CPS)**

不要直接递归调用 `next.onNext()`。
*   **同步蹦床**：算子返回一个“任务”，主循环在一个平坦的栈上依次执行这些任务。
    ```text
    Stack Frame: [ Main Loop ]  <-- 只有一层深度
                      |
           1. Pop Task -> Exec Map Operator -> Push Filter Task
                      |
           2. Pop Task -> Exec Filter Operator -> Push Scan Task
    ```
*   **异步边界**：在长链条中间插入 `observeOn(WorkQueue)`。当前的 ISR 栈在将数据推入队列后立即返回，剩余的处理由内核线程在新的栈底接手。

### 2.3.3 时间与时钟 (Time & Clocks)

**问题**：内核无法像用户态那样简单地调用 `setTimeout`，因为内核本身就是实现 `setTimeout` 的人。

**解决方案：分层时间轮 (Hierarchical Timing Wheels)**

*   内核 FRP 的 `timer` 算子必须直接基于硬件时钟（TSC/APIC）。
*   必须区分 **Wall Clock Time** (墙上时间，会跳变，受 NTP 影响) 和 **Monotonic Time** (单调时间，用于度量间隔)。
*   流的重放测试依赖于 **Virtual Time** (虚拟时间)，这允许我们在几毫秒内模拟系统运行数天的行为。

---

## 2.4 通用算子在 OS 中的语义

我们将常用的函数式算子映射到操作系统原语：

| 算子 (Operator) | 逻辑语义 | 操作系统隐喻 (OS Metaphor) | 实现注意事项 |
| :--- | :--- | :--- | :--- |
| `map` | 1对1变换 | **协议解包**：EthFrame -> IPPacket | 必须是纯函数，无副作用，无锁。 |
| `filter` | 1对0/1 | **防火墙 / 权限检查**：丢弃非法包 | 这里的逻辑必须极快，避免阻塞热路径。 |
| `merge` | 多对1 | **中断控制器 / 多路复用**：多个源汇入单一处理流 | 需处理并发，必须由原子操作或自旋锁保护。 |
| `switchLatest` | 切换 | **上下文切换 (Context Switch)**：关注点转移到新进程 | 也就是“抢占”。旧流被挂起或取消，新流接管 CPU。 |
| `combineLatest` | 状态同步 | **依赖检查**：(Socket就绪, 缓冲区有空, 获得锁) -> 可写 | 避免“中间态抖动” (Glitch)。 |
| `zip` | 配对 | **指令流水线**：取指 + 取数 -> 执行 | 严格等待两个流的数据都到达，可能引入延迟。 |
| `scan` | 累积状态 | **TCP 状态机 / 文件偏移量** | 这是 Stream 转 Signal 的核心。状态存储需考虑一致性。 |
| `throttle` | 节流 | **中断缓和 (Interrupt Coalescing)** | 防止中断风暴 (Interrupt Storm)。 |
| `distinctUntilChanged` | 去重 | **边缘触发 (Edge Triggered)** | 只在电平翻转时通知，模拟 epoll 的 ET 模式。 |
| `retry` | 错误恢复 | **驱动复位 / 重新挂载** | 需要指数退避策略，防止死循环。 |

---

## 2.5 背压 (Backpressure)：内核的生死线

在 UI 编程中，背压处理不好只是界面卡顿；在内核中，背压处理不好意味着 **OOM (Out of Memory)** 或 **死锁**。

### 2.5.1 拉式背压 (Pull-based / Request-n)
消费者显式告诉生产者：“给我 N 个数据”。
*   **场景**：用户态 `read(buf, 1024)`。
*   **FRP 实现**：内核流不主动 Push，而是注册一个 `Availability Signal`。只有当用户态发出 Pull 请求（Credit），内核才从网卡 Ring Buffer 搬运数据。

### 2.5.2 推式背压 (Push-based / Feedback)
生产者太快，消费者处理不过来。
*   **策略 A: Drop (丢弃)**
    *   *场景*：UDP 包，实时视频流。缓冲区满即丢弃最新或最旧的数据。
    *   *算子*：`onBackpressureDrop`。
*   **策略 B: Buffer (缓冲)**
    *   *场景*：短暂的流量突发。
    *   *风险*：必须有硬性上限（Bounded Buffer），否则耗尽内核内存。
*   **策略 C: Feedback (反馈控制)**
    *   *场景*：TCP 流量控制。
    *   *机制*：下游处理变慢 -> `Window Size Signal` 变小 -> 上游发送速率降低 -> 最终源头（对端主机）降低发送速率。这是**跨网络节点的反应式背压**。

---

## 2.6 本章小结

1.  **思维转换**：从控制流（Instruction Pointer）转向数据流（Event Propagation）。
2.  **两大支柱**：**Stream** 处理离散中断与事件，**Signal** 管理资源状态与配置。
3.  **生存法则**：内核态 FRP 必须是 **Zero-Allocation**（使用对象池/侵入式结构）和 **Stack-Safe**（使用蹦床/异步边界）。
4.  **算子即组件**：操作系统的许多经典机制（如防火墙、调度器、协议栈）本质上就是 filter、switchLatest 和 scan 算子的组合。
5.  **背压至上**：没有背压机制的流处理在内核中是不可接受的，必须明定义 Drop、Buffer 或 Feedback 策略。

---

## 2.7 练习题

### 基础题 (熟悉概念)

**Q1: 建模练习**
请将以下 Linux 内核概念映射为 FRP 原语（Stream, Signal 或 Operator），并解释原因。
1.  `/proc/meminfo` 中的 `MemFree` 数值。
2.  `epoll_wait` 返回的就绪事件列表。
3.  `OOM Killer` (当内存不足时杀掉进程的机制)。
4.  自旋锁 (Spinlock)。

<details>
<summary>点击查看参考答案</summary>

1.  **Signal**。这是一个随时间连续变化的数值状态，随时可采样。
2.  **Stream**。这是一系列离散的通知事件，告诉应用程序“现在”可以读写了。
3.  **Operator / Effect**。这类似于一个带有条件的 `Action`，监听内存压力 Signal，当阈值触发时执行副作用（Kill）。
4.  **Operator (gate/filter)**。自旋锁在 FRP 中可以看作是一个 `gate` 算子，只有当锁状态 Signal 为 Free 时，才允许数据流通过，否则阻塞或重试。
</details>

**Q2: Hot vs Cold**
在设备驱动开发中，硬件中断源（如鼠标中断）应该是 Hot Observable 还是 Cold Observable？为什么？如果你错误地把它当成了另一种，会发生什么？

<details>
<summary>点击查看参考答案</summary>

**Hot Observable (Multicast)**。
*   **原因**：无论操作系统是否在监听，物理动作（移动鼠标）都在发生，硬件都在产生电信号。这是生产者主导的。
*   **错误后果**：如果你把它建模为 Cold（每个订阅者触发一次独立的“生产”），那么当你即想记录鼠标轨迹（Log Stream）又想控制光标（Cursor Stream）时，两次 `subscribe` 可能会导致驱动尝试初始化硬件两次，或者导致状态不一致（一个流收到了数据，另一个没收到）。
</details>

**Q3: 算子组合**
你需要实现一个功能：当 CPU 温度（Signal A）超过 80度 且 持续时间超过 5秒 时，触发降频事件。请列出你会用到的 2-3 个算子。

<details>
<summary>点击看参考答案</summary>

1.  `map`: 将温度数值转换为布尔值 (temp > 80)。
2.  `debounce` 或 `window`: 用于处理“持续时间”概念，过滤掉短暂的尖峰。
    *   *更精确的做法*：`signal.filter(t => t > 80).debounce(5s)` (如果 debounce 语义是稳定后才发射)。
    *   *或者*：`sample(timer)` 配合 `scan` 计数器。
</details>

**Q4: 内存约束**
为什么在中断处理函数的流中不能使用 `new Packet()`？请列出两个具体原因。

<details>
<summary>点击查看参考答案</summary>

1.  **性能与确定性**：堆分配器算法通常复杂度不确定，且开销较大，不适合纳秒级的中断响应。
2.  **休眠与死锁**：通用的 `kmalloc` (GFP_KERNEL) 可能会在内存不足时让当前线程休眠以等待页面回收，而在 ISR 中休眠是严厉禁止的（会导致系统死锁）。即使是 `GFP_ATOMIC` 也有失败风险。
</details>

### 挑战题 (深入思考)

**Q5: 优先级反转 (Priority Inversion)**
假你有一个高优先级的流（实时音频）和一个低优先级的流（网络日志），它们通过 `merge` 合并进入同一个处理队列。如果队列满了，且采用“尾部丢弃”策略，会发生什么？如何用 FRP 的方式重新设计以避免此问题？

<details>
<summary>点击查看参考答案</summary>

**问题**：低优先级的日志大量产生，填满了队列。高优先级的音频数据到达时，因为队列满被丢弃，或者排在大量日志后面等待处理（延迟过大）。这是优先级反转的一种形式。
**FRP 设计方案**：
1.  **多队列合并 (Priority Merge)**：不使用标准的 FIFO `merge`。实现一个 `priorityMerge` 算子，内部维护多个优先级的缓冲区。下游拉取时，总是先清空高优先级缓冲。
2.  **背压传播 (Selective Backpressure)**：当队列将满时，向低优先级流的上游发送“暂停/丢弃”信号，但保留高优先级流的 Credit。
</details>

**Q6: 数据依赖死锁**
虑流 A 依赖流 B 的数据，流 B 依赖流 A 的数据（比如 TCP 握手确认）。在同步 FRP 实现中，这会导致无限递归。在异步实现中，如果他们共享同一个大小为 1 的线程池，会发生什么？如何打破？

<details>
<summary>点击查看参考答案</summary>

**后果**：死锁 (Deadlock)。线程正在处理流 A 的事件，等待流 B 的结果；但流 B 的任务在队列中排队，无法获得线程执行权，因为线程被流 A 占用了。
**解决方案**：
1.  **拓扑排序**：在构建期检测循环依赖并报错。
2.  **delay 算子**：在闭环中强制插入一个 `delay(0)` 或 `yield`，将任务重新排队，允许调度器介入。
3.  **专用线程池**：为不同的子系统（或依赖层级）分配独立的执行资源。
</details>

**Q7: 中断风暴处理**
设计一个 FRP 管道来处理网卡中断。要求：
1. 正常负载下，每个中断处理一个包。
2. 高负载下（中断频率 > 10k/s），自动切换为“轮询模式”（Polling），每 10ms 处理一批包，屏蔽中断。
3. 负载降低后，切回中断模式。
请描述数据流图和所需的关键算子。

<details>
<summary>点击查看参考答案</summary>

这本质上是 Linux NAPI 的 FRP 化。
**流图设计**：
1.  `IntStream` (中断流) -> `scan` (统计频率)。
2.  `ModeSignal` (模式信号)：由频率派生。Freq > Threshold ? Polling : Interrupt。
3.  `PacketStream` = `ModeSignal`.`switchMap`(mode => {
    if (mode == Interrupt) return `IntStream`.map(read_one_packet);
    if (mode == Polling) return `TimerStream(10ms)`.map(read_batch_packets);
    })
**关键点**：`switchMap` 是核心，它能在两种上游源之间无缝切换。当切换到 Polling 时，副作用（Effect）要包含“关闭网卡硬件中断”。
</details>

**Q8: 资源清理 (RAII in Async Streams)**
在 C/Rust 等无 GC 语言中，如果一个流中途出错 (Error) 或被取消 (Unsubscribe)，如何保证流中间缓存的数据（未发送的 `sk_buff`）被正确释放？

*提示：FRP 库通常提供 `onDispose` 或 `using` 算子。*

<details>
<summary>点击查看参考答案</summary>

必须实现**确定性的生命周期管理**。
1.  **下游负责制**：所有传递的数据包的所有权（Ownership）随流流动。如果算子丢弃一个包，算子负责释放。
2.  **Tear-down 钩子**：流必须支持 `finally` 或 `onDispose` 回调。当流因任何原因终止时，框架逆向遍历订阅链，调用清理钩子。
3.  **Scope Guard**：使用 Rust 的 `Drop` trait 或 C++ 的 RAII 对象。只要流对象本身被销毁，其持有的缓冲区自动释放。
</details>

---

## 2.8 常见陷阱与错误 (Gotchas)

1.  **The "Glitch" (瞬间状态不一致)**
    *   *场景*：`A` 是基础信号。`B = A + 1`, `C = A * 2`, `D = B + C`。当 `A` 变化时，如果系统先计算 `B` 再计算 `D`，此时 `D` 使用了新的 `B` 和旧的 `C`，计算出一个瞬间的错误值，直到 `C` 更新并发 `D` 再次计算。
    *   *内核风险*：如果 `D` 是内存访问权限掩码，这个瞬间的错误值可能导致内核 Panic 或安全漏洞。
    *   *对策*：必须使用支持 **Transactional Propagation** (事务性传播) 或 **Push-Pull Glitch Freedom** 的 FRP 引擎。

2.  **Zombie Subscriptions (僵尸订阅)**
    *   *场景*：一个短命的进程订阅了一个长命的系统全局事件（如 CPU 变频通知），但在进程销毁时忘记 `unsubscribe`。
    *   *风险*：全局流持有已销毁进程的回调指针。下一次事件触发时，内核跳转到野指针，立即崩溃（Use-After-Free）。
    *   *对策*：**Subscription Handle** 必须绑定到进程/对象的生命周期上，利用析构函数自动退订。

3.  **Hidden Blocking (隐式阻塞)**
    *   *场景*：在流的 `map` 函数中调用了获取互斥锁（Mutex）的代码。
    *   *风险*：FRP 的高并发性依赖于非阻塞操作。如果在流处理管道中阻塞，可能会阻塞整个调度器线程，导致所有共享该线程的流都饥饿。
    *   *对策*：流算子内部只能使用 `TryLock`。如果锁不可用，应该返回一个指示“稍后重试”的状态，或者将事件重新排队，而不是休眠等待。
