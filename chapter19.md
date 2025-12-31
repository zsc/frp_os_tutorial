# `chapter19.md`

# 第 19 章：可靠性与故障恢复：自愈、回滚与升级

## 开篇段落

在传统操作系统中，错误处理是一个防御性的、充满副作用的、且难以推理的领域。一个空指针解引用或硬件异常，往往会导致整个内核的崩溃（Kernel Panic），终止所有正在运行的工作。恢复通常意味着缓慢的重启和可能的数据一致性检查（如 `fsck`）。这种“全有或全无”的可靠性模型在现代分布式和高可用性系统中显得尤为脆弱。

本章将彻底颠覆这一观念。借助函数式反应式编程（FRP）的核心思想，我们将**故障（Faults）**、**错误（Errors）** 和 **恢复（Recovery）** 建模为系统中的一等公民——它们不再是控制流的终点，而是可被观测、变换和处理的数据流。我们将学习如何利用监督树（Supervision Trees）构建自愈统，如何通过事件溯源（Event Sourcing）实现崩溃后的瞬时状态恢复，以及如何利用流的可组合性实现内核模块的在线热升级（Hot Upgrade）与自动回滚。本章的目标是构建一个不仅能容忍故障，更能从故障中学习和自适应的“反脆弱”操作系统内核。

---

## 19.1 故障分类：理解你的敌人

在设计恢复策略之前，我们必须对故障进行分类。不同的故障类型需要截然不同的处理流。

*   **瞬态故障 (Transient Faults)**：临时性问题，通常重试即可解决。例如，由于网络拥塞导致的数据包丢失，或由于宇宙射线引发的单次内存位翻转。
*   **间歇性故障 (Intermittent Faults)**：在特定负载或条件下偶尔出现的故障。例如，只有在高温下才会出错的硬件，或在高并发下才会触发的竞态条件。
*   **永久性故障 (Permanent Faults)**：硬件的物理损坏或软件中的确定性 Bug。例如，磁盘坏道、内存损坏、逻辑错误。重试是无效的。
*   **资源耗尽 (Resource Exhaustion)**：内存溢出（OOM）、磁盘空间满、句柄/PID 耗尽。这是一种系统状态，而非单点错误。
*   **一致性破坏 (Consistency Corruption)**：数据结构或状态机进入了非法或矛盾的状态。例如，文件系统的元数据不一致，或双向链表断裂。
*   **拜占庭故障 (Byzantine Faults)**：组件不仅失败，还可能发送恶意或误导性的信息。这在安全关键和分布式系统中是主要威胁。

FRP 模型允许我们为每种故障定义不同的处理管线，而不是用一个统一的 `if (error) return -1;` 来处理所有情况。

---

## 19.2 监督树：构建自愈的组织架构

借鉴 Erlang/OTP 的核心思想，我们将内核组件组织成一个层级监督树。一个父组件（Supervisor）的唯一职责就是监控其子组件（Workers），并在它们失败时根据预设策略进行恢复。

*   **Worker**：执行具体任务流。例如，一个网卡驱动流、一个 TCP 连接处理流、一个文件系统日志写入流。
*   **Supervisor**：一个高阶算子，它不执行业务逻辑，而是订阅其子 Worker 流的“生命周期事件”（如完成、错误）。

**监督策略 (Supervision Strategy)**：

1.  **一对一 (One-for-One)**：如果一个 Worker 失败，只重启那一个 Worker。这是最常见的策略，适用于 Worker 之间相互独立的场景（例如，两个独立的 USB 设备驱动）。
2.  **全体对一 (One-for-All)**：如果一个 Worker 失败，重启所有由该 Supervisor 管理的 Workers。适用于 Worker 之间紧密耦合的场景（例如，一个音视频解码管线中，音频流或视频流任何一方出错，整个管线都需重置）。
3.  **剩余对一 (Rest-for-One)**：如果一个 Worker 失败，重启所有在该 Worker *之后* 启动的 Workers。适用于存在启动顺序依赖的场景。

