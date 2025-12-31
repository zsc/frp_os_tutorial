# 第 20 章：可观测性与调试：可回放、可解释的系统

## 20.1 开篇：从“黑盒猜测”到“全知视角”

在传统的操作系统内核开发中，调试通常是一场令人绝望的“猜谜游戏”。开发者面临三大梦魇：
1.  **海森堡 Bug (Heisenbugs)**：并发错误往往依赖于微秒级的时序。当你为了调试而加入 `printk` 或断点时，时序被改变，Bug 随即消失。
2.  **因果丢失**：当你看到 `DiskWriteError` 时，很难知道这到底是哪个进程、在哪次系统调用、因为什么原因发起的。传统的内核栈回溯（Backtrace）只能告诉你“在哪里挂了”，却不能告诉你“怎么走到这一步的”。
3.  **不可复现性**：用户报告“系统运行三天后随机死机”，开发者在实验室里根本无法重现。

**FRP 架构彻底改变了这一局面。**

由于我们将操作系统建模为 `Input Streams -> Transformation -> Output State`，如果我们能捕获所有的**输入流**（硬件中断、时钟滴答、外部 I/O），并且内核核心逻辑是**纯函数**（Pure），那么：
*   **调试即重放**：我们可以像播放录像带一样，在开发机上以完全确定的方式重放崩溃前的所有事件。
*   **观测即订阅**：日志、指标、追踪不再是侵入式的代码，而是对系统总线（Event Bus）的**只读订阅者**。
*   **状态即历史**：由于状态是事件流折叠（Fold/Scan）的结果，理论上我们可以查询过去任意时刻的系统状态（Time Travel Query）。

本章将详细探讨如何构建这套“全知视角”的基础设施。

---

## 20.2 核心概念论述

### 20.2.1 统一追踪流 (The Unified Trace Stream)

在 FRP 内核中，我们不再随手调用 `log()` 函数。相反，整个内核拥有一个隐含的“元数据通道”。每一个流经内核的关键事件（Event）都会被一个轻量级的 `Tap` 算子捕获。

#### 架构设计
为了避免观测本身导致性能崩塌（Observer Effect），我们采用**多级流处理**架构：

```text
[ Core 0 ]      [ Core 1 ]      [ Core 2 ]      <-- 业务运行层 (无锁，极速)
    |               |               |
(Event A)       (Event B)       (Event C)
    |               |               |
    v               v               v
[ Per-CPU RingBuffer (Lock-free, Overwrite) ]   <-- 缓冲层 (Flight Recorder)
    |               |               |
    +-------+-------+-------+-------+
            | (Async Batched Drain)
            v
    [ Global Trace Stream Merger ]              <-- 整理层 (排序、去重)
            |
            +-----> [ Operator: Log Formatter ] -> Disk/Serial
            |
            +-----> [ Operator: Metric Aggregator ] -> Dashboard
            |
            +-----> [ Operator: Anomaly Detector ] -> Alert
```

这种设计的关键在于**将“发生”与“记录”解耦**。业务逻辑只负责产生事件，RingBuffer 负责暂存。如果系统崩溃，我们 dump 这些 RingBuffer；如果系统正常，后台低优先级线程负责消费并持久化。

### 20.2.2 因果上下文传播 (Causal Context Propagation)

传统 OS 最大的痛点是异步操作导致上下文丢失。在 FRP 中，我们可以利用 `SpanID` 技术，自动串联起跨越时间、跨越核心的事件链。

每当一个 `Event` 经过 `map` 或 `flatMap` 变换时，新生成的 `Event` 会自动继承父事件的 `TraceContext`。

**数据结构示意**：
```rust
struct TraceContext {
    trace_id: u128,      // 标识整个链路 (例如：一次完整的 HTTP 请求处理)
    span_id: u64,        // 标识当前操作步骤
    parent_span_id: u64, // 上一步是谁
    flags: u8,           // 采样标记 (Sampled? Debug?)
}

struct Event<T> {
    payload: T,
    ctx: TraceContext,   // 隐式携带，用户代码通常感知不到
    timestamp: LogicalTime,
}
```

**因果图可视化**：
通过分析记录下来的流，我们可以绘制出如下的精确时序图，哪怕它们跨越了多次中断处理和线程切换：

