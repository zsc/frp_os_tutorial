# 第 13 章：存储栈：块层、NVMe、缓存与持久性

## 1. 开篇
在操作系统内核中，**块设备层（Block Layer）** 往往是性能瓶颈与复杂度的集中地。传统的 Linux 块层经历了从单队列（request_queue）到多队列（blk-mq）的演进，其核心逻辑充斥着锁、复杂的电梯调度算法（Elevator Algorithm）以及回调地狱（callback hell）。

在 FRP 的视角下，存储栈不再是一个“存储请求并等待回调”的状态机，而是一个**受控的、高并发的、具备背压能力的流式处理管线**。
*   **输入**：来自文件系统或交换分区的 `IORequest` 事件流。
*   **输出**：来自硬件的 `IOCompletion` 事件流。
*   **中间变换**：调度（排序）、合并（Batching）、RAID 逻辑（组合）、加密（Map）。

本章我们将重构块层，利用 FRP 的特性实现一个天然支持 NVMe 多队列、自动感知内存压力并进行回写的现代存储栈。

**本章学习目标**：
1.  **管线化设计**：将复杂的 `bio` 生命周期拆解为清晰的 Stream Operator 链。
2.  **NVMe 并发模型**：如何用 FRP 的拓扑结构（Topology）映射 NVMe 的 SQ/CQ 硬件队列。
3.  **反应式回写（Reactive Writeback）**：利用 `Signal`（连续信号）实现基于 PID 控制的脏页回写策略。
4.  **组合式 RAID**：用基础算子（`zip`, `race`, `map`）构建 RAID 0/1/5 逻辑。
5.  **一致性屏障**：如何在异步流中实现 `FLUSH`/`FUA` 语义。

---

## 2. 核心架构：从 Bio 到 Event Stream

在传统内核中，`struct bio` 是核心数据结构，它在各层之间传递，并在完成时通过 `bi_end_io` 回调通知上层。在 FRP 内核中，我们废弃回调，改用 **Request/Response Streams**。

### 2.1 存储事件定义
我们定义两种核心事件类型：

```rust
// 这是一个流事件，不是简单的结构体
struct IORequest {
    op: OpCode,           // READ, WRITE, FLUSH, DISCARD
    lba: u64,             // 逻辑块地址
    len: u32,             // 长度
    buffer: DMAHandle,    // 零拷贝的内存句柄（拥有所有权）
    priority: u8,         // 优先级（用于流调度）
    timestamp: Time,      //以此计算延迟
}

struct IOCompletion {
    status: IOStatus,     // SUCCESS, ERROR, RETRY
    transferred: u32,     // 实际传输字节数
    request_id: u64,      // 用于关联上下文
}
```

### 2.2 块层管线概览
整个块层是一个巨大的变换函数 `BlockLayer :: Stream<IORequest> -> Stream<IOCompletion>`。

```text
[ File System / Swap ]
       |
       v (Stream<IORequest>)
+------+---------------------------------------------------+
| Logical Layer (逻辑层)                                   |
| - Splitter: 将大请求切分为硬件限制大小 (max_sectors)     |
| - RAID/LVM: LBA 映射与流分发                           |
+------+---------------------------------------------------+
       |
       v (Mapped Streams)
+------+---------------------------------------------------+
| Scheduling Layer (调度层)                                |
| - Merge Operator: 合并相邻 LBA 请求                      |
| - QoS Scheduler: 优先级队列重排 (Deadline/BFQ logic)     |
+------+---------------------------------------------------+
       |
       v (Optimized Batch Streams)
+------+---------------------------------------------------+
| Hardware Layer (驱动层 - NVMe/SATA)                      |
| - Dispatch: 写入 Submission Queue (SQ)                   |
| - Doorbell: 批量敲响门铃 (Batch Effect)                  |
| - Completion: 轮询 CQ 或响应中断 -> 生成 Completion Event|
+------+---------------------------------------------------+
```