```text
       [ Root Supervisor (Kernel Panic on failure) ]
                      |
      +---------------+----------------+
      |                                |
 [Storage Supervisor]           [Network Supervisor]
 (Strategy: One-for-One)        (Strategy: One-for-All)
      |                                |
  +---+-----------+                +---+----------------+
  |               |                |                    |
[IDE Driver] [NVMe Driver]    [TCP/IP Stack]    [Ethernet Driver]
  (Worker)       (Worker)         (Worker)             (Worker)

// 场景分析:
// 1. NVMe Driver 发生瞬态 DMA 错误.
// 2. NVMe Driver 流发出 Error 事件.
// 3. Storage Supervisor 捕获到 Error.
// 4. 根据 One-for-One 策略, Supervisor 取消对旧 NVMe Driver 流的订阅,
//    执行硬件重置 Effect, 然后重新创建并订阅一个新的 NVMe Driver 流.
// 5. IDE Driver 和整个网络栈完全不受影响.
```

在 FRP 中，"重启一个 Worker" 意味着：
1.  取消（Dispose）对失败流的订阅。
2.  执行必要的清理 `Effect`（如放硬件资源）。
3.  重新执行创建该流的工厂函数，并重新订阅。

---

## 19.3 事件溯源恢复：把崩溃当作时间旅行

FRP 内核的核心是状态派生。`State = scan(InitialState, EventStream)`。这意味着，如果我们能持久化 `EventStream`，我们就能在任何时候重建 `State`。这就是事件溯源（Event Sourcing）的精髓。

*   **内核日志即事件流**：所有改变系统状态的意图（系统调用、中断、配置变更）首先被序列化为一个事件，写入一个高吞吐的预写日志（Write-Ahead Log, WAL）。这个 WAL 就是我们的持久化事件流。
*   **崩溃恢复流程**：
    1.  **加载快照 (Snapshot)**：系统从磁盘加载最近一次的一致性状态快照。
    2.  **重放日志 (Replay Log)**：从快照的时间点开始，顺序读取 WAL 中的事件，并应用到内存状态机上。
    3.  **进入正常模式**：重放完成后，内存状态与崩溃前完全一致，系统可以开始受新的实时事件。

这个过程极快，因为它主要是纯计算（内存操作），避免了传统 `fsck` 的大量随机磁盘 I/O。

**关键挑战：副作用屏蔽 (Effect Fencing)**
在重放期间，我们不能重复执行那些与外部世界交互的副作用（Effects）。例如，我们不能再次向网络发送数据包，或再次向磁盘写入数据。

```text
                 +-------------------+
Event Stream --> | Core Logic (Pure) | --+--> State Update
                 +-------------------+   |
                                       |
                   [System Mode Signal]--+
                       (Normal/Replay)   |
                                       v
                             +-------------------+
                             | Effect Interpreter|
                             +-------------------+
                                   |       | (Mode=Replay? Discard)
                                   v       v
                                 [NIC]   [Disk]
```
我们的架构通过引入一个**运行时模式信号 `SystemMode`** 来解决这个问题。
*   **`SystemMode = Normal`**: `Effect` 会被真实地执行。
*   **`SystemMode = Replay`**: `Effect Interpreter` 会直接丢弃或仅验证（validate）那些标记为非幂等（non-idempotent）的 `Effect`。

---

## 19.4 快照与一致性切面

无限重放事件日志是不现实的。系统需要定期创建状态快照（Checkpoints）来截断日志，加速恢复过程。

一个**一致性快照（Consistent Snapshot）** 意味着快照捕获的系统状态，是在某个逻辑时间点上，所有因果相关的事件都已处理完毕的状态。

在 FRP OS 中，这变得相对简单：
1.  **触发流**：创建一个触发器流，例如 `Stream.merge(Timer(30s), EventCounter.buffer(10000))`。
2.  **暂停输入**：当触发器触发时，短暂地暂停（或缓冲）所有外部事件源（如中断）。
3.  **捕获状态**：向所有有状态的算子（`scan`, `statefulMap`）发出一个 `QueryState` 请求，收集它们的当前值。
4.  **序列化**：将收集到的状态集合序列化到持久存储。
5.  **恢复输入**：恢复事件源的处理，并截断旧的事件日志。

---

## 19.5 滚动升级与热补丁：动态替换行为

FRP 强制分离了**状态（State）**和**行为（Behavior/Transformation）**。行为只是应用在流上的纯函数或算子。这为在线升级提供了前所未有的灵活性。

我们可以将一个内核子系统（如调度器、文件系统缓存策略）从版本 V1 升级到 V2，而无需重启系统。

**升级流程**：

