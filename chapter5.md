# 第 5 章：时间模型：把“时间”做成一等公民 (chapter5.md)

## 1. 开篇：从“心跳”到“反射”

在传统的操作系统设计教科书中，**时钟中断（Tick Interrupt）** 被比喻为操作系统的心跳。每隔固定的时间（例如 1ms 或 10ms），硬件强制 CPU 暂停当前工作，进入内核的中断处理程序。内核检查时间片是否用完、是否有定时器到期。这种设计虽然简单，但在现代计算环境中面临三大危机：

1.  **能效危机**：即使系统空闲，CPU 也不得不每毫秒醒来一次，破坏了处理器的深度睡眠状态（C-States）。
2.  **精度危机**：定时器的精度受限于 Tick 频。如果你需要 500us 的延迟，在 1ms 的 Tick 系统中几乎无法精准实现。
3.  **测试危机**：时间是隐式的、不可控的外部变量。导致并发 Bug 难以复现（Flaky Tests）。

在 **Functional Reactive Programming (FRP)** 重构的操作系统中，我们将彻底抛弃“周期性心跳”模型，转而采用 **“反射”模型（Reactive Model）**。

**核心理念**：
> **时间不是一个不断敲打 CPU 的节拍器，而是一条永单调递增的信号流（Signal）。内核仅在“必须要发生变化”的时间点（Event）才会被唤醒。**

本章将带你实现一个 **Tickless（无周期中断）** 的时间子系统，构建高效的**分层时间轮**，并解锁**虚拟时间调试**这一杀手级特性。

---

## 2. 核心论述

### 2.1 硬件源与流抽象 (Hardware Sources as Streams)

在底层硬件和 FRP 逻辑之间，我们需要一层适配层。硬件提供了原始的计数器（Counter）和比较器（Comparator）。

#### 2.1.1 硬件现状
*   **TSC (Time Stamp Counter)**: CPU 内部的高频计数器，精度极高（纳秒级），但在多核间可能不同步，且受变频影响（除非是 Invariant TSC）。
*   **Local APIC Timer**: 每个 CPU 核私有的定时器，用于产生中断。
*   **RTC / HPET**: 平台级时钟，精度较低但稳定，用于校准。

#### 2.1.2 FRP 抽象：单调时间流
我们定义一个核心数据结构 `TimeSource`，它将不完美的硬件封装为纯净的 FRP 语义。

```rust
// 概念伪代码
type Timestamp = u64; // 纳秒

interface Clock {
    // 获取当前时间（Signal 语义：随观察时刻变化）
    fn now() -> Timestamp;
    
    // 设置下一次唤醒中断（Effect 语义）
    fn set_hardware_timer(deadline: Timestamp);
}
```

在 FRP 图中，时间被建模为两类对象：
1.  **`Signal<MonotonicTime>`**：单调递增的时间值，用于计算差值（Duration）。
2.  **`Signal<WallClockTime>`**：墙上时间（人类时间），随 NTP 同步可能会跳变（Step change）或改变速率（Slew）。

> **Rule of Thumb**: 内核内部逻辑（调度、超时、驱动）**永远**只依赖 `MonotonicTime`。只有在文件系统打时间戳或输出日志给用户看时，才采样 `WallClockTime`。

### 2.2 Tickless 架构：事件驱动的睡眠

传统 OS 的 `while(true)` 循环通常包含一个 `wait_for_interrupt()`。在 Tickless 架构中，关键在于如何计算 `next_wake_up_time`。

在 FRP 中，所有的延时任务（Sleep、TCP Retransmit、IO Timeout）都是时间流上的节点。整个系统的“下一次唤醒时间”是所有活跃定时器截止时间的**最小指（Minimum）**。

```text
Stream A (TCP):      -------E1---------E2------>
Stream B (Process):  --E3-------E4------------->
Stream C (Driver):   ---------------------E5--->

Merged Stream:       --E3---E1--E4-----E2-E5--->
                       ^    ^
                       |    |
        CPU Sleep Interval  Next Interval
```

**实现逻辑**
1.  FRP 运行时维护一个全局（或 Per-CPU）的 `PendingTimers` 集合。
2.  应用 `Min` 算子：`next_event = PendingTimers.min()`。
3.  如果 `next_event` 存在，调用硬件 `set_hardware_timer(next_event)`。
4.  CPU 执行 `HALT` 或 `MWAIT` 指令进入深睡眠。
5.  硬件计数器到达 `next_event` -> 触发中断 -> 唤醒 CPU -> 发射 FRP 事件 -> 驱动后续逻辑。