```text
[User Space: write()] --(Syscall Event)--> [VFS Layer]
                                               |
         +-------------------------------------+
         | (Transform: Logic mapping)
         v
   [Block Layer: Bio create] --(Queue Event)--> [IO Scheduler]
                                                      |
                  +-----------------------------------+
                  | (Delay: Waiting for slot)
                  v
           [NVMe Driver] --(Doorbell Write)--> [Hardware]
                                                    |
         +------------------------------------------+
         | (Async Interrupt later)
         v
   [IRQ Handler] --(Complete Event)--> [Block Layer: Bio Done]
                                              |
                          +-------------------+
                          v
                 [VFS: Write Return] --(Resume)--> [User Space]
```
在 FRP 调试器中，你可以点击最下方的 `Write Return`，直接高亮整条因果路径，瞬间定位瓶颈（例如：在 IO Scheduler 停滞了 50ms）。

### 20.2.3 指标即信号 (Metrics as Signals)

不要在代码里写 `global_cpu_usage += 5`。
指标应该是从基础事件流**派生**（Derived）出来的**信号**（Signal）。

*   **计数器 (Counter)**：`EventStream.count()`
*   **速率 (Rate)**：`EventStream.window(1s).map(events => events.sum())`
*   **直方图 (Histogram)**：`EventStream.map(e => bucket(e.latency)).scan(empty_hist, merge)`

**优势**：
1.  **强一致性**：指标永远不会和日志矛盾。
2.  **动态精度**：你可以随时 attach 一个新的算子，开始统计“所有源 IP 为 X 的包的平均延迟”，用完即扔，无需修改内核代码。
3.  **回溯计算**：如果你发现一个新的指标很有用，可以在“历史录像”上运行这个算子，计算出过去一周该指标的变化。

### 20.2.4 确定性重放与时间旅行 (Deterministic Replay & Time Travel)

这是 FRP OS 的“杀手级特性”。为了实现它，我们必须严格区分**纯核心**与**不纯边界**。

**不纯边界 (The Impure Boundary)**：
*   硬件中断（何时发生，携带什么数据）
*   MMIO 读取（设备寄存器返回什么值）
*   特殊指令（RDTSC, RDRAND, CPUID）

**纯核心 (The Pure Core)**：
*   调度逻辑、文件系统逻辑、协议栈、内存管理策略。

**录制模式 (Record Mode)**：
内核运行在真实硬件上。所有进入“纯核心”边界的数据和时序（Tick Count）被紧凑地写入 `InputLog`。

**重放模式 (Replay Mode)**：
内核运行在用户态模拟器或虚拟机中，断开真实硬件。
*   **时钟**：不再由物理晶振驱动，而是由 `InputLog` 中的时间戳驱动。
*   **中断**：模拟器读取 Log，在准确的逻辑时间点（Tick）注入模拟中断。
*   **指令**：所有 RDTSC 调用被 Hook，返回 Log 中的值。

**结果**：无论重放多少次，内核的状态变迁、内存布局、竞态结果**完全一致**。你可以快进到崩溃前 1 毫秒，单步调试，查看任何变量，甚至修改逻辑后观察“如果当时这样做，会发生什么”（Branching Time Travel）。

---

## 20.3 本章小结

1.  **可观测性内建**：日志和指标不是外挂的补丁，而是系统架构的一等公民（First-class Citizen）。
2.  **流式处理**：使用 RingBuffer 和批处理算子来解决高吞吐下的观测开销问题。
3.  **全链路追踪**：利用 FRP 的变换特性，自动传播 Trace Context，构建跨层因果图。
4.  **确定性重放**：通过捕获所有非确定性输入（边界），将操作系统转化为一个可回放的确定性状态机，彻底解决并发调试难题。

---

## 20.4 练习题

### 基础题

**练习 1：构建环形缓冲记录器 (Ring Buffer Logger)**
实现一个无锁的、定长的环形缓冲区，用于存储 `TraceEvent`。
*   **要求**：
    1.  支持多生产者（内核各子系统）、单消费者（落盘线程）。
    2.  当缓冲区满时，覆盖最旧的数据（Flight Recorder 模式）。
    3.  定义 `TraceEvent` 结构体，需尽可能紧凑（小于 32 字节）。
*   **提示**：使用 `AtomicUsize` 维护 `head` 和 `tail` 索引。注意内存屏障（Memory Barrier）的使用。

<details>
<summary>点击查看参考思路</summary>

*   **Struct**:
    ```rust
    struct TraceEvent {
        timestamp: u32, // 相对时间，节省空间
        event_id: u16,  // 映射到字符串模板
        cpu_id: u8,
        payload: u8,    // 简略数据
    }
    ```
