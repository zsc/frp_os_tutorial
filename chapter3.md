# 第 3 章：操作系统基础回顾与“可重构点”清单

## 3.1 开篇：控制流 vs 数据流的视角转换

在开始编写代码之前，我们需要进行一场思维手术。传统操作系统设计（如 UNIX/Linux, Windows NT）是基于**控制流（Control Flow）**的：
*   “当发生 A 时，调用函数 B，修改全局结构体 C，然后返回。”
*   这种模式在并发环境下极其脆弱，因为全局状态 `C` 需要复杂的锁机制保护。

我们将采用**数据流（Dataflow）**视角：
*   “A 是一个事件流。B 是一个变换算子。C 是由 A 经过 B 变换后导出的派生状态。”
*   **核心心法**：在 FRP 内核中，**没有“被动调用”，只有“主动订阅”**。

**章学习目标**：
1.  **解剖**：将 OS 的核心子系统（中断、调度、内存、I/O）拆解为事件源（Sources）和状态信号（Signals）。
2.  **映射**：建立一张从 `task_struct`/`interrupt_handler` 到 `Stream<State>`/`Event<IRQ>` 的对照表。
3.  **评估**：识别出哪些组件最适合 FRP 化（高收益区），哪些组件是硬骨头（深水区）。

---

## 3.2 启动与特权级：系统的“初始化流”

OS 的启动通常是一次性的线性过程，但也可以看作是系统状态从“混沌”收敛到“有序”的**Behavior**变化。

### 3.2.1 Bootloader -> Kernel -> User
传统 OS 启动是一系列函数调用的链条。在 FRP 视角下，启动是**环境（Context）的逐步丰富**。

*   **Phase 0 (Real Mode)**: `Context = { CPU: 16bit, RAM: Low 1MB }`
*   **Phase 1 (Protected Mode)**: `Context = { CPU: 32bit, Paging: Off }`
*   **Phase 2 (Kernel Init)**: 此时，第一个永不结束的流 `SystemClockStream` 被创建。
*   **Phase 3 (User Space)**: `init` 进程启动，标志着 `UserSpaceReady` 信号翻转为 `True`。

**重构点**：
将启动过程建模为**依赖图（Dependency Graph）**的解析。设备驱动的初始化不再是硬编码的顺序，而是基于“资源发现事件”的响应式加载。
> *“PCI 总线上发现了网卡” -> (触发) -> “加载网卡驱动算子”*

---

## 3.3 中断与异常：万物之始 (The Primordial Streams)

中断是 FRP 内核的**根本驱动力**。没有中断，FRP 内核就是一潭死水。

### 3.3.1 硬件中断 (IRQ)：离散事件流
在 Linux 中，中断处理分为 Top Half (关中断，快) 和 Bottom Half (开中断，慢)。
FRP 天然契合这种模式，但更加优雅：

*   **Top Half = Source**：极简的汇编桩代码。只做一件事：读取硬件寄存器，打包成一个不可变对象 `Event<IRQ>`, 推入总线。
*   **Bottom Half = Pipeline**：订阅该事件流的算子链。

```text
       [Hardware]
           | (Electric Signal)
           v
    [ CPU Interrupt Gate ]  <-- 极简汇编 (Top Half)
           |
           +--->  Create Immutable Event(Timestamp, Data)
           |
           v
    [ Kernel Event Bus ]    <-- 调度边界
           |
    +------+------+
    |             |
[Driver A]   [Scheduler]    <-- 反应式处理 (Bottom Half)
```

### 3.3.2 异常 (Faults) 与 陷入 (Traps)
*   **Fault (如 Page Fault)**：这是**系统反压 (Backpressure)** 的一种极端形式。CPU 说：“我没法继续处理这个指令流了，除非你给我数据。”
*   **Trap (如 Syscall)**：这是用户态向内核态发送的**消息 (Message)**。

**Rule of Thumb #1**：不要在中断上下文（Source 端）做任何逻辑判断，只做数据提取（Capture）。逻辑全部后置。

---

## 3.4 系统调用：同步后的异步真身

系统调用本质上是一个**RPC（远程过程调用）**，从 Ring 3 调用 Ring 0。

### 3.4.1 传统路径 vs FRP 路径
*   **传统**：`read()` -> `INT 0x80` -> `sys_read` -> 发现无数据 -> `current->state = TASK_INTERRUPTIBLE` -> `schedule()`。
    *   痛点：隐式的控制流跳转，难以追踪“是谁让我睡着的”。