### 2.3 数据结构：分层时间轮 (Hierarchical Timer Wheel)

当系统中有成千上万个定时器时，简单的“最小堆（Min-Heap）”或“红黑树”在频繁的插入/删除操作下性能会下降（O(log N)）。对于 OS 内核，特别是中断上下文，我们需要 O(1) 的确定性。

**分层时间轮**是处理流式时间事件的标准答案。它类似于机械水表的齿轮组。

#### 2.3.1 结构设计
假设我们定义 4 个层级，每级覆盖不同的时间粒度：
1.  **Level 1 (TV1)**: 256 个槽位，每槽代表 1ms。覆盖范围：0-255ms。
2.  **Level 2 (TV2)**: 64 个槽位，每槽代表 256ms。覆盖范围：256ms - 16s。
3.  **Level 3 (TV3)**: 64 个槽位，每槽代表 16s。
4.  **Level 4 (TV4)**: ...

#### 2.3.2 运作流 (The Flow)
当一个 `Timer.timeout(500ms)` 事件被注册时：
1.  计算绝对截止时间：`deadline = now + 500ms`。
2.  计算差值 `delta = deadline - now`。
3.  根据 `delta` 的大小，将事件放入 TV2 的某个槽位中（因为 500ms 超过了 TV1 的范围）。

**级联（Cascading）机制**：
每当时间流逝，TV1 的指针转动一圈（256ms 过去了），TV2 的当前槽位中的事件并不会立即触发，而是被**降级（Migrate）** 到 TV1 中。
这就像倒计时：还剩 10 分钟时，任务在“分钟轮”；还剩 10 秒时，任务被移动到“秒轮”。

```text
   [ Level 3: Minutes ] -> Points to slot 5 (Wait 5 mins)
           |
           v (Cascades when Level 2 completes a cycle)
   [ Level 2: Seconds ] -> Points to slot 30 (Wait 30 secs)
           |
           v (Cascades when Level 1 completes a cycle)
   [ Level 1: Millis  ] -> Processing current slot!
           |
           +--> [Task List: TCP_Retransmit, Thread_Wakeup]
```

### 2.4 虚拟时间 (Virtual Time)：上帝模式

FRP 架构将“获取时间”和“处理时间”解耦，使得我们可以轻易替换时间源。这对于操作系统开发是革命性的。

#### 2.4.1 确定性测试 (Deterministic Testing)
在传统 OS 中，测试 "TCP 超时重传" 需要真的等待 1 秒钟。如果机器负载高，可能会变成 1.1 秒，导致断言失败。

在 FRP Kernel 中，我们注入一个 `MockClock`：
```rust
// 测试代码
let mut clock = VirtualClock::new(start_time=0);
let os = Kernel::new(clock);

// 注册一个 10秒后的定时器
os.scheduler.schedule_task(10_000, task_callback);

// 瞬间快进时间！
clock.advance(10_000); 

// 断言：任务立即被执行了，物理时间只过了 1微秒。
assert!(task_callback.is_executed());
```

#### 2.4.2 调试与回放 (Time Travel Debugging)
如果我们将线上系统所有外部输入（网络包、键盘）连同**发生时的逻辑时间戳**记录下来。我们就可以在离线环境中，通过 `VirtualClock` 按相同的时间间隔重放这些事件。无论我们在什么性能的机器上重放，内核的内部状态变化顺序将是**完全一致**的。

### 2.5 功耗优化：松弛与合并 (Slack & Coalescing)

极致的省电不是“快速处理”，而是“尽量不醒”。
如果此时有三个定时器：
1.  App A: 20ms 后刷新 UI
2.  App B: 21ms 后检查邮件
3.  Kernel: 19ms 后回收内存

如果精确触发，CPU 将在 19ms, 20ms, 21ms 醒来三次。

FRP 引入 **带松弛度的订阅 (Sub with Slack)**：
`Stream.timeout(deadline: 20ms, slack: 5ms)`
意味着：在 `[20ms, 25ms]` 区间内任何时刻触发都可以。

**算法：范围求交 (Range Intersection)**
内核调度器在计算 `next_wake_up_time` 时，会遍历最近的一组定时器，计算它们的 **重叠区间 (Overlap Window)**。
*   Timer A: [20, 25]
*   Timer B: [21, 26]
*   Timer C: [19, 29]

**交集**：`[21, 25]`。
**决策**：将硬件唤醒时间设为 **21ms**。
**结果**：CPU 睡 21ms，醒来一次性处理 A, B, C 三个任务。

---

