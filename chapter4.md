# 第 4 章：Reactive Kernel 架构：事件总线 + 状态存储

## 1. 开篇与目标

在传统的单体内核（Monolithic Kernel）设计中，系统状态（Process List, VFS Inodes, Page Tables）通常是作为全局变量或堆对象散落在内存中的。内核的执行路径通过函数调用（Function Call）穿针引线，直接修改这些数据。这种“共享可变状态（Shared Mutable State）”模型是内核复杂性的万恶之源：它带来了死锁、竞态条件、优先级反转，以及难以追踪的“海森堡Bug”。

本章我们将推翻这一模型，建立 **Reactive Kernel（反应式内核）** 的核心架构。我们将内核视为一个**事件溯源（Event Sourcing）**系统，状态不再是“一处被修改的内存”，而是“随时间折叠的事件流结果”。

**学习目标**：
1.  **架构解耦**：深入理解 **Capture-Transform-Effect (CTE)** 三层模型，学会如何将副作用从业务逻辑中彻底剥离。
2.  **数据流设计**：掌握内核级**事件总线**的设计，重点是如何在无 GC（垃圾回收）环境下实现零拷贝和类型安全。
3.  **状态管理**：学习使用**持久化数据结构（Persistent Data Structures）**实现内核对象的不可变性与版本控制。
4.  **并发模型**：理解如何利用 **Partitioning（分区）**、**Single Writer（单写者）** 和 **RCU** 消除 90% 的锁。
5.  **运行时机制**：构建一个支持抢占、背压和工作窃取的流式执行器（Executor）。

---

## 2. 核心论述

### 2.1 传统的“泥球” vs 反应式“流水线”

传统内核处理一个网络包通常涉及深层嵌套的函数调用：`driver_rx` -> `netif_rx` -> `ip_rcv` -> `tcp_v4_rcv`。在这个过程中，数据包对象被多个层级就地修改（锁住 -> 修改 -> 解锁）。

FRP 内核将此程重构为流水线：
*   **空间换时间**：状态不是被修改的，而是被新版本替换的。
*   **显式数据流**：层与层之间不通过函数调用传递控制权，而是通过向流（Stream）发布事件传递数据。

### 2.2 核心架构：Capture-Transform-Effect (CTE)

CTE 模型是 FRP 内核的“宪法”。任何代码如果不符合该分层，将被视为架构违规。

#### (1) Capture Layer (采集层)：物理世界的防波堤
这是内核的最外层，负责处理“脏”的硬件接口。
*   **职责**：
    *   响应中断（Interrupt Service Routine）。
    *   读取 MMIO 寄存器或 Ring Buffer。
    *   **Sanitization (清洗)**：将硬件特定的、无序的信号转换为内核标准的 `Event<T>`。
    *   **Time Stamping**：为事件打上单调递增的时间戳（这对分布式追踪和调试至关重要）。
*   **约束**：极简、原子上下文、禁止复杂计算。只做一件事：`publish(event)`。

#### (2) Transform Layer (变换层)：纯净的逻辑核心
这是内核的“大脑”。
*   **本质**：由 **Pure Functions (纯函数)** 组成的有向无环图（DAG）。
*   **公式**：`f(CurrentState, Event) -> (NextState, EffectDescriptor)`
*   **特点**：
    *   **Deterministic (确定性)**：给定相同的状态和事件，永远输出相同的结果。这意味着我们可以通过录制输入事件流来完美重现任何内核 Bug。
    *   **Isolation (隔离)**：计算过程中不读取任何全局变量，只依赖输入参数。
    *   **Lazy (惰性)**：除非有下游订阅者需要结果，否则不进行计算（可选优化）。

#### (3) Effect Layer (落地层)：副作用的执行者
这是内核的“手脚”。
*   **职责**：解析 Transform 层输出的 `EffectDescriptor` 并执行物理操作。
*   **例子**：
    *   `Effect::WriteCR3(addr)` -> 切换页表。
    *   `Effect::DMAStart(dev_id, addr, len)` -> 启动 DMA。
    *   `Effect::Schedule(next_tid)` -> 汇编级的上文切换。
*   **机制**：通常实现为特殊的“汇（Sink）”算子，运行在特定的特权上下文中。