*   **FRP**：系统调用接口是一个 **`Request/Response Stream`**。
    *   用户进程发出 `Request<Read>`。
    *   内核将该请求变换为 `DiskIORequest`。
    *   **关键点**：内核**不阻塞**。内核只是记录下“当磁盘流吐出数据时，将数据发给这个进程的 Response 流”。

### 3.4.2 ABI 边界
我们无法改变现有的 CPU 架构（寄存器传参），但在内核入口处，我们应立即将寄存器状态转换为类型安全的 `Event` 对象。

---

## 3.5 进程与线程：状态机即信号 (State as Signal)

在 FRP 中，尽量少用“状态（State）”这个词，多用“信号（Signal）”——即随时间变化的值。

### 3.5.1 `task_struct` 的解构
一个 Linux 的 `task_struct` 有几百个字段。我们需要将它们分类：

1.  **常量 (Constants)**: `PID`, `CreatorUser`, `StartupTime`。
2.  **信号 (Signals - Continuous)**:
    *   `vruntime` (虚拟运行时间)：随 CPU 周期单调递增。
    *   `memory_usage`：随分配/释放波动。
    *   `load_avg`：基于过去窗口的统计值。
3.  **事件 (Events - Discrete)**:
    *   `signals` (如 SIGKILL, SIGSEGV)。
    *   `io_completion`。

### 3.5.2 调度的流式视角
调度器不再是一个周期性调用的函数，而是一个**Merge & Select 算子**。

```text
Input Streams:
  Stream<ProcessA_State> --\
  Stream<ProcessB_State> ---> [ Scheduler Operator ] ---> Signal<CurrentPID>
  Stream<Timer_Tick>     --/      (Pure Function)
```
*   **重构点**：将调度策略（CFS, Round-Robin）写成纯函数：`f(List<ProcessState>) -> Process`。

---

## 3.6 虚拟内存：压力反馈回路

内存管理是 OS 中最复杂的并发源之一。

### 3.6.1 缺页处理流水线
缺页 (Page Fault) 是一个标准的 **Request-Response** 模式，但往往涉及深层递归（缺处理时又要读磁盘，读磁盘又要申请内存）。

**FRP 建模**：
`Stream<PageFault>` 是源头。
1.  **Map**: 虚拟地址 -> 磁盘块地址 (VMA Lookup)。
2.  **FlatMap**: 发起异步磁盘读。
3.  **Effect**: 磁盘读完 -> 修改页表 -> 恢复进程。

### 3.6.2 内存回收 (Reclaim) 与 OOM
传统 OS 使用水位线 (Watermark) 触发 `kswapd`。
FRP 中，内存压力是一个全局 **Signal**。
*   `PressureSignal = TotalUsed / TotalPhys`
*   所有缓存（Dentry Cache, Page Cache）订阅此信号。当 `Pressure > 0.9` 时，它们自动执行 `drop_caches` 逻辑（Reactive Caching）。

---

## 3.7 I/O 栈与驱动：天然的流处理管线

这是 FRP 收益最大的领域。

### 3.7.1 块设备与网络
这两者惊人地相似：都是**包（Packet）的流动**。
*   **传统**：BIO (Block IO) 结构体层层传递，回调地狱。
*   **FRP**：
    *   `NetworkStream = NIC_Source.filter(firewall).map(protocol_parse)`
    *   `DiskStream = IO_Request.buffer(batch_size).map(elevator_sort)`

### 3.7.2 驱动模型
驱动通常包含：
1.  **Probe**: 发现设备（Event）。
2.  **Init**: 建立配置（State）。
3.  **Running**: 处理数据流（Stream）。
4.  **Remove**: 清理资源（Completion）。

**重构点**：将驱动写成一个**State Machine Operator**。不需要复杂的锁，因为流本身保证了事件的时序性（在单流内部）。

---

## 3.8 文件系统：将“变化”视为一等公民

### 3.8.1 VFS 的静态与动态
传统 VFS 是静态树。但在 FRP OS 中，我们关心**变化**。
*   用户态经常需要知道“配置变了吗？”“日志更新了吗？”
*   **FRP 视角**：每个文件句柄不仅仅是指向数据的指针，还是一个 `Observable<Change>`。这使得实现 `tail -f` 或文件同步服务变得极其简单。

### 3.8.2 缓存一致性
Page Cache 的一致性维护往往是 Bug 也是死锁的高发区。
利用 FRP 的**单向数据流**特性：
*   写操作 -> Append Event to Journal -> Update Cache -> Flush to Disk (Effect)。
*   读操作 -> Read from Cache。
*   避免了“读的过程中有人在写”导致的复杂锁竞争。