## 3. 本章小结

1.  **抽象**：物理硬件是易变的源（Source），FRP 将其规范化为 `Signal<Monotonic>` 和 `Signal<WallClock>`。
2.  **Tickless**：系统默认处于休眠状态。下一次唤醒时刻由所有活跃流的 `Deadline` 的最小值决定。
3.  **时间轮**：使用分层时间轮（Hierarchical Timer Wheel）实现 O(1) 的定时器插入和触发，解决海量并发流的性能问题。
4.  **虚拟化**：通过抽象时钟接口，实现“虚拟时间”，从而达成操作系统级别的确定性测试和秒级模拟 24 小时运行。
5.  **合并**：利用 FRP 的 `Slack` 属性，计算时间窗口的交集，合并唤醒事件，最大化 CPU 的深睡眠时间。

---

## 4. 练习题

### 基础题

**Q1. 周期性流的构建**
在内核中，我们通常只有 `set_oneshot_timer`（单次触发）的底层能力。请描述如何利用 `map` 或 `flatMap` 等算子，将单次定时器转换为一个无限的周期性节拍流 `Stream<Tick>`？
<details>
<summary>点击查看参考思路</summary>

**提示**：这类似于递归调用。
**思路**：
1.  定义一个函数 `make_periodic(interval)`。
2.  该函数创建一个 `Timer.wait(interval)` 的流。
3.  当该流触发事件时（emit），在回调中再次调用 `make_periodic(interval)` 并将其输出流与当前流合并（或连接）。
4.  **注意**：为了防止递归爆栈，在实现上通常是“尾递归”优化，或者简单地在处理完当前事件后，向时间轮重新注册一个新的 Deadline = Previous_Deadline + Interval 的事件。
</details>

**Q2. 漂移计算**
假设硬件时钟频率并不完美。我们通过 NTP 获取了准确的外部时间。请设计一个 FRP 算子，输入是 `Stream<NtpPacket>` 和 `Signal<LocalTime>`输出是 `Signal<DriftRate>`（漂移率）。
<details>
<summary>点击查看参考思路</summary>

**提示**：观察者模式与 PID 控制。
**思路**：
1.  每当 `NtpPacket` 到达，采样当前的 `LocalTime`。
2.  计算误差 `Offset = NtpTime - LocalTime`。
3.  将一系列 `(LocalTime, Offset)` 点对存入滑动窗口。
4.  通过线性回归或简单的差分计算斜率变化，得出 `DriftRate`。
5.  这个 `Signal<DriftRate>` 可以被反馈到时钟源中，用于动态修正 `LocalTime` 的逻辑读数（频率补偿）。
</details>

**Q3. 时间轮层级选择**
设计一个支持最大 24 小时延迟、精度为 1ms 的时间轮。如果每级时间轮使用 6 位的位图（64 个槽），你需要多少层级？
<details>
<summary>点击查看参考思路</summary>

**提示**：$64^n$。
**思路**：
*   1 层：64ms
*   2 层：$64 \times 64 = 4,096ms \approx 4s$
*   3 层：$4,096 \times 64 = 262,144ms \approx 262s \approx 4.3 mins$
*   4 层：$262,144 \times 64 \approx 16,777s \approx 4.6 hours$
*   5 层：$16,777 \times 64 \approx 298 hours > 24 hours$
*   **答案**：需要 5 层级。或者调整每层的槽位数量（比如第一层用 8bit 256槽）。
</details>

### 挑战题

**Q4. 设计“防饿死”的时间合并算法**
为了省电，我们使用 Slack 合并了很多定时器。但如果有一个低优先级的定时器 A (Slack=100ms) 一直试图“搭便车”，但总是没有合适的其他事件发生，导致它一直被推迟。
请修改 2.5 节的算法，保证每个定时器最晚在 `Deadline + Slack` 时刻**必须**被触发。
<details>
<summary>点击查看参考思路</summary>

**提示**：硬截止时间（Hard Deadline）。
**思路**：
1.  每个定时器维护两个时间：`Earliest_Wakeup` (T) 和 `Latest_Wakeup` (T + Slack)。
2.  调度器不仅仅寻找交集，还要维护全局的 `Absolute_Deadline` = `Min(All Timers' Latest_Wakeup)`。
3.  如果通过交集计算出的合并时间点 $T_{merge} > Absolute\_Deadline$，则必须强制在 `Absolute_Deadline` 唤醒。
4.  这样保证了没有任何任务会因为过度优化的合并而违背其最大延迟承诺。
</details>