```ascii
     [ Dirty World ]                 [ Pure World ]                 [ Dirty World ]
   Hardware Interrupts             Kernel Logic Graph               Physical Hardware
           |                               |                               ^
           v                               v                               |
  +------------------+           +-------------------+           +------------------+
  |  Capture Layer   |           |  Transform Layer  |           |   Effect Layer   |
  |------------------| Event<T>  |-------------------| Effect<T> |------------------|
  | ISR -> Event     |---------->| map / filter      |---------->| Interpreter      |
  | Syscall -> Event |           | scan (State Mgt)  |           | (The only place  |
  +------------------+           | combineLatest     |           |  modifies HW)    |
                                 +-------------------+           +------------------+
                                           ^
                                           | Query (RCU Read)
                                   +---------------+
                                   | State Store   |
                                   | (Immutable)   |
                                   +---------------+
```

### 2.3 内核事件总线 (The Zero-Alloc Event Bus)

在 Java/JS 的 FRP 实现中，事件往往意味着大量的对象分配。操作系统内核无法承受这种 GC 压力。我们的总线设计必须遵循 **"Zero Dynamic Allocation in Hot Path"**。

1.  **Slab Ring Buffers**:
    *   每个流（Stream）对应一个预分配的 Ring Buffer。
    *   事件对象不是 `new` 出来的，而是从 Ring Buffer 中 Claim 一个槽位（Slot），填充数据，然后 Commit。
2.  **Move Semantics (移动语义)**:
    *   借鉴 Rust 的所有权模型。当 Event 从 Capture 层传递到 Transform 层，所有权转移。Transform 层处理后，Slot 被标记为可复用。
    *   如果需要一对多广播（Multicast），则使用引用计数（RefCounter），只有当所有订阅者都处理完毕，Slot 才释放。
3.  **Types & Routing**:
    *   **静态路由**：内核的流拓扑在编译期或启动期固定。TCP 协议栈总是订阅 IP 协议栈的输出。这通过函数指针数组或虚表实现，无需哈希查找。
    *   **强类型**：利用泛型（Generics）或 C++ Templates。`Stream<PageFault>` 和 `Stream<KeyboardInput>` 是完全不同的类型，编译器保证不会接错管线。

### 2.4 状态存储：持久化数据结构

如何更新内核的庞大状态（如进程树）而不使用锁？答案是 **Path Copying (路径复制)**。

假设我们需要更新进程树（红黑树）中的一个节点：
*   **传统内核**：获取 Tree Lock -> 修改节点 -> 释放 Lock。其他 CPU 在此期间被阻塞。
*   **FRP 内核**：
    1.  创建受影响节点及其所有祖先节点的副本。
    2.  在副本上应用修改。
    3.  新创建的根节点（New Root）代表了新的状态版本。
    4.  未修改的子树与旧版本共享内存（Structural Sharing）。

```ascii
   State V1 (Root)        State V2 (New Root)
      /      \              /       \
     A        B            A'        B (Shared)
   /   \    /   \        /   \
  C     D  E     F      C     D' (Modified)
```

这种机制结合 **RCU (Read-Copy-Update)** 提供了完美的并发特性：
*   **写者**生成 V2。
*   **读者**持有 V1 的 Root 指针，继续读取一致的旧数据，完全不需要锁，也不会被写者阻塞。
*   当所有持有 V1 的读者离开后，V1 独有的节点（A, D）被回收。

### 2.5 运行时：Single Writer 与分区调度

为了避免多个写者竞争同一个流的状态（从而需要锁），我们采用 **Single Writer Principle**。

*   **State Partitioning (状态分区)**：内核状态被切分。例如，每个 CPU 核心维护自己的 `ReadyQueue` 。只有该 CPU 能向该流写入（`scan` 更新）。
*   **Message Passing (消息传递)**：
    *   如果 Core 0 想要唤醒 Core 1 上的进程，它**不能**直接锁住 Core 1 的队列并插入。
    *   Core 0 必须向 `Core1_Incoming_Stream` 发送一个 `RemoteWakeupEvent`。
    *   Core 1 的调度器在下一次循环中处理该事件，更新自己的状态。
    *   这本质上是 **Actor 模型** 在内核底层的应用。

### 2.6 执行模型：Stealing 与 Backpressure

