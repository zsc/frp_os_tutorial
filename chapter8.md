# 第 8 章：内存管理：压力反馈回路与一致性

> **学习目标**：
> 1.  **范式转换**：从“内存池+锁”的静态视图，转向“供给流 vs 需求流”的动态视图。
> 2.  **流水线化**：掌握如何将缺页异常（Page Fault）处理为非阻塞的异步事件流水线。
> 3.  **控制理论**：利用 FRP 的信号（Signal）构建 PID 控制器，实现精细的内存回收与背压（Backpressure）。
> 4.  **分布式一致性**：理解多核 TLB 一致性维护在 FRP 中等价于分布式系统的“消息广播与确认”。

---

## 8.1 核心冲突：为什么传统内存管理难以维护？

在 Linux 或 Windows 内核中，内存管理（MM）子系统通常是锁竞争最激烈的地方。
*   **全局状态争用**：所有核心都在争抢全局或分区的 LRU 链表锁。
*   **隐式控制流**：分配内存可能导致直接回收（Direct Reclaim），进而触发磁盘 I/O，导致分配路径的延迟不可预测。
*   **OOM 的暴力美学**：当内存耗尽时，内核往往缺乏优雅的降级手段，只能随机“杀进程”。

在 FRP 架构中，我们引入以下核心抽象：

1.  **物理内存**：不仅是资源，更是**随时间变化的信号 (Signal)**。
2.  **分配行为**：不是同步函数调用，而是**异步请求流 (Request Stream)**。
3.  **虚拟映射**：是物理状态与权限配置的**派生视图 (Derived View)**。

### Rule-of-Thumb 8.1
> **内存即流体 (Memory as Fluid)**：
> 不要把内存看作一个个固定的块（Block）。把它看作水流。分配请求是水龙头，回收机制是排水口。如果不加控制，水池会溢出（OOM）。FRP 的任务是构建阀（Backpressure）和水位传感器（Pressure Signals）。

---

## 8.2 物理层：伙伴系统的流式重构

物理页分配器（Physical Page Allocator）是内存管理的基石。传统的伙伴系统（Buddy System）管理着 $2^0$ 到 $2^{11}$ 页大小的内存块。

### 8.2.1 状态模型：分阶信号池

我们将每个阶（Order）的空闲链表建模为一个独立的 **Behavior**（行为/信号）。

```ascii
[ Order 0 Behavior ] <---> [ Order 1 Behavior ] <---> ... <---> [ Order MAX ]
(Count: 50, Pages: [...])   (Count: 12, Pages: [...])
       ^                           ^
       | Split/Merge Events        |
       v                           v
[ Alloc Request Router ]
```

*   **输入流**：`Stream<AllocReq { order, flags, constraints }>`
*   **输出流**：`Stream<Result<PageFrame, Error>>`

### 8.2.2 响应式分配逻辑

当一个 `AllocReq(order=k)` 到达时，系统不再执行命令式代码，而是触发流变换：

1.  **检查当前阶**：查看 `Order k`  Behavior 是否有空闲页。
    *   *Hit*：发出 `TakeEvent`，更新状态，输出页面。
2.  **向上借用（分裂）**：如果为空，向 `Order k+1` 发送一个 `SplitRequest` 事件。
    *   这是一个**副作用**，会产生两个 `Order k` 的页面。
    *   FRP 允许我们将“内存碎片化”显式化：我们可以实时观测 `SplitRequest` 的频率，以此作为系统碎片化程度的信号。
3.  **向下合并（释放）**：当页面释放流（Free Stream）输入页面时，系统检查其“伙伴”的状态。
    *   如果伙伴也空闲，触发 `MergeEvent`，页面不进入当前阶，而是组合后推送到 `Order k+1` 的输入流。

**优势**：通过监控 `Split` 和 `Merge` 事件流的比例，我们可以自动调整内存规整（Compaction）策略的激进程度，而无需硬编码阈值。

---

## 8.3 虚拟层：缺页异常流水线 (The Page Fault Pipeline)

这是本章的重点。传统 OS 中，缺页异常处理程序（Page Fault Handler）是一个极其复杂的同步函数，可能休眠、读盘、拿锁。

在 FRP OS 中，缺页异常被视为**从硬件流入内核的事件流**。

### 8.3.1 架构图：异步处理管线