**Rule of Thumb 13.1 (所有权流转)**：
在存储栈中，**Buffer 的所有权随事件流动**。当 `IORequest` 进入流时，上层失去 Buffer 所有权；当 `IOCompletion` 从流中出来时，所有权返还给上层。这避免了复杂的锁和引用计数，天然防止了 Use-After-Free。

---

## 3. 调度与合并：算子化的电梯算法

传统的电梯算法（Elevator Algorithm）试图通过对请求排序来减少磁盘寻道时间（HDD时代）或增加吞吐量（SSD时代）。在 FRP 中，这是一个**有状态的缓冲算子**。

### 3.1 `ReactiveMerger` 算子
这是一个 `window` + `reduce` 的组合。

1.  **Window**: 不会一来请求就发给硬件，而是先进入一个微小的缓冲窗口（例如：等待 50us 或 积攒 64 个请求）。
2.  **Sort**: 在窗口内按 LBA 排序。
3.  **Reduce (Merge)**: 检查 `req[i].end == req[i+1].start`。如果是，则合并为一个大请求。

```text
Input:  [W, LBA=100, len=4] --(10us)--> [W, LBA=104, len=4]
           |
        [ Window Buffer ] <--- 收集
           |
        Logic: Check Adjacency
           |
Output: [W, LBA=100, len=8]  <--- 单个合并后的事件
```

### 3.2 优先级调度 (QoS)
利用 FRP 的 `merge` 算子变体 —— **Weighted Merge**。
假设我们有三个输入流：
*   `RT_Stream` (实时，如日志写入)
*   `Interactive_Stream` (交互，如启动应用)
*   `Background_Stream` (后台，如备份)

调度器算子根据权重（Weight）或令牌（Token）从这些上游流中“拉取（Pull）”事件。如果 `RT_Stream` 有积压，调度器会优先拉取它，直到其为空或配额用尽，才处理 `Background_Stream`。

---

## 4. NVMe 与多队列：拓扑映射

现代 NVMe 设备的核心特性是**多队列（Multi-Queue）**。硬件暴露了 N 个 Submission Queues (SQ) 和 N 个 Completion Queues (CQ)。

在 FRP OS 中，我们不再使用“全局锁保护的单队列”，而是建立与硬件拓扑一致的流图。

### 4.1 Per-Core Stream Topology
我们将流处理图“切片（Shard）”到每个 CPU 核心上。

*   **Topology**: 每个 CPU 核心运行一个独立的 FRP Scheduler。
*   **Binding**: CPU $i$ 上的应用产生的 IO 请求，默认进入 CPU $i$ 的 IO Stream。
*   **Mapping**: CPU $i$ 的 IO Stream 直接连接到 NVMe 的 SQ $i$。

这种设计实现了**完全无锁（Lock-free）**的提交路径。

```text
CPU 0                 CPU 1
+-------------+       +-------------+
| App Context |       | App Context |
+------+------+       +------+------+
       | (Stream)            | (Stream)
       v                     v
+------+------+       +------+------+
| FRP Scheduler|      | FRP Scheduler| <--- 无需跨核同步
| (Merge/QoS) |       | (Merge/QoS) |
+------+------+       +------+------+
       |                     |
       v (Effect)            v (Effect)
+------+------+       +------+------+
| NVMe SQ 0   |       | NVMe SQ 1   | <--- 硬件寄存器
+-------------+       +-------------+
```

### 4.2 门铃批处理 (Doorbell Batching)
写入 NVMe SQ 后，必须写 Doorbell 寄存器通知硬件。写寄存器是昂贵的（uncached memory write）。
FRP  `debounce` 或 `audit` 算子非常适合这里：
*   不要每推入一个 Entry 就响一次门铃。
*   而是：当流中有事件通过时，推入 SQ 内存环，标记“需要响铃”。
*   在当前调度周期的末尾（End of Cycle），如果标记为真，执行一次 Doorbell Write Effect。

---

## 5. 缓存与回写：反馈控制回路