1.  **加载新行为**：动态加载包含 V2 版本算子的代码模块。
2.  **A/B 路由**：使用一个控制信号 `VersionSignal`，通过 `switchLatest` 或 `flatMap` 算子，将输入事件流路由到 V1 或 V2 算子上。
3.  **状态迁移**：
    a.  暂停对 V1 的输入。
    b.  调用 `V1.exportState()` 导出其当前内部状态（例如，调度器中的任务队列，缓存中的条目）。
    c.  调用 `V2.importState(state)` 将状态注入新的 V2 实例。
4.  **切换**：将 `VersionSignal` 的值从 `V1` 切换到 `V2`。现在所有新事件都流经 V2。
5.  **金丝雀发布与回滚**：切换后，监控一个关键性能指标流（`PerformanceStream`，如延迟、吞吐量）。如果指标在一段时间内（例如，`Timer(60s)`）恶化，自动将 `VersionSignal` 切回 `V1`，实现自动回滚。如果一切正常，则可以卸载 V1 模块。

```text
                  +----------------------+
Input Stream ---> |                      |
                  |  switchLatest(       |      ---> Output Stream
                  |    VersionSignal.map |
                  |      (v -> v==V1 ?   |
                  |       V1_Operator :  |
                  |       V2_Operator)   |
                  |    )                 |
                  +----------------------+
```

---

## 19.6 本章小结

*   **故障即数据**：错误不再是异常控制流，而是 `Error Stream` 中的事件，可以被过滤、变换、合并和监控。
*   **监督即架构**：通过分层的监督树，我们将故障恢复逻辑从业务逻辑中解耦，实现了组件化的、可预测的自愈行为。
*   **重放即恢复**：利用事件溯源和快照，系统崩溃恢复从一个漫长且不确定的过程，变成了一个快速、确定性的计算过程。
*   **副作用是边界**：严格隔离纯状态计算和与外部世界的交互（Effects），是实现安全重放和可测试性的关键。
*   **行为可替换**：将系统行为建模为可组合的流算子，使得在线升级和回滚成为一种标准的、低风险的操作。

---

## 19.7 练习题

### 基础题

<details>
<summary>1. 重试算子设计 (Retry Operator)</summary>

**题目**：
设计一个 `retryWithBackoff` 算子。
输入：一个可能失败的流 `Stream<Result<Data, Error>>`。
要求：如果流发出 Error，则重新订阅源流，重试次数上限为 `N`，每次重试等待时间指数增长（1ms, 2ms, 4ms...）。
输出：一个最终的数据流或失败信号。

**Hint**：
需要用到 `flatMap` 或 `switchLatest` 来切换到新的尝试流。还需要引入一个定时器流来控制延迟。

**参考答案**：
1.  **输入**：`SourceStream`。
2.  **状态**：`RetryCount` (Signal)。
3.  **变换逻辑**：
    *   使用 `catchError` 或类似的算子捕获 `SourceStream` 的错误事件。
    *   在错误处理函数中，检查 `RetryCount` 是否小于 `N`。
    *   如果是，则返回一个 `TimerStream`，其延迟由 `2^RetryCount` 计算得出。这个 `TimerStream` 完成后，再 `flatMap` 回 `SourceStream` 本身，形成递归重试。
    *   `RetryCount` 在每次错误时递增。
    *   如果 `RetryCount >= N`，则将错误向下游传播，终止重试循环。
</details>

<details>
<summary>2. 监督树层级 (Hierarchy)</summary>

**题目**：
假设有一个 USB 子系统。
- L1: USB 控制器驱动流。
- L2: 具体的鼠标驱动流 和 键盘驱动流（依赖 L1）。
- L3: 用户输入聚合流（依赖 L2）。
如果 L1（控制器）崩溃并发出 Reset 信号，L2 和 L3 应该发生什么？用 FRP 的术语描述。

**Hint**：
思考依赖流的生命周期。如果上游流 `complete` 或 `error`，下游通常也会终止。这里需要一种“级联重置”机制。