```ascii
(User Thread T1)    (Hardware)             (Reactive Kernel Loop)
      |                 |                             |
      | Access 0x1000   |                             |
      X (Trap)--------->|                             |
      |                 +--[ Raw Fault Event ]------->|
(Suspended)                                           |
                                                      v
                                           [ 1. Context Capture ]
                                           (ThreadID, FaultAddr, ErrCode)
                                                      |
                                                      v
                                           [ 2. VMA Lookup Operator ]
                                           (Find logical segment: File? Anon? Stack?)
                                                      |
          +-----------------------+-------------------+------------------+
          | (Case: Anon Alloc)    | (Case: File-backed / Swap)       | (Case: COW)
          v                       v                                  v
    [ Alloc Request ]       [ IO Request Stream ]              [ Copy Request ]
          |                       | (Async DMA)                      |
          v                       v                                  v
    [ Page Ready ]          [ IO Complete Event ]              [ Copy Complete ]
          |                       |                                  |
          +-----------------------+-------------------+--------------+
                                                      |
                                                      v
                                           [ 3. PTE Update Effect ]
                                           (Write PageTable, Flush TLB)
                                                      |
                                                      v
(Resumed) <--------------------------------[ 4. Resume Thread Signal ]
```

### 8.3.2 关键算子设计

1.  **Batching Operator (批处理)**：
    *   如果同一进程的多个线程（或预取逻辑）几乎同时触发相邻地址的缺页，`bufferTime(50us)` 或 `groupBy(PageFrame)` 算子可以将它们合并。
    *   对于文件映射，这意味着将 4 次 4KB 的读取请求合并为 1 次 16KB 的 I/O 请求。

2.  **Debounce Operator (防抖/推迟)**：
    *   对于 Copy-On-Write (COW)，如果探测到“短命”的写入（例如写后立即释放），我们可以引入微小的延迟。如果页面在 10us 内被释放，则无需执行物理复制。

3.  **Backpressure Valve (背压阀)**：
    *   如果全局内存压力信号过高，缺页处理流水线可以主动**增加延迟**（例如，暂缓发出 `Resume Signal`）。这比让所有进程卡在自旋锁上要好得多，它给了后台收机制喘息的时间。

---

## 8.4 内存回收：基于控制理论的反馈回路

传统 OS 的回收线程（如 `kswapd`）通常基于简单的“高/低水位线”逻辑。FRP 允许我们构建真正的 PID 控制器。

### 8.4.1 压力信号 (The Pressure Signal)

我们定义系统当前的**内存压力** $P(t)$ 为一个 0 到 1.0 之间的连续信号。

$$
P(t) = w_1 \cdot \text{Usage}(t) + w_2 \cdot \frac{d(\text{Usage})}{dt} + w_3 \cdot \text{FaultRate}(t)
$$

*   $\text{Usage}(t)$: 物理内存使用率。
*   $\frac{d(\text{Usage})}{dt}$: 使用率的增长速度（一阶导数）。如果增长极快，即使当前有空闲，压力也很大。
*   $\text{FaultRate}(t)$: 缺页频率，代表未来的分配需求。

### 8.4.2 响应式回收策略

不同的内存持有者（Caches）订阅这个压力信号，并根据阈值定义行为：

1.  **Slab Cache (内核对象缓存)**：
    *   `Pressure < 0.5`: 懒惰模式，保留对象以备后用。
    *   `Pressure > 0.5`: 订阅流触发 `scan_objects`，释放未使用的 slab。
    *   `Pressure > 0.8`: 激进模式，甚至回收最近使用的对象。

2.  **Page Cache (文件缓存)**：
    *   这是最大的弹性池。
    *   当 `Pressure` 升高，LRU 淘汰流（Eviction Stream）的速率随之线性增加。
    *   **脏页回写**：这也是一个流。`Pressure` 越高，脏页回写流的并发度（Concurrency）越高，将脏页清洗为干净页以便回收。

3.  **OOM Killer (最后的防线)**：
    *   不再是一个突然唤醒的刺客。
    *   当 `Pressure > 0.95` 且持续时间超过 $T_{critical}$，触发 `TerminatorStream`。
    *   该流通过算子计算各进程的 `oom_score`，并发出 `KillSignal`。

---

## 8.5 一致性：TLB Shootdown 与 RCU

在多核环境下，修改页表需要所有核心刷新 TLB（Translation Lookaside Buffer）。这是一个典型的分布式一致性问题。

### 8.5.1 TLB 刷新即广播流

我们将 TLB 刷新操作建模为 **Pub/Sub** 模型：