文件系统的 Page Cache 是内存管理的重头戏。脏页（Dirty Page）不能无限积累，否则会导致 OOM。

### 5.1 压力作为信号 (Pressure as Signal)
我们将系统状态建模为连续变化的 `Signal<T>`：
*   `Signal<f64> dirty_ratio`: 全局脏页占内存百分比。
*   `Signal<f64> write_bandwidth`: 当前磁盘写入速率。

### 5.2 反应式回写控制器 (Reactive Writeback Controller)
不需要一个定期醒来的线程（如 `kworker`）去扫描所有 inode。我们构建一个基于信号触发的流。

```text
Signal: dirty_ratio
      |
      v
[ Operator: PID Controller ]
(计算目标回写速率 rate_limit)
      |
      v
Signal: target_write_rate
      |
      v
[ Operator: RateLimiter / Valve ] <---- App Write Stream
```

*   **Low Watermark**: 当 `dirty_ratio < 10%`，阀门全开，不做回写。
*   **Background Threshold**: 当 `dirty_ratio > 10%`，开启后台回写流，速率由 PID 控制。
*   **High Watermark**: 当 `dirty_ratio > 40%`，`Valve` 算子开始对 `App Write Stream` 施加**背压（Backpressure）**。应用层的 `write()` 调用返回的 `Future` 变慢，从而自然减缓产生脏页的速度。

**Rule of Thumb 13.2**：**背压优于阻塞。** 传统的 `balance_dirty_pages` 直接让进程睡眠。FRP 中，我们通过减小流的流速（Demand）来将压力向上传导，这使得调度器依然可以调度其他任务，而不是强制挂起线程。

---

## 6. RAID 与逻辑卷：流的高级组合

RAID 不是特殊的驱动，而是流的组合算子（Combinators）。

### 6.1 RAID 0 (Striping) -> `Router`
将一个流按 LBA 路由到多个下游流。
```rust
let (disk_a_stream, disk_b_stream) = input_stream.partition(|req| {
    (req.lba / STRIPE_SIZE) % 2 == 0
});
```

### 6.2 RAID 1 (Mirroring) -> `Multicast` + `Zip`
写操作需要分发给所有盘，并等待所有盘完成。
```rust
// 写入路径
let write_stream = input_stream.flatMap(|req| {
    let req_a = req.clone_with_ref(); // 增加 buffer 引用计数
    let req_b = req.clone_with_ref();
    
    let future_a = disk_a.write(req_a);
    let future_b = disk_b.write(req_b);
    
    // Zip: 等待两者都完成
    Stream::zip(future_a, future_b)
        .map(|(res_a, res_b)| combine_results(res_a, res_b))
});

// 读取路径：Race (谁快读谁)
let read_stream = input_stream.flatMap(|req| {
    Stream::race(
        disk_a.read(req.clone()), 
        disk_b.read(req.clone())
    )
});
```

### 6.3 RAID 5/6 (Parity) -> `Map` + `Scatter`
这是一个计算密集型算子。
1.  **Map**: 接收 `WriteRequest(Data)`。
2.  **Calc**: 计算 Parity Block (XOR)。
3.  **Scatter**: 生成 N+1 个子请求（N个数据，1个校验），分发给对应磁盘流。
4.  **Join**: 等待所有子请求完成。

---

## 7. 持久性与屏障 (Barriers)

文件系统经常发出 `FLUSH` 或带有 `FUA` (Force Unit Access) 标志的请求，要求“在此之前的数据必须落盘”。

在异步流中，这引入了**顺序依赖**。

### 7.1 Barrier Event
我们在流中插入一种特殊事件 `BarrierEvent`。
*   **语义**：Barrier 就像流中的一道大坝。
*   **Operator 行为**：当 `Merge` 或 `Batch` 算子遇到 Barrier 时：
    1.  停止接收新事件。
    2.  强制将缓冲区内所有积压事件推向下游（Drain）。
    3.  等待下游返回所有积压事件的 Completion。
    4.  发送 Barrier 命令给硬件（如 NVMe FLUSH）。
    5.  等待硬件返回 Barrier Completion。
    6.  恢复处理 Barrier 之后的事件。

