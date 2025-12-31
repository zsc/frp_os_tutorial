# 第 7 章：调度器：Reactive Scheduler

## 1. 开篇段落

在现代操作系统中，**调度器 (Scheduler)** 往往被视为内核的“心脏”。它的职责极其繁重：在纳秒级的时间尺度上，决定成百上千个线程谁获得 CPU 使用权，同时还要兼顾吞吐量、响应延迟、公平性、能耗以及多核负载均衡。

传统的调度器实现（如 Linux 的 CFS 或 O(1) 调度器）通常由一系列复杂的红黑树操作、自旋锁、启发式算法和分散在代码各处的“魔法常数”组成。这种命令式的设计导致了两个主要痛点：
1.  **难以推理（Reasoning）**：当系统出现几毫秒的卡顿时，很难通过静态代码分析找出是因为哪个变量的状态不对，还是因为锁竞争。
2.  **难以测试（Testing）**：并发的竞态条件让调度充满了难以复现的 Heisenbug。

在 **Reactive Kernel** 中，我们彻底颠覆这一模型。我们不再编写一个“在特定时刻被调用以决定下一个任务”的函数，而是构建一个**持续运行的流处理网络**。任务不是静态的数据结构，而是发射“需求信号”的流；CPU 不是被动的执行者，而是消耗这些需求的“接收端（Sink）”。调度算法变成了对信号的**变换（Transform）**与**合并（Merge）**。

**本章学习目标**：
1.  将**就绪队列（Runqueue）**重构为动态的**任务流集合（Collection of Streams）**。
2.  理解如何用 `scan`、`combineLatest` 和 `switch` 等算子实现**动态优先级**和**时间片抢占**。
3.  学习**多核负载均衡**的反应式解法：基于“背压（Backpressure）”和“压力差”的任务流体模型。
4.  掌握如何通过**确定性回放**来调试调度决策。

---

## 2. 核心概念论述

### 2.1 调度即函数：输入与输出的射

在 FRP 视角下，调度器是一个纯函数式的“仲裁器”。

$$ \text{SwitchEvent} = f(\text{TaskStreams}, \text{SystemState}, \text{Time}) $$

它接收三个维度的输入，输出一个“切换决策流”。

1.  **输入 I：任务流 (The Task Streams)**
    每个线程被建模为一个 `Stream<TaskState>`。
    -   `Running`：正在消耗 CPU。
    -   `Runnable`：渴望消耗 CPU。
    -   `Blocked(Reason)`：等待 I/O 或锁。
    -   `Dead`：任务结束。

2.  **输入 II：策略信号 (The Policy Signals)**
    这不仅仅是静态的 nice value。这是一个连续变化的信号 `Signal<Score>`。
    -   **交互性加分**：鼠标键盘事件流会瞬间提升相关进程的 Score。
    -   **饥饿补偿**：随着等待时间 $t$ 增加，Score 呈线性或指数增长。

3.  **输入 III：时间与硬件 (Time & Hardware)**
    -   `TickStream`：周期性的时钟中断，作为采样的触发器（Sampler）。
    -   `EnergyLevel`：电量信号，影响调度策略的激进程度。

#### ASCII 图解：调度管线 (The Scheduling Pipeline)

```text
[ Thread A Stream ] ---(map: calc_score)---> [ Score Signal A ] --\
                                                                  |
[ Thread B Stream ] ---(map: calc_score)---> [ Score Signal B ] --+--> [ CombineLatest ]
                                                                  |          |
[ Thread C Stream ] ---(map: calc_score)---> [ Score Signal C ] --/          v
                                                                    [ List<TaskScore> ]
                                                                             |
      [ Timer Stream ] --------------------------------------------> [ Sample / Gate ]
         (Ticks)                                                             |
                                                                             v
                                                                      [ Select Best ]
                                                                      (Max, Weighted)
                                                                             |
                                                                             v
           CPU Context Switch  <------------------------------------ [ DistinctUntilChanged ]
                                      (Emit only if winner changes)
```

### 2.2 优先级的流化：CFS 的 FRP 表达