---

## 3.9 安全与隔离：流的边界

### 3.9.1 权限作为过滤器 (Filter)
传统的权限检查散落在代码各处 (`if (!capable(CAP_SYS_ADMIN)) return -EPERM`)。
在 FRP 中，权限检查是一个**Filter Operator**，包裹在敏感流的最前端。
*   `SecureStream = RawStream.filter(policy_check)`
*   这样可以集中审计所有的权限拒绝事件。

### 3.9.2 命名空间
Namespace 本质上是**流的路由表**。不同的 Container 看到的是经过路由隔离的 `ProcessStream` 和 `FileStream`。

---

## 3.10 本章小结：重构切入点清单

基于上述分析，我们得出一份“作战地图”。我们将根据**可行性**和**收益**对子系统进行评级。

| 子系统 | 传统痛点 | FRP 方案 | 难度 | 优先级 |
| :--- | :--- | :--- | :--- | :--- |
| **可观测性 (Tracing)** | `printk` 混乱，性能开销大 | 统一的 Event Bus，零拷贝 Sampling | ⭐ | **P0 (Day 1)** |
| **输入设备 (HID)** | 中断上下文处理复杂 | `KeyboardEventStream`，去抖动/组合键算子 | ⭐ | **P1** |
| **设备驱动 (UART/NIC)** | 状态机隐晦，回调地狱 | 清晰的 Pipeline，背压控制 | ⭐⭐ | **P1** |
| **调度器 (Scheduler)** | 锁竞争，策略难以热换 | 纯函数策略，状态推导 | ⭐⭐⭐ | **P2** |
| **系统调用 (Syscall)** | 阻塞模型导致线程爆炸 | 全异步 Request/Response | ⭐⭐⭐ | **P2** |
| **虚拟内存 (VM)** | 极度复杂的锁与状态 | 压力信号反馈，缺页流 | ⭐⭐⭐⭐⭐ | **P3 (最后)** |

**结论**：我们将从**可观测性**和**简单的设备驱动**开始，构建 FRP 内核的骨架，然后逐步替换核心调度和内存逻辑。

---

## 3.11 练习题

### 基础题 (熟悉材料)

1.  **[中断流化]** 键盘会产生按下 (Down) 和松开 (Up) 两种中断。在传统 OS 中，你需要维护一个全局位图来判断 Shift 键是否被按下。请用 FRP 的 `scan` (累积) 算子思路，描述如何生成一个 `Signal<IsShiftPressed>`。
    <details>
    <summary>提示</summary>
    Scan 类似于 `reduce`，但会输出每一步的中间结果。初始状态为 False。
    </details>
    <details>
    <summary>参考答案</summary>
    ```text
    Signal<Boolean> isShiftPressed = KeyboardRawStream
        .filter(event -> event.key == SHIFT)
        .scan(false, (currentState, event) -> {
            if (event.type == KEY_DOWN) return true;
            if (event.type == KEY_UP) return false;
            return currentState;
        });
    ```
    </details>

2.  **[阻塞消除]** 传统代码：
    ```c
    data = read_from_disk(); // 阻塞
    process(data);
    ```
    请将其改写为伪代码形式的 Reactive 风格。
    <details>
    <summary>参考答案</summary>
    ```text
    diskStream.request(readParams)
              .subscribe(data -> process(data), 
                         error -> handleError(error));
    // 主线程继续执行，不等待
    ```
    </details>

3.  **[状态分类]** 考虑一个 TCP 连接。请列出它的：
    *   1 个常量
    *   1 个信号 (Signal)
    *   1 个事件 (Event)
    <details>
    <summary>参考答案</summary>
    *   **常量**: 源 IP / 端口、目的 IP / 端口。
    *   **信号**: 拥塞窗口大小 (cwnd)、RTT 估算值、连接状态 (ESTABLISHED/WAIT)。
    *   **事件**: 收到数据包、重传超时、FIN 包到达。
    </details>

### 挑战题 (架构设计)