*   **RingBuffer**: 使用 `head` (atomic) 和 `tail`
    *   `push()`: `loop { current_head = head.load(); next_head = (current_head + 1) % SIZE; if next_head == tail.load() { /* full, maybe overwrite? */ } if head.compare_exchange(...) { buffer[current_head] = event; return; } }`
    *   注意：为了极高性能，通常使用 **Per-CPU Buffer** 避免多核竞争，只在读取时合并。

</details>

**练习 2：实现 Trace Context 传播算子**
编写一个高阶函数（Operator）`trace_map`。
*   **输入**：一个 `Stream<Event<A>>` 和一个变换函数 `f: A -> B`。
*   **输出**：`Stream<Event<B>>`。
*   **要求**：输出事件必须继承输入事件的 `trace_id`，并生成新的 `span_id`，将输入事件的 `span_id` 设为 `parent_id`。

<details>
<summary>点击查看参考思路</summary>

```rust
fn trace_map<A, B>(input: Stream<Event<A>>, f: Fn(A) -> B) -> Stream<Event<B>> {
    input.map(move |event_a| {
        let new_payload = f(event_a.payload);
        let new_ctx = TraceContext {
            trace_id: event_a.ctx.trace_id,
            span_id: generate_random_id(),
            parent_span_id: event_a.ctx.span_id,
            flags: event_a.ctx.flags
        };
        Event {
            payload: new_payload,
            ctx: new_ctx,
            timestamp: now()
        }
    })
}
```
*   **Hint**: 这正是 Monad 的 `bind` 操作在携带上下文时的典型应用。

</details>

**练习 3：延迟直方图流**
设计一个数据流，实时计算系统调用延迟的 P99（99% 分位值）。
*   **输入**：`SyscallReturnStream` (包含 `duration_ns`)。
*   **要求**：每 1 秒输出一次当前的 P99 值。为了节省内存，不要存储所有样本。
*   **提示**：使用分桶（Binning）或 HdrHistogram 的思路。

<details>
<summary>点击查看参考思路</summary>

*   **Operator**: `window(1s)` -> `aggregate`
*   **Aggregator**: 维护一个固定大小的数组（例如 100 个桶），每个桶代表一个延迟范围（0-10us, 10-100us, ... 指数增长）。
*   **Process**:
    1.  收到事件，计算 log10(duration)，找到对应桶，count++。
    2.  每秒触发：遍历桶，累加 count 直到达到 total_count * 0.99，返回该桶代表的延迟值。
    3.  重置桶。

</details>

### 挑战题

**练习 4：设计“时间旅行”的数据结构**
为了支持“查询过去任意时刻的状态”，我们需要一种高效的数据结构来存储状态快照。
*   **场景**：系统状态是一个巨大的 Key-Value Map（如页表、文件描述符表）。
*   **要求**：设计一种**持久化数据结构**（Persistent Data Structure），使得存储 `State_T0`, `State_T1`... `State_Tn` 的空间开销远小于 `n * size(State)`。
*   **提示**：参考 Git 的原理，或 Path Copying Trees。

<details>
<summary>点击查看参考思路</summary>

*   **核心思想**: 结构共享（Structural Sharing）。
*   **数据结构**: Hash Array Mapped Trie (HAMT) 或 Radix Tree。
*   **操作**: 当我们修改树的一个叶子节点时，不复制整树，只复制从根节点到该叶子节点的路径（Path Copying）。未修改的子树在旧状态和新状态之间共享内存指针。
*   **时间旅行**: `State_T100` 只是一个指向 Root Node 的指针。只要不释放旧节点的内存（使用引用计数或 GC），就可以瞬间切换回 T100 的状态。

</details>

**练习 5：检测“静默丢包”的因果断言**
设计一个调试算子，用于在运行时检测网络协议栈是否丢包且未报错。
*   **输入**：`NetDeviceRx`（网卡收包流），`SocketReadReady`（用户态可读流）。
*   **逻辑**：如果一个包进入了网卡，但 5秒内既没有被 Socket 消费，也没有触发 `Drop/Error` 事件，则触发 `InvariantViolation` 警报。
*   **难点**：包可能被分片、合并或重组。如何追踪同一个逻辑数据的生命周期？

<details>
<summary>点击查看参考思路</summary>