Linux 的 CFS（完全公平调度器）使用 `vruntime`（虚拟运行时间）来衡量任务的“饥饿度”。在 FRP 中，我们可以用积分器来优雅地表达这一概念。

假设我们有一个算子 `Integrate(Signal<Bool> isRunning, float weight)`：
*   当 `isRunning` 为 True 时，累加器以 `1/weight` 的速率增加（惩罚运行时间）。
*   当 `isRunning` 为 False 时，累加器保持不变（或者在某些策略下缓慢衰减）。

**调度逻辑**：
$$ \text{Priority}(t) = \text{BaseWait} - \int_0^t \frac{\mathbb{I}(\text{Running})}{\text{Weight}} dt + \text{Bonus}(\text{IO\_Events}) $$

在 FRP 代码骨架中，这不需要复杂的树操作，而是每个任务流内部维护的一个 `scan`（扫描/累积）状态。调度器只需订阅所有 `Runnable` 任务的 `Priority` 信号，并在每次 Tick 时取 `Min` 或 `Max`。

### 2.3 抢占（Preemption）：离散与连续的博弈

抢占是操作系统的核心特征，在 FRP 中，它体现为流的**切换（Switching）**。

1.  **Tick 驱动的抢占（软实时）**：
    这是最传统的模式。`Timer` 流每 1ms 发出一个脉冲。
    `TickStream.withLatestFrom(AllTaskScores).map(findWinner)`。
    这本质上是对连续的时间信号进行**离散采样**。

2.  **事件驱动的抢占（硬实时/低延迟）**：
    当一个高优先级的任务（如音频处理）从 `Blocked` 变为 `Ready` 时，它不仅修改自己的状态，还会发出一个**瞬时高优脉冲**。
    调度器使用 `merge(TickStream, HighPriorityWakeupStream)` 作为触发源。这意着一旦有高优任务醒来，不需要等待下一个 Tick，调度逻辑会被立即触发（Immediate Evaluation）。

### 2.4 多核负载均衡：流体压力模型

在多核系统中，传统的“每个 CPU 一个运行队列 + 定期加锁偷任务（Work Stealing）”非常复杂且容易死锁。

FRP 将其建模为**连通器系统**。

*   **定义压力（Pressure）**：每个 Core 输出一个 `Signal<float>`，代表当前的负载压力（例如：排队任务数 / CPU 利用率）。
*   **拓扑感知**：Core 0 订阅 Core 1 的压力信号（反之亦然）。
*   **扩散算子（Diffusion Operator）**：
    当 `(Pressure_Local - Pressure_Neighbor) > Threshold` 时，流体（任务）自然流动。
    这不是通过“偷（Stealing）”动作完成的，而是通过**重定向流（Redirecting Stream）**。Core 0 将某个 Task Stream 的输出“断开”，并将其“管道”接到 Core 1 的输入 Merge 节点上。

```text
   [ Core 0 ]                  [ Core 1 ]
   Priority: 80                Priority: 20
      |                            ^
      | (Backpressure / Overflow)  |
      +----------------------------+
            Task Migration
```

### 2.5 实时性与准入控制 (Admission Control)

对于实时任务，我们引入 `Deadline` 流。
如果 `CurrentTime + EstimatedExecutionTime > Deadline`，则不仅是调度失败，更是**系统故障**。

FRP 的优势在于**预测性**。我们可以创建一个**预测算子**，它不仅看“现在谁优先级高”，还看“未来的时间线”。如果检测到未来的 Deadline 无法满足，该算子会发出 `OverloadWarning` 事件。
系统可以订阅此事件并执行**降级（Degradation）**：例如，降低视频解码质量，或者丢弃非关键的日志任务，从而腾出 CPU 时间。这比传统的“超时后报错”要健壮得多。

---

## 3. 本章小结