---

## 8. 本章小结

本章我们用 FRP 重构了整个存储栈：
1.  **去掉了回调地狱**：用 `Stream<IORequest>` 和 `Stream<IOCompletion>` 替代了 `bio` 和 `bi_end_io`。
2.  **去掉了锁**：利用 Per-Core Stream 和 Sharding 匹配 NVMe 的多队列特性。
3.  **实现了复杂的流控**：用 Signal 和 PID Controller 实现了平滑的脏页回写与背压。
4.  **算子化了逻辑**：RAID 和 IO 调度器变成了标准的流算子（Merge, Zip, Partition）。

这种架构不仅代码更清晰，而且天然适应现代高并发 NVMe SSD，消除了传统内核在锁竞争上的巨大开销。

---

## 9. 练习题

### 基础题

**练习 13.1：模拟简单的请求合并器**
*   **目标**：编写伪代码实现 `Merger` 算子。
*   **输入**：`Stream<Event>`，其中 Event 包含 `lba` 和 `len`。
*   **逻辑**：维护一个简单的 `Vec<Event>` 缓冲区。每当新事件到达，检查能否与缓冲区最后一个事件合并。如果缓冲区满或超时，发射整个缓冲区。
*   **提示**：使用 `scan` 算子维护缓冲区状态，或者自定义一个 `Transformer`。

<details>
<summary><strong>参考答案思路</strong></summary>

```rust
// 伪代码
stream.scan((buffer, output_queue), event) {
    if buffer.can_merge(event) {
        buffer.merge(event);
        return (buffer, []); // 不产生输出
    } else {
        let old_buffer = buffer.clone();
        buffer.reset(event);
        return (buffer, [old_buffer]); // 发射旧的合并块
    }
}
```
</details>

**练习 13.2：RAID 1 读取负载均衡**
*   **目标**：改进 RAID 1 读取逻辑。不要总是 `Race`（竞争），而是根据磁盘当前的“待处理请求数”队列深度（Queue Depth）来选择。
*   **提示**：将 Queue Depth 建模为 `Signal<u32>`。使用 `sample` 算子在请求到达时获取当前深度。

<details>
<summary><strong>参考答案思路</strong></summary>

1.  每个磁盘流维护一个 `Signal<u32> q_depth`。
2.  `ReadStream.withLatestFrom(diskA.q_depth, diskB.q_depth)`。
3.  在 map 函数中：`if depthA < depthB { send to A } else { send to B }`。
</details>

### 挑战题

**练习 13.3：实现电梯算法的“防饥饿”机制**
*   **背景**：简单的合并排序可能导致远端扇区的请求永远得不到处理（饥饿）。
*   **任务**：设计一个算子，既能按 LBA 排序合并，又能保证每个请求在 `MAX_LATENCY` 时间内必须被发出。
*   **提示**：这是 `Deadline` 调度。每个事件带有一个 `deadline` 时间戳。排序时使用 `(deadline, lba)` 作为复合键？或者使用双队列模型？

<details>
<summary><strong>参考答案思路</strong></summary>

设计一个 `DeadlineSortOperator`：
1.  内部维护两个队列：`SortedQueue`（按 LBA 排）和 `ExpiredQueue`（FIFO）。
2.  周期性检查（Timer Tick）：如果 `SortedQueue` 中有请求超时，移入 `ExpiredQueue`。
3.  发射策略：优先清空 `ExpiredQueue`，然后才从 `SortedQueue` 发送请求。
4.  这本质上是 Linux `deadline` 调度器的 FRP 翻版。
</details>

**练习 13.4：处理 NVMe 的 PRP/SGL 表**
*   **背景**：NVMe 不直接接受 Buffer 指针，而是需要 Physical Region Page (PRP) 列表。这需要内存转换。
*   **任务**：这个转换步骤应该放在流的哪里？是作为 `map` 算子，还是作为 Effect 的一部分？分析利弊。