**参考答案**：
1.  **错误传播**：L1 流发出一个致命的 `Error` 事件并终止。
2.  **Supervisor 响应**：管理 L1, L2 的 Supervisor 捕获到 L1 的 `Error`。
3.  **级联终止**：由于 L2（鼠标和键盘驱动）依赖于 L1，它们对 L1 的订阅会因上游终止而自动终止。这会级联导致 L3 也终止。这是一种自然的、结构化的清理。
4.  **重启策略**：Supervisor 根据其策略（例如 `One-for-All`，因为 L2 依赖 L1）决定重启整个 USB 栈。
5.  **恢复过程**：
    *   Supervisor 执行重置 L1 硬件的 `Effect`。
    *   重新创建 L1 流。
    *   一旦 L1 初始化成功并发出 `Ready` 事件，Supervisor 重新创建 L2 的流并让它们订阅新的 L1。
    *   接着，L3 也被重新创建并订阅新的 L2 流。整个子系统恢复服务。
</details>

<details>
<summary>3. 周期性快照 (Periodic Snapshot)</summary>

**题目**：
文件系统每处理 1000 个写操作事件，或者每过 30 秒（以先到者为准），就需要生成一个 Checkpoint。请描述如何组合流来实现这个触发逻辑。

**Hint**：
`buffer`、`window` 或 `sample` 类算子。需要组合计数器流和定时器流。

**参考答案**：
1.  **写事件流**：`WriteEventStream: Stream<WriteOp>`。
2.  **计数触发器**：`CountTrigger = WriteEventStream.bufferWithCount(1000)`。这个流每收集 1000 个事件就会发出一个数组。
3.  **时间触发器**：`TimeTrigger = Stream.interval(30_000_ms)`。
4.  **合并触发器**：使用 `race` 或 `amb` 组合子是最佳选择：`SnapshotTrigger = Stream.race(CountTrigger, TimeTrigger)`。`race` 会订阅两个流，并只从第一个发出事件的流那里取值，然后取消另一个，并重新开始 `race`。
5.  **动作**：`SnapshotTrigger.subscribe(_ -> perform_snapshot_effect())`。每次 `SnapshotTrigger` 发出信号，就执行快照操作。

</details>

<details>
<summary>4. 心跳检测 (Heartbeat Detection)</summary>

**题目**：
系统需要监控一个外部设备是否存活。设备应该每 100ms 发送一个 `Ping`。如果超过 300ms 没有收到 `Ping`，则视为设备离线。
请用流变换实现 `IsAlive` (Boolean Signal)。

**Hint**：
`debounce`，`timeout`，或者 `switchMap` 到一个延迟错误流。

**参考答案**：
1.  **输入**：`PingStream: Stream<PingEvent>`。
2.  **超时逻辑**：
    *   `PingStream.map(_ -> true)` 将每个 ping 转换成 `true`。
    *   使用 `timeout(300ms, fallbackValue: false)` 算子。这个算子会透传上游事件，但如果在 300ms 内没有收到任何事件，它就会发出 `fallbackValue`。
3.  **状态流**：`StatusStream = PingStream.map(_ -> true).timeout(300ms, fallbackValue: false)`。
4.  **信号转换**：`IsAliveSignal = StatusStream.toSignal(initialValue: false)`。这个信号会反映设备的实时在线状态。

</details>

### 挑战题

<details>
<summary>5. 重放与副作用屏蔽 (Replay vs. Side Effects)</summary>

**题目**：
我们正在实现一个数据库的文件系统日志恢复功能。
日志流包含：`[Write(A, 10)], [NetworkSend(Ack)], [Write(B, 20)]`。
在**正常运行时**，处理 `NetworkSend` 会触发网卡发包。
在**崩溃恢复（重放）时**，我们需要恢复 A 和 B 的值，但**绝对不能**再次发送网络包（否则客户端会收到重复 Ack）。
请设计一种架构模式，使得同一套代码既能用于正常运行，又能用于重放，且自动处理上述差异。

**Hint**：
引入“执行上下文（Context）”信号，或者将副作用包装在 Monad/Effect 对象中，由 Runtime 解释执行。

**参考答案**：
1.  **Effect 即数据**：核心逻辑不直接调用 I/O 函数，而是生成描述副作用的**数据对象**。
    ```
    enum Effect {
      DiskWrite { path: Path, data: Bytes },
      NetworkSend { dest: IpAddr, payload: Bytes, is_idempotent: bool }
    }
    ```
    核心逻辑流的输出是 `Stream<Effect>`。