*   **去中心化状态**：调度器不再维护一个巨大的全局 `runqueue` 数据结构。相反，每个任务是一个维护自身状态（vruntime, state）的独立主体（流），调度器只是聚合这些状态并做出选择的算子。
*   **动态评分**：优先级是时间的函数。通过 `scan` 和 `map` 算子，我们可以轻松实现复杂的衰减、提升和积分逻辑。
*   **反应式抢占**：抢占不仅仅由时钟中断触发，任何能够显著改变优先级的事件（I/O 完成、互斥锁释放）都可以立即触发调度重算。
*   **可解释性**：因为调度决策是纯函数输出，我们可以通过记录输入流（任务到达时间、锁持有时间）来 100% 复现任何一次奇怪的调度行为。

---

## 4. 练习题

### 基础题

<details>
<summary><strong>习题 7.1：实现简单的 FIFO 调度器</strong></summary>

**题目**：
假设系统只有一个 CPU。输入是一个 `TaskArrival` 流（包含任务 ID 和预估时长），以及一个 `TaskCompletion` 流。请用文字描述如何构建一个 FRP 管道，实现先来先服务（FIFO）调度，并输出 `ContextSwitch(TaskID)` 事件流。

**提示**：
1. 使用一个 `List` 作为状态，通过 `scan` 算子维护“等待队列”。
2. `TaskArrival` 事件会将任务 append 到队列尾部。
3. `TaskCompletion` 事件会将队列头部的任务移除，并触发“取下一个”逻辑。
4. 输出流只在队列头部发生变化（且队列非空）时发射事件。
</details>

<details>
<summary><strong>习题 7.2：基于优先级的采样</strong></summary>

**题目**：
你有三个输入信号 `Signal<Int>`：`PriorityA`, `PriorityB`, `PriorityC`。还有一个 `Tick` 流（每 10ms 一次）。
请设计一个算子组合，使得每当 `Tick` 发生时，输出当前优先级最高的任务 ID。如果最高优先级没有变化（例如连续两次都是 A），则**不**输出任何事件（以减少上下文切换开销）。

**提示**：
1. 使用 `combineLatest` 将 A, B, C 的信号组合成一个 `Vector<Int>`。
2. 使用 `sample(Tick)` 对该向量进行采样。
3. 使用 `map` 找出向量中的最大值索引。
4. 关键步骤：在最后链式调用 `distinctUntilChanged()`。
</details>

<details>
<summary><strong>习题 7.3：时间片配额 (Quota)</strong></summary>

**题目**：
设计一个机制，限制某个任务组（Task Group）每秒钟最多只能运行 200ms。如果超过配额，强制将其优先级降为 0。

**提示**：
1. 需要一个复位信号 `ResetTimer`（每秒触发）。
2. 使用 `scan` 累加该组任务在当前周期内的运行时间：`AccumulatedTime`。
3. 创建一个派生信号 `QuotaExceeded = AccumulatedTime > 200ms`。
4. 最终优先级信号 = `OriginalPriority * (QuotaExceeded ? 0 : 1)`。
</details>

### 挑战题

<details>
<summary><strong>习题 7.4：解决优先级反转 (Priority Inversion)</strong></summary>

**题目**：
在传统 OS 中，优先级继承协议（PIP）极其复杂。在 FRP 图中，任务之间的依赖关系（A 等待 B 持有的锁）可以建模为图的边。
请设一个“依赖传播”系统：如果高优先级的 A 正在等待 B，那么 A 的优先级分数应该自动“流”向 B。

**提示**：
1. 锁（Mutex）也是一个对象，拥有 `Holder` 信号和 `Waiters` 列表流。
2. 任务 B 的有效优先级定义为：`SelfPriority` max `Max(Waiters.map(t => t.EffectivePriority))`。
3. 这是一个递归定义。在 FRP 中，需要利用 `Signal` 的**前向引用**或**延迟绑定**能力。
4. 当 A 加入锁的 `Waiters` 列表时，FRP 框架会自动传播 A 的高优先级给 B，导致 B 的优先级信号瞬间跳变，从而触发抢占。
</details>

<details>
<summary><strong>习题 7.5：实现“彩票调度” (Lottery Scheduling) 的 FRP 版本</strong></summary>