1.  **Source**: 发起修改的核心（Initiator）发出 `TLBInvalidateEvent(Range)`。
2.  **Bus**: 内核事件总线将此事件广播给所有相关的 CPU 核心流（Core Streams）。
3.  **Effect**: 每个核心在其空闲循环或中断处理中响应此事件，执行 `invlpg` 指令。
4.  **Ack**: 每个核心处理完后，向 `AckStream` 发送完成信号。
5.  **Barrier**: Initiator 使用 `zip` 或 `combineLatest` 算子等待所有 Ack 到达。
    *   *优化*：FRP 的组合性使得我们可以轻松实现“懒惰刷新”——如果某个核心正运行在用户态且不涉及该地址空间，它可以推迟响应。

### 8.5.2 RCU (Read-Copy-Update)

RCU 在 FRP 中非常自然，因为 FRP 鼓励不可变数据结构：

*   **更新 (Update)**：发布一个新的数据结构版本（New Signal Value）。
*   **发布 (Publish)**：原子地切换全局指针。
*   **宽限期 (Grace Period)**：
    *   在传统 OS 中，这是通过检测上下文切换实的。
    *   在 FRP 中，宽限期结束是一个**派生事件**：`AllReadersFinishedEvent`。
    *   我们维护一个 `ReaderCountSignal`。旧资源的释放操作被放入 `DeferredFreeStream`，该流被 `ReaderCountSignal == 0` 的事件门控（Gated）。

---

## 8.6 常见陷阱与错误 (Gotchas)

### 8.6.1 递归分配死锁 (The Re-entrant Allocation Deadlock)
*   **场景**：内存压力极高 -> 触发回收 -> 回收过程（如写文件）需要分配元数据 -> 内存不足 -> 等待回收 -> **死锁**。
*   **FRP 表现**：流图中的环路（Cycle）。
*   **解决方案**：
    1.  **MemPool Segregation**：回收路径（Reclaim Path）上的所有算子必须使用预留的、独立的内存池（Emergency Reserves）。
    2.  **Type System Check**：利用 Rust 或静态分析，标记某些流为 `NoAlloc`，确保这些流的算子内部不进行堆分配。

### 8.6.2 惊群效应 (Thundering Herd)
*   **场景**：一个共享页变为可用（例如 IO 完成），唤醒了 100 个等待该页的线程。
*   **FRP 表现**：一个 `CompletionEvent` 瞬间触发 100 个下游流的运算。
*   **解决方案**：使用 `take(1)` 或 `queue` 算子。将等待者组织成队列，事件只流向队列头部，而不是广播给所有人。

### 8.6.3 优先级反转 (Priority Inversion)
*   **场景**：低优先级的流（如日志归档）占据了 IO 带宽或锁，导致高优先级流（UI 渲染缺页）被阻塞。
*   **解决方案**：**带优先级的流合并 (Prioritized Merge)**。
    *   调度器不仅仅调度 CPU，还要调度内存请求流。
    *   当 `HighPriStream` 有事件时，`Arbiter` 算子应暂停 `LowPriStream` 的处理。

---

## 8.7 本章小结

在 FRP 化的操作系统中：
1.  **物理内存**是受供需关系影响的动态**信号**。
2.  **缺页处理**是高度并发的、非阻塞的**事件处理管线**，而非单一的异常处理函数。
3.  **内存回收**不再是被动的清理工作，而是由**数学模型（PID）**驱动的主动控制系统。
4.  **一致性**通过显式的事件广播和版本控制（RCU）来实现，减少了对粗粒度锁的依赖。

这种架构使得内存系统的行为具有了前所未有的**可观测性**——每一处内存分配、每一次碎片化分裂、每一毫秒的压力波动，都是可记录、可回放的数据流。

---

## 8.8 练习题

### 基础题

<details>
<summary><strong>1. LRU 算法的流式表达</strong></summary>

**题目**：实现一个简单的 LRU 页面淘汰逻辑。输入是 `Stream<PageAccessEvent>`（每当页面被访问时触发，实际上通常由时钟中断扫描 Accessed Bit 产生），输出是 `Stream<PageToEvict>`。

**提示**：使用 `map` 更新时间戳，使用 `sort` 或优先队列维护顺序。

**参考答案**：
1.  状态：维护一个 `Map<PageID, LastAccessTime>`。
2.  输入流处理：`AccessStream.subscribe(pageId => map.set(pageId, now()))`。
3.  淘汰流：当需要淘汰时（由压力信号触发），对 Map 按 Time 排序，取最小值对应的 PageID 发送到输出流。
4.  *进阶*：在内核中这通常是近似 LRU（Clock 算法）。这可以建模为通过 `ScanStream` 周期性地检查并重置 `Accessed` 位的过程。
</details>