*   **思路**: 这是一个“漏斗模型”验证。
*   **实现**:
    1.  在 `NetDeviceRx` 处给每个包打上 `TrackingID`，存入一个 `PendingSet`。
    2.  订阅所有可能的出口流：`SocketRead`, `PacketDrop`, `FirewallReject`。
    3.  当出口流出现对应 `TrackingID` 时，从 `PendingSet` 移除。
    4.  定期扫描 `PendingSet`，如果发现 `timestamp < now - 5s` 的条目，报警。
*   **复杂情况**: 对于 TCP 这种流式协议，需要追踪 `SeqNum` 范围而非单个 Packet 对象。

</details>

**练习 6：不可见副作用的捕获 (DMA Race)**
FRP 模型假设所有状态变更都由 CPU 上的函数触发。但 DMA（直接内存访问）是由硬件直接修改内存，绕过了 CPU。
*   **问题**：如果在重放时，模拟器只是简单地把数据拷贝到内存，可能会丢失“CPU 在 DMA 传输中途读取了部分脏数据”这种极端的竞态条件。
*   **挑战**：如何建模 DMA 以保证重放的精确性？

<details>
<summary>点击查看参考思路</summary>

*   **方案 A (粗粒度)**: 在录制时，记录 DMA 完成中断。在重放时，假设 DMA 是瞬间完成的（原子写入）。但这会丢失并发竞态。
*   **方案 B (细粒度 - 极高开销)**: 记录所有 CPU 对 DMA 缓冲区的读取操作（通过设置页表为不可读，触发 Page Fault 来捕获读取）。
*   **推荐方案 (事务化)**: 强制要求内核使用特殊的 `DMABuffer` 类型。该类型在 `DMA_START` 和 `DMA_DONE` 之间不仅对 CPU 不可写，甚至对 CPU 不可读（或读返回特定值）。将 DMA 建模为对 buffer 所有权的借用（Borrowing），在类型系统层面消除竞态。重放时只需关注 Start/Done 事件。

</details>

---

## 20.5 常见陷阱与错误 (Gotchas)

### 1. 递归观测炸弹 (Recursive Observability Bomb)
**场景**：你的日志系统发生了一个错误（比如磁盘满了），这个错误触发了一个 `ErrorEvent`。日志系统的订阅者收到了这个事件，试图记录它，结果又触发了写入错误……
**现象**：系统瞬间死锁或 Stack Overflow。
**调试技巧**：
*   **重入守卫 (Reentrancy Guard)**：在日志发射代码中检查 `thread_local` 标志位。如果当前已经在处理日志中，直接丢弃新日志或写入紧急串口。
*   **无分配路径**：错误处理路径上的代码绝对不能分配内存（malloc 可能会失败并触发日志），必须使用预分配的静态缓冲区。

### 2. 时间戳的虚假有序性
**场景**：在多核系统中，Core A 在 T1 产生事件，Core B 在 T2 产生事件。虽然物理时间 T1 < T2，但在日志收集器中，可能先收到 B 的事件（因为 Core B 的 Buffer 刷新得快）。
**现象**：你在日志里看到“文件被关闭”，下一行却是“文件被写入”，但这在逻辑上是不可能的。
**调试技巧**：
*   不要依赖日志到达的顺序。
*   必须依赖 `Lamport Clock` 或 `Vector Clock` 来建立因果序。
*   在合并日志流时，使用 `k-way merge` 算法根据事件内部的时间戳重新排序，而不是据接收时间。

### 3. 采样偏差 (The Sampling Bias)
**场景**：为了性能，你决定只记录 1% 的 Trace。
**现象**：你发现系统有 0.1% 的请求极慢（尾延迟），但你的 Trace 里全是正常的请求。因为慢请求往往是由于资源竞争导致的，而采样是随机的，很难正好抓到那个“倒霉蛋”。
**调试技巧**：
*   **基于尾部的采样 (Tail-based Sampling)**：先缓冲所有 Trace，在请求结束时决定是否保留。如果请求快，丢弃；如果请求慢或出错，保留该请求的所有 Trace。这需要较大的内存缓冲区。

### 4. 观测代码本身也是代码
**场景**：你在 `map` 算子中加入了一个复杂的调试逻辑（例如序列化一个大对象）。
**现象**：生产环境 CPU 飙升，因为调试代码虽然没有输出（LogLevel=INFO），但数据准备和序列化工作在过滤之前就执行了（Eager Evaluation）。
**调试技巧**：
*   **惰性求值 (Laziness)**：日志的 Payload 应该是一个闭包 `() -> String`，只有在确定要记录时才执行。
*   **零拷贝设计**：不要在观测流中拷贝数据。传递引用或 ID，直到最后落盘时再序列化。