**题目**：
彩票调度是一种概率性调度算法：任务持有的彩票越多，被选中的概率越大。请设计一个基于随机流的调度器。
要求：必须是确定性的（Deterministic），即给定相同的随机数种子流，调度结果必须致。

**提示**：
1. 引入一个 `RandomNumberGenerator` 流作为系统的输入之一。
2. 每次 `Tick` 时，从 RNG 流中取出一个值 `R`。
3. 状态维护：计算所有 Ready 任务的彩票总数 `TotalTickets`。
4. 映射逻辑：`Winner = FindTask(AccumulatedTickets > R % TotalTickets)`。
5. 思考：如何处理动态加入/退出的任务对彩票总数的影响？（使用 `scan` 维护总数）。
</details>

<details>
<summary><strong>习题 7.6：可回放的死锁检测 (Open-ended)</strong></summary>

**题目**：
设计一个观测算子，它不参与调度，但实时监控所有任务流的状态。如果检测到“循环等待”（Cycle in Wait Graph），它应发出一个 `DeadlockDetected` 事件，并包含导致死锁的精确事件序列快照。

**提示**：
1. 聚合所有任务的 `State` 信号（Running, WaitingFor(LockID)）。
2. 构建一个动态的有向图信号 `GraphSignal`。
3. 每次图结构变化时，运行拓扑排序或 DFS 探环算法
4. 难点：如何在 $O(1)$ 或极低开销下完成？（提示：增量图算法）。
5. 产出：当环被检测到时，dump 出过去 N 毫秒的 `LockAcquire` 事件流作为证据。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 芝诺悖论与抖动 (Zeno's Paradox & Thrashing)
*   **现象**：如果两个任务的优先级非常接近，且都在动态变化（例如 A 运行 1us 后优先级略降，B 略升，反之亦然），调度器可能会在 A 和 B 之间疯狂切换，导致每秒发生成千上万次上下文切换，系统吞吐量归零。
*   **原因**：FRP 的响应性太好了，对微小的信号变化做出了过度反应。
*   **解决方案**：**滞后算子 (Hysteresis Operator)**。
    定义切换规则为：`if (NewTask.Priority > CurrentTask.Priority + Delta)`。必须引入一个阈值 $\Delta$，或者规定最小运行时间片（Minimum Granularity）。

### 5.2 信号图的“无意递归”
*   **现象**：调度器决定谁运行 -> 谁运行决定了系统负载 -> 系统负载决定了调度策略 -> 调度策略决定谁运行。
*   **问题**：如果在同一时间步（Time Step）内形成闭环依赖，FRP 引擎会陷入死循环或堆栈溢出。
*   **解决方案**：明确**因果边界**。通常使用 `delay(1)` 或 `nextTick` 算子来打破循环。即：当前的调度决策，基于*上一刻*的负载信号，而不是*当前*这一瞬间算出来的负载。

### 5.3 内存分配的禁忌
*   **现象**：在 FRP 中，创建新的流、闭包或事件对象往往涉及堆内存分配（Heap Allocation）。但在 OS 调度器的核心路径（Hot Path）中，`malloc` 是绝对禁止的（可能导致递归锁或不确定延迟）。
*   **解决方案**：
    1. **静态拓扑**：尽可能在系统启动时构建好信号图，运行时只传递值（标量或预分配的结构体引用），不改变图结构。
    2. **对象池**：事件对象从预分配的 RingBuffer 中获取。
    3. **Zero-GC FRP**：用专为嵌入式设计的、无 GC 的 FRP 运行时（如 Rust 中基于栈或静态内存的 FRP 库）。

### 5.4 幽灵唤醒 (Thundering Herd)
*   **现象**：一个公共资源（如条件变量）变为可用，发出了一个广播事件。100 个等待该资源的流同时变为 `Ready`，调度器瞬间收到 100 个输入更新，导致巨大的计算尖峰。
*   **解决方案**：**Select/Switch 算子优化**。如果资源一次只能被一个任务获取，应该使用 `switch` 逻辑只唤醒队列头部的那个流，而不是 `merge` 所有的流让它们去竞争。