<details>
<summary><strong>参考答案思路</strong></summary>

*   **方案 A (Map算子)**：在进入硬件队列前，增加一个 `PrepareDMA` 算子。
    *   利：纯逻辑，可并行计算，不阻塞硬件提交。
    *   弊：如果转换失败（内存碎片严重无法构建 PRP），需要在流中间处理错误。
*   **方案 B (Effect)**：在最终写入 SQ 寄存器前一刻做。
    *   利：逻辑简单。
    *   弊：会增加关键路径的延迟，阻塞其他流。
*   **结论**：推荐方案 A。FRP 鼓励将计算（构建 PRP List）与副作用（写寄存器）分离。
</details>

**练习 13.5：实现异步的 Barrier/Flush 逻辑**
*   **任务**：设计一个状态机算子，正确处理 Barrier 事件。确保 Barrier 之前的请求全部完成（收到 Completion）后，才发出 Barrier 命令。
*   **提示**：你需要维护一个计数器 `pending_count`。

<details>
<summary><strong>参考答案思路</strong></summary>

状态机状态：`Normal`, `Draining`, `Flushing`。
1.  **Normal**: 接收请求，`pending_count++`，转发请求。收到完成，`pending_count--`。
2.  **收到 Barrier**: 转入 `Draining` 状态。暂停接收上游新请求（缓存住）。
3.  **Draining**: 等待 `pending_count` 变为 0。变为 0 时，发出硬件 Flush 命令，转入 `Flushing`。
4.  **Flushing**: 等待 Flush 完成事件。收到后，转回 `Normal`，并开始处理之前缓存的请求。
</details>

---

## 10. 常见陷阱与错误 (Gotchas)

### 10.1 内存分配死锁 (Memory Allocation Deadlock)
*   **场景**：内存极其紧张。需要回写脏页来释放内存。
*   **错误**：为了回写脏页，文件系统构造 `IORequest`，这需要 `malloc` 分配存。但内存已满，`malloc` 阻塞等待回收。死锁。
*   **FRP 修正**：存储栈的所有算子（Merge, Split, SGL construction）必须使用 **Mempool Reserve**（预留内存池）。这些池子在系统启动时分配，保证至少能让“回写路径”畅通无阻。在 FRP 中，这意味着某些算子不仅要有 Input Stream，还要有一个 `ResourcePool` 上下文。

### 10.2 虚假的完成 (Fake Completion)
*   **场景**：磁盘带有写缓存。硬件返回“写入完成”，其实数据还在磁盘的 DRAM 里。掉电数据丢失。
*   **错误**：依赖普通 Completion 认为数据已持久化。
*   **修正**：区分 `Volatile Completion` 和 `Durable Completion`。只有发送了 `FLUSH` 或 `FUA` 请求后的 Completion 才是持久化的。在流类型系统中，可以定义 `DurableEvent<T>` 来显式区分。

### 10.3 尾延迟与队头阻塞 (Head-of-Line Blocking)
*   **场景**：一个 4MB 的巨型读请求堵塞了 NVMe 队列。后面紧跟的优先级 4KB 读请求被迫等待。
*   **错误**：直接将大请求推入硬件队列。
*   **修正**：**切片算子 (Slicer Operator)**。在合并之前或之后，强制将所有请求切分为最大 128KB（视硬件而定）的 Chunk。虽然增加了 IOPS，但极大降低了系统抖动，保证了公平性。

### 10.4 信号的采样率
*   **场景**：利用 `Signal` 做回写控制。如果 `Signal` 更新频率太高（例如微秒级），控制器的计算开销会吃掉 CPU。如果太低（秒级），对突发流量反应迟钝。
*   **修正**：使用 `debounce` 或 `sample(interval)` 算子来控制反馈回路的频率。通常 10ms-100ms 的控制周期对磁盘 IO 来说足够了。