4.  **[OOM Killer 设计]** 在 Linux 中，OOM Killer 在内存极度紧张时会选择一个受害者进程杀死。请设计一个反应式的 OOM Killer。
    *   输入流是什么？
    *   触发条件（Operator）是什么？
    *   输出的 Effect 是什么？
    *   如何避免在杀死进程释放内存之前，连续触发多次 OOM（抖动）？

    <details>
    <summary>提示</summary>
    需要用到 `debounce` (防抖) 或 `throttle` 算子，以及优先级的概念。
    </details>
    <details>
    <summary>参考答案</summary>
    *   **输入**: `Signal<MemoryPressure>`, `List<Signal<ProcessScore>>`。
    *   **逻辑**: 
        1. 监控 MemoryPressure。
        2. 当 `pressure > CRITICAL_LIMIT` 时，触发一次 OOM 事件。
        3. 使用 `throttle(100ms)` 防止连续触发。
        4. 在事件处理中，对 ProcessScore 列表排序，取 Top 1。
    *   **Effect**: 发出 `KillSignal(pid)`。
    *   **防抖**: 杀死进程后，内存释放需要时间。可以使用 `switchMap` 或在 Effect 执行完成前暂时屏蔽 Source。
    </details>

5.  **[优先级反转]** 假设我们用流来处理互斥锁（虽然我们要尽量避免锁）。Process A (高优) 等待 Resource X，Process B (低优) 持有 Resource X。
    在 FRP 依赖图中，这构成了怎样的依赖关系？如果 B 的流处理被调度器推迟了，A 会怎样？如何解决？

    <details>
    <summary>参考答案</summary>
    *   **关系**: A 的 `ContinueStream` 依赖于 X 的 `ReleaseEvent`，而 `ReleaseEvent` 是 B 的流产生的。A -> X -> B。
    *   **后果**: A 被阻塞，因为 B 没机会跑（被其他中优进程抢占），导致 A 也跑不了。
    *   **解决**: **优先级继承 (Priority Inheritance)**。在 FRP 图中，依赖关系的下游（A）如果优先级高，必须将这个优先级属性**反向传播 (Back-propagate)** 给上游依赖节点（B），临时提升 B 的调度权重。
    </details>

6.  **[时间确定性]** 实时操作系统 (RTOS) 要求中断延迟是可预测的。FRP 引入了大量的函数组合和对象分配（如 `map`, `filter` 生成的新 Stream 对象）。
    如何在 FRP 内核中保证 Worst-Case Execution Time (WCET)？

    <details>
    <summary>参考答案</summary>
    这是一个开放性难题，通常有几种策略：
    1.  **零分配 (Zero-Allocation)**: 在启动阶段静态分配所有 Stream 节点和 Buffer运行时严禁 `new`/`malloc`。
    2.  **同步执行路径**: 对于实时流，强制使用同步调度器（即 `emit` 直接调用 `callback`），不经过事件队列。
    3.  **时间预算 (Time Budgeting)**: 每个 Operator 必须带有元数据，声明其最大指令周期，编译器静态检查整条链路是否超时。
    </details>

---

## 3.12 常见陷阱与错误 (Gotchas)

### 1. 幽灵状态 (Implicit State)
*   **现象**：在 Stream 的 `map` 函数里读写全局变量 `static int count`。
*   **问题**：这破坏了引用透明性，使得并发下的行为不可预测，且无法回放调试。
*   **对策**：使用 `scan` 算子来显式封装状态，或者将状态作为参数传入。

### 2. 热流与冷流的混淆 (Hot vs Cold Observables)
*   **现象**：
    *   **Cold**: 只有被订阅时才开始产生数据（如读取文件）。
    *   **Hot**: 无论有无订阅，数据一直在产生（如鼠标移动、网卡接收）。
*   **问题**：如果内核中错误地将“网卡流”当作 Cold 流处理，可能会导致多个订阅者分别初始化了多次网卡硬件，或者丢失了订阅前的数据。
*   **对策**：硬件源一律建模为 Hot Stream（Multicast），必要时使用 `refCount` 或 `share`。

### 3. 递归与栈溢出
*   **现象**：FRP 往往形成长长的回调链。`Source -> map -> filter -> ... -> Effect`。如果链条太长，或者不仅是尾调用，内核栈（通常只有 8KB/16KB）会溢出。
*   **对策**：
    *   使用 **Trampoline (蹦床)** 调度技术，将递归转化为循环。
    *   严格限制 Operator 的嵌套深度。
    *   在关键节点插入异步边界（Asynchronous Boundary），打断调用栈。

### 4. 忘记“取消” (Unsubscription)
*   **现象**：一个进程打开了文件流，然后被杀死了。如果内核没有取消该文件流的订阅，磁盘驱动会继续读取数据并试图推给已销毁的进程结构体。
*   **问题**：Use-After-Free (UAF) 洞或内存泄漏。
*   **对策**：利用 FRP 的 **Lifetime / Scope** 机制。所有订阅必须绑定到某个 Scope（如 Process Scope），Scope 销毁时自动触发 Unsubscribe。