内核不能像 UI 线程那样无限循环。
1.  **Executor Loop**: 每个 CPU 运行一个 Executor，不断轮询高优先级的流（如中断流、实时任务流）。
2.  **Operators as Tasks**: 复杂的算子链被拆分为微任务（Tasks）。
3.  **Work Stealing**: 纯计算任务（如解压数据包、校验哈希）是无状态的，可以被空闲 CPU 窃取执行。但**有状态任务**（如更新 TCP 状态机）必须并在特定 CPU 上（Pinning）。
4.  **Backpressure (背压)**:
    *   当 `NetRxStream` 的处理速度跟不上网卡接收速度时，Ring Buffer 变满。
    *   系统自动反馈给 Capture 层：禁用网卡中断，切换为轮询模式（NAPI 机制的 FRP 化），直接丢弃新包，防止内核内存耗尽。

---

## 3. 本章小结

本章确立了重构操作系统的“地基”。我们不再通过“修改内存”来编程，而是通过“定义变换”来编程。

*   **架构范式**：从 `Call(Object)` 转向 `Stream(Event)`。
*   **Capture-Transform-Effect**：强制分离副作用，确保内核核心逻辑是纯函数，可测试、可回放。
*   **不可变状态**：利用持久化数据结构解决“读者-写者”冲突，实现无锁读。
*   **通信机制**：利用零拷贝事件总线和分区单写原则，替代复杂的自旋锁和信号量。

这种架构虽然在单次状态更新上可能比直接内存修改慢（因为有复制开销），但在高并发、多核环境下，由于消除了锁争用和缓存抖动其整体吞吐量和延迟确定性将获得显著提升。

---

## 4. 练习题

### 基础题

**Q1. 分层识别**
分析以下内核操作，将其拆解为 Capture / Transform / Effect 三个阶段：
*场景：用户进程调用 `write()` 系统调用写文件。*

<details>
<summary>点击展开提示与答案</summary>

*   **Hint**: 思考数据如何进入，逻辑如何判断权限和缓冲，最后谁真正去写磁盘。
*   **Answer**:
    *   **Capture**: `SyscallHandler` 捕获 `write` 调用，将参数（fd, buffer, len）封装为 `WriteRequestEvent`。
    *   **Transform**:
        1.  **VFS Stream**: 接收事件，根据 `fd` 查找文件对象状态。
        2.  **Permission Operator**: 检查当前进程权限与文件 ACL。
        3.  **Buffer Logic**: 更新 Page Cache 的状态（产生新的 Page Cache 版本）。
        4.  输出：`(NewVFSState, DirtyPageEvent)`。
    *   **Effect**:
        1.  如果是同步写，触发 `DiskIO` 副作用。
        2.  更新用户态内存（返回值）。
        3.  执行 `iret` 返回用户态。
</details>

**Q2. 状态流设计**
设计一个检测“TCP SYN Flood 攻击”的算子链。输入是 `Stream<TcpPacket>`。

<details>
<summary>点击展开提示与答案</summary>

*   **Hint**: 需要滑动窗口（Window）或 scan 累加器。
*   **Answer**:
    ```text
    InputStream
      .filter(pkt -> pkt.flags == SYN) // 只关注 SYN 包
      .window(Duration.fromSeconds(1)) // 按 1 秒切分时间窗口
      .map(window -> window.count())   // 统计每秒数量
      .filter(count -> count > THRESHOLD) // 阈值检测
      .map(_ -> TriggerFirewallEvent)  // 触发防御
    ```
</details>

**Q3. 零拷贝理解**
在事件总线设计中，如果 Capture 层申请了内存，Transform 层处理，Effect 层发送。谁负责释放内存？

<details>
<summary>点击展开提示与答案</summary>

*   **Hint**: 引用计数或所有权传递。
*   **Answer**:
    通常由 Effect 层在执行完副作用后放（或者减少引用计数）。如果使用 Ring Buffer，Effect 层负责调用 `commit/release` 归还 Slot 给 Capture 层复用。这构成了一个闭环的内存生命周期。
</details>

### 挑战题

**Q4. 优先级反转 (Priority Inversion)**
在 FRP 架构中，如果一个低优先级流（如磁盘日志整理）持有了状态的“写权限”（即它是单写者），而高优先级流（如实时音频）需要读取或请求更新该状态，如何避免优先级反转？