**Q5. 虚拟时间与多核并发**
在单核模拟中，虚拟时间是完美的。但在模拟多核系统时（例如模拟 4 个 CPU），每个 CPU 都有自己的事件循环。如果 CPU 0 推进了虚拟时间到 T=100，而 CPU 1 还在处理 T=90 的事件，会发生因果违背（Causality Violation）。
请提出一种协调机制，使得多核模拟依然是确定性的。
<details>
<summary>点击查看参考思路</summary>

**提示**：全局屏障（Global Barrier）或保守推进。
**思路**：
*   **量子同步（Quantum Synchronization）**：将虚拟时间切分为极小的片（例如 1000 个指令周期）。
*   所有核心必须同步执行完当前的量子，到达屏障（Barrier），然后全局协调器决定下一个量子允许推进的时间步长。
*   或者采用 **离散事件模拟（DES）** 的思路：所有核共享一个全局事件优先队列。只有拿到队列头部的核才能推进时间，执行完后释放锁。这会将并行执行串行化，但保证了绝对的确定性。
</details>

**Q6. 实时性监控流 (Real-time Monitor)**
在 RTOS 中，我们要检测 "Deadline Miss"。请构思一个 FRP 结构，它包裹一个定时任务流，能够自动检测该任务是否在规定时间内完成，如果没有，自动发射一个 `ErrorEvent` 到监控流，而不影响主逻辑。
<details>
<summary>点击查看参考思路</summary>

**提示**：`race` 或 `takeUntil` 算子。
**思路**：
1.  输入流：`TaskStream` (任务开始信号)。
2.  对于每个任务事件 $E$，派生两个流：
    *   流 A：执行任务本身，完成后发射 `Success`。
    *   流 B：`Timer.wait(Deadline)`，触发后发射 `Timeout`。
3.  使用 `Stream.race(A, B)`（竞争算子）。
4.  如果 B 赢了（先发生），说明 A 超时，发射报警。
5.  在内核态，可以由一个高优先级的 Watchdog 线程订阅所有关键任务的 Deadline 流来实现。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 混淆 `Duration` 和 `Instant`
*   **错误**：`next_time = now + 100` (假设单位是 ticks)。
*   **FRP 语义**：`Instant` 是绝对时间点，`Duration` 是时间段。混用会导致不可移植代码。
*   **修正**：在强类型语言（如 Rust）中，使用 `Instant + Duration -> Instant`。严禁 `u64 + u64`。

### 5.2 回调地狱与阻塞 (The Blocking Callback)
*   **场景**：你在一个 `Timer.interval(10ms).subscribe(callback)` 的回调中，写了 `File.read_sync()`。
*   **后果**：回调是在中断处理流程或调度器的关键路径中执行的。你的 10ms 定时器不仅卡住了自己，还卡住了整个时间轮的转动，导致系统时间“冻结”。
*   **Rule of Thumb**：时间流的回调必须是 **Non-blocking** 的。如果需要做耗时操作，请在回调中仅仅 `emit` 一个事到 `WorkQueue`，让工作线程去处理。

### 5.3 32位溢出 (The Y2038 Problem applied to Uptime)
*   **错误**：使用 `u32` 存储毫秒级系统启动时间。
*   **后果**：$2^{32}$ 毫秒 $\approx 49.7$ 天。系统运行 50 天后，时间回绕归零。依赖 `now > deadline` 的逻辑会瞬间失效，导致所有定时器立即触发或永远不触发。
*   **建议**：内核内部始终使用 **u64** 存储纳秒。哪怕机器能运行 500 年也够用。

### 5.4 惊群效应 (Thundering Herd)
*   **场景**：设置了 1000 个定时器，都是 "1秒后超时"。
*   **现象**：1秒钟后，时间轮的同一个槽位倾泻出 1000 个任务。CPU 瞬间利用率飙升至 100%，引发调度延迟抖动。
*   **FRP 解法**：在注册定时器时，引入 **Jitter（抖动）** 算子。
    *   `Timer.wait(1000ms)` -> `Timer.wait(1000ms + random(-50, 50)ms)`。
    *   将负载在时间轴上平摊。

### 5.5 错误的时间源
*   **错误**：在 TCP 超时计算中使了 `WallClock`。
*   **场景**：用户觉得时间不对，把系统时间往回拨了 1 小时。
*   **后果**：`deadline = now + 1min`。现在 `now` 变小了，`deadline` 变成了未来 1 小时 1 分钟。TCP 连接看似“死锁”了，迟迟不重传。
*   **铭记**：内部逻辑永远只用 `Monotonic Clock`。