<details>
<summary><strong>2. 缺页统计指标 (Metrics)</strong></summary>

**题目**：如何通过组合流算子，计算“最近 1 秒内的平均缺页耗时”？假设输入流包含 `Stream<FaultStart>` 和 `Stream<FaultEnd>`。

**提示**：使用 `zip` 或关联 ID 来匹配开始和结束事件，然后计算差值，最后使用滑动窗口。

**参考答案**：
1.  `FaultDurations = FaultEnd.withLatestFrom(FaultStart, (end, start) => end.time - start.time)`。注意需要通过 FaultID 匹配。
2.  `MetricStream = FaultDurations.windowTime(1000ms).map(window => window.average())`。
</details>

<details>
<summary><strong>3. 预留池机制</strong></summary>

**题目**：为了防止死锁，我们需要一个 `EmergencyPool`。请设计一个算子 `alloc_with_fallback(normal_stream, emergency_stream)`。

**提示**：使用 `catchError` 或 `switch` 逻辑。

**参考答案**：
1.  尝试从 `NormalPool` 分配。
2.  如果返回 `Empty` 或 `Error`，检查当前上下文是否具有 `Reclaimer` 权限。
3.  如果有权限，切换到从 `EmergencyPool` 分配。
4.  如果无权限，返回 `Wait` 或 `OOM`。
</details>

### 挑战题

<details>
<summary><strong>4. NUMA 感知的页面迁移流</strong></summary>

**题目**：在 NUMA 架构下，如果一个进程被调度到了远程 CPU 运行，其内存访问变慢。设计一个“自动迁移（Auto-Migration）”机制。输入包括 `SchedulerEvent`（进程移动）和 `PerfCounterEvent`（远程内存访问次数）。

**提示**：这不是立即发生的。需要通过积分（accumulation）确认这是一种长期行为。

**参考答案**：
1.  **监测**：订阅 `PerfCounterStream`。如果 `RemoteAccess / TotalAccess > Threshold`，成一个 `MigrationHint` 事件。
2.  **决策**：`MigrationController` 接收 Hint。如果该页面最近频繁触发 Hint，且目标 NUMA 节点有空闲内存（`TargetNodeFreeSignal` 高）。
3.  **执行**：生成 `PageMigrateTask` 进入工作队列。
4.  **操作**：分配新页 -> 复制数据 -> 原子更新页表 -> 释放旧页。整个过程是异步的，不能阻塞应用运行。
</details>

<details>
<summary><strong>5. 零拷贝网络接收 (Zero-Copy Receive) 的生命周期管理</strong></summary>

**题目**：网卡 DMA 直接将数据写入物理页。该页随后被映射到用户空间（mmap）。如何使用流来保证：在用户进程处理完之前，该页不被复用？在用户进程处理完后，该页能自动归还给网卡接收环（Ring Buffer）？

**提示**：将页面看作在两个所有者（NIC 驱动流、用户进程流）之间传递的 Token。

**参考答案**：
1.  **NIC Stream** 生产 `FilledPage`。
2.  该页面进入 **User Mapping Operator**，引用计数 +1，并映射到用户态。
3.  用户态通过 `Stream<PacketProcessed>` 通知内核处理完毕（或者通过 munmap）。
4.  内核算子捕获该事件，解除映射，引用计数 -1。
5.  **RecycleOperator** 订阅引用计数归零事件，将该页重新推入 **NIC Receive Ring** 的空闲槽位。
</details>

<details>
<summary><strong>6. 验证：形式化证明分配器的无死锁属性</strong></summary>

**题目**：(开放性思考) 如果整个内存子系统是基于流和算子的，我们如何证明在“回收流”能够产生空闲页的前提下，系统永远不会死锁？

**提示**：将系统建模为有向图，分析依赖关系和资源消耗率。

**参考答案**：
1.  建立 **Resource Dependency Graph**。节点是流变换算子，边是数据流。
2.  标记 **Source Operators**（如回收器）和 **Sink Operators**（如分配器）。
3.  证明属性：`ProductionRate(Reclaim) >= ConsumptionRate(Alloc)` 在稳态下成立。
4.  明属性：回收路径上的所有算子 $Op_{reclaim}$ 都不依赖于 `AllocStream`（即无环）。或者证明它们仅依赖于 `EmergencyPool`，且 `EmergencyPool` 的容量大于回收路径的最大并发深度。
</details>