2.  **Effect Interpreter**：存在一个全局的 `EffectHandler` 模块，它订阅 `Stream<Effect>`。
3.  **上下文感知**：`EffectHandler` 同时 `combineLatest` 一个全局的 `SystemMode: Signal<Enum(Normal, Replay)>` 信号。
4.  **调度逻辑**：
    ```
    EffectHandler.subscribe(([effect, mode]) => {
      if (mode == Mode.Normal) {
        execute(effect); // 真实执行
      } else if (mode == Mode.Replay) {
        // 在重放模式下,只执行幂等或状态恢复相关的 Effect
        if (effect is DiskWrite) {
          execute(effect);
        }
        // NetworkSend 被标记为非幂等, 直接丢弃
      }
    })
    ```
    通这种方式，核心逻辑保持纯粹和可重放，而副作用的执行与否由外部的、上下文感知的解释器决定。
</details>

<details>
<summary>6. 滚动升级 (Rolling Upgrade)</summary>

**题目**：
假设内核中有一个 `SchedulingStrategy` 流，当前运行的是 V1 版本算法。
我们编译好了一个 V2 版本的算法模块（也是一个流变换函数）。
如何实现在不停止系统、不丢失当前任务队列的情况下，从 V1 平滑切换到 V2？
如果 V2 运行 5 秒后检测到性能指标（Signal）下降，如何自动回滚？

**Hint**：
状态迁移（State Transfer）、`switch` 算子、A/B 测试流。

**参考答案**：
1.  **接口标准化**：`SchedulingStrategy` 算子必须实现 `IStatefulOperator` 接口，包含 `exportState()` 和 `importState(state)` 方法。
2.  **控制流**：
    *   `VersionSignal: Signal<Version>`，初始值为 `V1`。
    *   `InputStream.pipe(switchMap(version => version == V1 ? V1_Operator : V2_Operator))`。
3.  **切换过程 (Controller Logic)**：
    a.  当收到升级指令时，控制器加载 V2 模块。
    b.  控制器暂停 `InputStream`。
    c.  `const state = V1_Operator.exportState()`。
    d.  `V2_Operator.importState(state)`。
    e.  控制器更新 `VersionSignal.set(V2)`。
    f.  控制器恢复 `InputStream`。
4.  **自动回滚**：
    a.  切换到 V2 后，启动一个 `RollbackTrigger` 流。
    b.  `BadPerformance = PerformanceSignal.filter(p -> p < THRESHOLD)`。
    c.  `Timeout = Stream.timer(5000)`。
    d.  `RollbackTrigger = Stream.race(BadPerformance, Timeout)`。
    e.  订阅 `RollbackTrigger`：
        *   如果事件来自 `BadPerformance`，则执行反向的切换流程（V2 -> V1）。
        *   如果事件来自 `Timeout`（意味着 5 秒内性能良好），则认为升级成功，可以安全卸载 V1 模块。
</details>

<details>
<summary>7. 拜占庭故障与多流表决 (Byzantine Faults)</summary>

**题目**：
在关键安全系统中，我们运行三个独立的传感器流（Source A, B, C）。其中一个可能损坏并输出随机数据。
请设计一个“表决算子”（Voting Operator），输出一个可信的聚合流。如果某一个流连续 3 次与其他两个流偏差超过 10%，则将其标记为“不可信”并在此后的计算中剔除，直到其手动复位。

**Hint**：
`zip` / `combineLatest`，滑动窗口统计，状态机维护信任列表。

**参考答案**：
1.  **同步输入**：使用 `Stream.zip(A, B, C)` 将三个流同步成一个元组流 `Stream<[ValA, ValB, ValC]>`。
2.  **状态化算子 (`scan`)**：创建一个 `scan` 算子来维护内部状态，包括：
    *   `trust_mask: [bool; 3]` (e.g., `[true, true, true]`)
    *   `strike_counts: [u8; 3]` (e.g., `[0, 0, 0]`)
3.  **核心逻辑**（`scan` 的累加函数）：
    a.  对于每个新的元组 `[vA, vB, vC]`：
    b.  仅考虑 `trust_mask` 为 `true` 的值，计算它们的中位数 `median`。
    c.  遍历所有值，果 `abs(v[i] - median) / median > 0.1`，则 `strike_counts[i]++`。否则 `strike_counts[i] = 0` (连续才算)。
    d.  如果 `strike_counts[i] >= 3`，则设置 `trust_mask[i] = false` 并发出一个警报事件。
    e.  输出 `median` 作为本次的可信值。
4.  **输出**：该 `scan` 算子的输出就是一个经过拜占庭容错处理的、更可靠的数据流。