<details>
<summary>点击展开提示与答案</summary>

*   **Hint**: Priority Inheritance (优先级继承) 在流式系统中如何体现？
*   **Answer**:
    1.  **读取无阻塞**：由于使用不可变快照，高优先级流读取状态**永远不会**被低优先级写者阻塞，消除了读写反转。
    2.  **请求处理加速**：如果高优先级流向低优先级流发送了 `MutationRequest`，Executor 必须能够识别该 Request 的优先级，并临时提升低优先级流处理任的优先级（Priority Inheritance via Message Metadata），使其尽快处理完该请求。
</details>

**Q5. 架构演进：Module Loading**
传统内核支持 `insmod` 动态加载模块。在 FRP 内核中，如何在不停止系统的情况下，动态向 Event Graph 中插入一个新的 Operator（例如一个新的防火墙规则）？

<details>
<summary>点击展开提示与答案</summary>

*   **Hint**: `switchLatest` 算子或动态组合器。
*   **Answer**:
    内核中的关键路径流（如 `NetPacketStream`）不应直接硬编码订阅关系，而是订阅一个 `Behavior<OperatorChain>`。
    1.  `insmod` 加载新代码段。
    2.  构造新的 Operator 链（Old + New）。
    3.  发布一个新的 `OperatorChain` 对象到配置信号流。
    4.  `switchLatest` 算子原子地切换到新的处理逻辑链，后续事件将流经新代码。
</details>

**Q6. 内存碎片与 Slab**
如果 Event 大小不一（有的 64B，有的 4KB），Ring Buffer 很难设计。如何解决？

<details>
<summary>点击展开提示与答案</summary>

*   **Hint**: 间接层（Indirection）。
*   **Answer**:
    Ring Buffer 的 Slot 仅存储元数据（指针、类型、长度，固定 64 字节）。
    真正的数据负载（Payload）分配在统一的 Slab Allocator（对象池）中。
    Capture 层：`slab_alloc() -> fill -> put_ring()`
    Effect 层：`get_ring() -> use -> slab_free()`
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 陷阱：隐式依赖全局时间
*   **错误**：在 Transform 算子中调用 `rdtsc()` 或 `get_time()` 获取当前时间。
*   **后果**：这使得函数不再是“纯函数”。回放测试时，由于回放速度极快，读取到的时间与录制时不一致，导致逻辑分叉（如 TCP 重传逻辑失效）。
*   **修正**：**时间必须作为事件的一部分传入**。Capture 层在产生事件时打上时间戳，或者有一个专门的 `TimerStream` 发送 `TickEvent(timestamp)`。Transform 逻辑只应根据传入的 `timestamp` 进行计算。

### 5.2 陷阱：Effect 层的执行顺序
*   **错误**：假设 `emit(EffectA); emit(EffectB);` 会导致硬件严格按 A 后 B 执行。
*   **后果**：编译器重排或 Effect 层的异步执行可能导致乱序。例如，先“开启中断”后“初始化设备”。
*   **修正**：如果存在强顺序依赖，必须将它们组合为一个复合 Effect（Transaction），或者利用 `flatMap` 等待 EffectA 完成的信号后再生成 EffectB。

### 5.3 陷阱：过度使用不可变数据的复制开销
*   **错误**：对于如 4GB 视频缓存这样的对象，也试图用 Copy-on-Write 复制整个 buffer。
*   **后果**：内存带宽耗尽，性能崩溃。
*   **修正**：区分 **Control State**（控制状态，如 Metadata，应该不可变）和 **Data Payload**（数据负载，如视频帧，应当使用线性类型/所有权传递，原地复用）。大块数据在流中只传递句柄（Handle/Reference）。

### 5.4 阱：Event Storm (事件风暴)
*   **错误**：两个流互相反馈，形成无延迟的死循环。Stream A emits -> Stream B triggers -> Stream A emits...
*   **后果**：内核死锁，CPU 100% 但无响应。
*   **修正**：
    1.  检测环路。
    2.  在反馈回路上强制引入 `delay`（至少延后一个调度周期）。
    3.  设置最大递归深度限制（TTL）。