</details>

<details>
<summary>8. 资源耗尽与背压死锁 (Resource Exhaustion)</summary>

**题目**：
当系统内存不足时（Memory Pressure Signal 高），我们触发垃圾回收（GC）。但在 FRP 系统中，GC 本身可能产生大量的对象释放事件，导致处理这些事件需要分配更多内存（用于创建 Event 对象），从而加剧内存压力。这被称为“正反馈死亡螺旋”。
如何设计流控制来打破这个循环？

**Hint**：
对象池（Object Pooling）、事件丢弃（Dropping）、优先级通道。

**参考答案**：
这是一个典型的系统反馈控制问题。解决方案是引入负反馈和优先级。
1.  **优先级事件通道**：系统不只有一个事件队列，而是有多个，例如 `HighPriority` 和 `LowPriority`。GC 相关的事件、内存管理事件必须走 `HighPriority` 通道。
2.  **预分配事件池**：为 `HighPriority` 通道预先分配一个事件对象池。在处理高内存压力时，事件对象从池中获取，而不是动态分配，从而避免了“为了释放内存而分配内存”的悖论。
3.  **动态背压策略**：
    *   订阅 `MemoryPressureSignal`。
    *   当压力低于 80% 时，所有事件通道正常处理。
    *   当压力超过 80% 时，`LowPriority` 通道开始采用**丢弃策略**（drop tail/head），只处理一小部分采样事件（如日志、追踪）。
    *   当压力超过 95% 时，完全暂停 `LowPriority` 通道的处理，所有计算资源集中于 `HighPriority` 通道，以确保核心的回收任务能够完成。
    这形成了一个**断路器（Circuit Breaker）** 模式，通过牺牲非关键任务来保证系统的核心稳定性。

</details>

---

## 19.8 常见陷阱与错误 (Gotchas)

1.  **无限重试风暴 (Retry Storms)**
    *   **现象**：一个底层服务（如 DNS 解析）永久性失败，上游所有依赖它的服务都进入了疯狂的重试循环，没有指数退避（Exponential Backoff）和抖动（Jitter），导致 CPU 满载，系统雪崩。
    *   **对策**：任何 `retry` 算子都必须内置**指数退避 + 随机抖动**策略。同时，应该有重试次数上限，达到上限后应将错误升级，而不是无限重试。

2.  **重放时的“僵尸”副作用 (Zombie Effects)**
    *   **现象**：系统崩溃重启，事件日志被重放。结果，用户的打印机开始重新打印昨天的文档，或者系统向外部 API 发送了重复的请求。
    *   **对策**：严格执行“副作用屏蔽”。每个 `Effect` 都应被标记其幂等性。在设计阶段就必须明确哪些操作在放时是安全的，哪些必须被跳过。

3.  **错误通道的内存泄漏 (Error Channel Leaks)**
    *   **现象**：系统长时间运行后内存占用不断增高。经排查发现，一个全局的错误日志流捕获了所有错误事件，但每个错误对象都附带了巨大的上下文（如完整的任务快照），且从未被释放。
    *   **对策**：流的生命周期管理至关重要。确保即使是错误处理流，当其订阅者消失时也能被正确地垃圾回收。错误对象本身应尽量轻量化，或者在持久化后立即丢弃其在内存中的重量级部分。

4.  **快照不一致 (Inconsistent Snapshots)**
    *   **现象**：从快照恢复后，系统状态是矛盾的。例如，进程表中记录了一个进程，但内存页表中却没有它的映射。这是因为快照是在系统仍在处理事件时“边动边拍”的。
    *   **对策**：实现真正的“一致性切面”。在触发快照时，必须有一个机制（如短暂暂事件源、使用版本向量或逻辑时钟）来确保捕获的是一个因果一致的系统状态。

5.  **监督树策略错误 (Flawed Supervision Strategy)**
    *   **现象**：一个非关键的UI组件（如时钟小部件）的驱动崩溃，但其 Supervisor 被错误地配置为 `One-for-All` 策略，导致整个桌面环境被重启，用户丢失了所有工作。
    *   **对策**：**Rule-of-Thumb**：根据**故障域（Fault Domain）**来设计监督策略。相互独立的功能应该使用 `One-for-One`。只有当组件之间存在不可分割的逻辑耦合时，才使用 `One-for-All`。Supervisor 的设计是架构的关键部分，需要仔细审查。
