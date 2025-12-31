# 第 16 章：资源治理——控制回路、QoS 与能耗管理

## 16.1 开篇：从“管理员”到“控制论”

在传统的操作系统设计中，资源治理（Resource Governance）往往是碎片化的。内存回收（Reclaim）有一套逻辑，CPU 调度有一套逻辑，I/O 限流又有另一套。这些子系统充满了“魔术数字”（Magic Numbers）和硬编码的启发式规则（Heuristics），例如“当内存低于 10% 时触发扫描”。这种设计在面对复杂、动态的现代负载时，往往表现出滞后、震荡或资源利用率低下的问题。

在 FRP 重构的操作系统中，我们将资源治理视为一个**控制论（Cybernetics）**问题。整个系统被建模为一个巨大的**反馈控制系统（Feedback Control System）**。
- 作系统不再是一个静态的“管理员”，而是一组互相纠缠的**PID 控制器**。
- 每一个进程、每一个容器、每一个硬件设备，都是不断发出**需求信号（Demand Signal）**和**压力信号（Pressure Signal）**的节点。
- 治理策略不再是静态代码，而是作用于这些信号流上的**变换算子**。

本章的学习目标：
1.  建立统一的资源信号模型（CPU、内存、I/O、能耗的统一表达）。
2.  掌握如何用 FRP 实现层次化资源分配（类似 cgroups，但具有实时流特征）。
3.  学习使用 PID 等控制理论原语来替代硬编码阈值。
4.  理解并实现全链路的背压（Backpressure）保护机制。

---

## 16.2 统一资源模型：信号三元组

要对不同性质的资源（可压缩的 CPU、不可压缩的内存、有副作用的 I/O）进行统一治理，我们需要高层抽象。在 FRP 内核中，任何资源 $R$ 在任意时刻 $t$ 都由一组信号定义。

### 16.2.1 核心信定义

对任意资源实体（物理核、网络接口、甚至是一个租户配额），我们维护以下信号三元组：

1.  **Capacity Signal, $C(t)$（容量）**
    *   定义：系统在当前时刻能提供的最大资源量。
    *   特性：**它是时变的**。例如，由于热节流（Thermal Throttling），CPU 的 $C(t)$ 会下降；由于无线信道干扰，Wi-Fi 的 $C(t)$ 会波动。
    *   *Rule of Thumb*：永远不要假设硬件容量是常数，始终将其建模为 Signal。

2.  **Usage Signal, $U(t)$（用量）**
    *   定义：当前实际消耗的资源量。
    *   来源：硬件计数器的采样流（Sampling Stream）或事件聚合流（Event Aggregation）。
    *   平滑：原始 $U(t)$ 通常包含高频噪声，需经过低通滤波算子（Low-pass Filter）处理。

3.  **Demand Signal, $D(t)$（需求）**
    *   定义：负载**想要**消耗的资源量。
    *   重要性：$U(t)$ 受限于 $C(t)$，但 $D(t)$ 可以无限大。$D(t) - U(t)$ 揭示了系统的“饥饿程度”或队列积压。
    *   测量：通常通过测量“队列长度”或“被拒绝的请求数”来推导。

### 16.2.2 压力与饱和度

基于上述三元组，我们可以派生出关键的决策信号：

*   **Saturation (饱和度)**: $S(t) = U(t) / C(t)$
*   **Pressure (压力/拥塞指数)**: $P(t) = f(\text{QueueLen}, \text{Latency})$

```ascii
[硬件/物理层]                         [控制层]
      |                                  |
      +---(Telemetry Stream)---> [滤波器/聚合] --> Signal<Usage>
      |                                  |
      +---(Capacity Event)-----> [状态机] -------> Signal<Capacity>
                                         |
[应用/负载层]                            v
      |                          [派生算子 (Div/Sub)]
      +---(Request Stream)-----> Signal<Pressure> ---> [治理策略]
```

---

## 16.3 层次化治理：动态数据流图

Linux 的 cgroups 提供了树状的资源隔离结构。在 FRP 中，这棵树是**活的（Live）**。

### 16.3.1 自顶向下的配额流 (Push Quota)

根节点拥有物理资源的全局 $C(t)$。它根据子节点的权重（Weight）或优先级，将 $C(t)$ 分裂并变换为子节点的配额信号。

*   **算子逻辑**：
    $$ \text{Quota}_i(t) = C(t) \times \frac{W_i(t)}{\sum W_j(t)} $$
*   **动态性**：如果系统监测到某个高优先级服务启动（事件触发），权重信号 $W(t)$ 发生阶跃，所有子节点的 $\text{Quota}(t)$ 会在下一个传播周期自动更新。

### 16.3.2 自底向上的需求流 (Pull Demand)

单纯的配额下发会导致浪费（Work-Conserving 问题）。如果节点 A 不需要它的配额，应该借给节点 B。
这需要子节点不断上报 $D(t)$。

*   **算子逻辑**：父节点的 $D_{parent}(t) = \sum D_{child}(t)$。
*   **借用机制**：父节点在计算配额时，不是简单的按权重切分，而是基于 `combineLatest(Signal<Demand_All_Children>, Signal<Total_Capacity>)` 的复杂算子。
    *   *逻辑*：如果 $D_A < \text{Quota}_A$，则剩余部分重新分配给 $D_B > \text{Quota}_B$ 的节点。

### 16.3.3 FRP 实现优势
在传统内核中，这种重分配通常需要复杂的锁和迭代计算，或者是周期性的“负载均衡”线程。
在 FRP 中，这只是**依赖图（Dependency Graph）**中的一次自动重算（Re-evaluation）。当某个子进程进入睡眠，其 $D(t)$ 变为 0，变化沿图向上传播，父节点重新计算，立即将释放的带宽推送到其他忙碌子节点的配额信号中。

---

## 16.4 反馈控制回路：PID 算子化

大多数资源治理问题本质上是：**调整限制（Limit），使系统指标维持在目标值（SetPoint）附近。**

### 16.4.1 为什么需要 PID？
*   **P (比例)**：反应当前误差。例如：延迟高了，马上降低配额。缺点：会有稳态误差（配额降了但延迟还没降下来，或者降得不够）。
*   **I (积分)**：消除历史债务。例如：内存长期不足，积分项累积，施加越来越大的回收压力（从后台回收 -> 暂停分配 -> OOM）。
*   **D (微分)**：预测趋势。例如：延迟虽然还未超标，但在快速上升，D 项提前介入刹车。

### 16.4.2 通用控制器算子

我们可以构建一个通用的 `pid_control` 高阶算子：

```rust
// 伪代码概念
type Error = float;
type ControlOutput = float;

fn pid_controller(
    target: Signal<float>, 
    measured: Signal<float>, 
    kp: float, ki: float, kd: float
) -> Stream<ControlOutput> {
    let error = map2(target, measured, (t, m) => t - m);
    
    // 积分项（带抗饱和 Windup Guard）
    let integral = scan(error, 0.0, |acc, e| clamp(acc + e, -MAX, MAX));
    
    // 微分项
    let derivative = sliding_window(error, 2)
                     .map(|[prev, curr]| curr - prev);
                     
    return combineLatest(error, integral, derivative)
           .map(|(p, i, d)| p*kp + i*ki + d*kd);
}
```

**应用案例：自适应 I/O 节流**
*   **Target**: 维持 SSD 写入延迟 < 5ms。
*   **Measured**: 实际平均写入延迟信号。
*   **Output**: 允许的 IOPS 上限（Token Bucket 的填充率）。
*   **结果**: 当延迟升高，控制器自动降低 IOPS 配额；当延迟恢复，配额自动回升。无需人工设定“最大 IOPS”。

---

## 16.5 背压策略谱系（Backpressure Spectrum）

当 $D(t) \gg C(t)$ 且控制回路已无法通过调度解决问题时，系统进入过载状态。FRP 强调**显式的背压传播**。

### 16.5.1 策略 1: 缓冲 (Buffering) —— 以时间换空间
*   **算子**: `buffer(size)`, `delay`
*   **适用**: 短时突发（Burst）。
*   **陷阱**: Bufferbloat（缓冲区膨胀）。如果 Buffer 过大，会导致延迟急剧上升。
*   **FRP 改进**: 使用 **CoDel (Controlled Delay)** 逻辑作为 buffer 算子的驱逐策略，即监测 buffer 内元素的驻留时间信号。

### 16.5.2 策略 2: 降级 (Degradation) —— 以质量换生存
*   **子**: `switchMap`, `sample`
*   **机制**: 当压力信号 $P(t) > \text{Threshold}$ 时，切换处理流。
*   **例子**:
    *   UI 渲染：从 `FullRenderStream` 切换到 `WireframeStream`（低负载模式）。
    *   日志系统：从 `WriteToDisk` 切换到 `SampleAndDrop`。

### 16.5.3 策略 3: 拒绝 (Rejection) —— 保护系统边界
*   **算子**: `takeWhile`, `filter`
*   **机制**: 在系统入口处（System Call 或 Network Ingress）直接返回错误（EAGAIN, HTTP 503）。
*   **关键**: 拒绝必须**快**。不要在消耗了大量 CPU 解析请求后才拒绝。在 FRP 图中，拒绝算子应尽可能靠近 Source。

### 16.5.4 策略 4: 协作式挂起 (Cooperative Suspension)
*   **机制**: 内核向用户态发送 `Signal<Pressure>`。
*   **行为**: 配合良好的应用（Reactive App）订阅此信号，主动减少 worker 线程或降低轮询频率。这比内核强制挂起线程更高效，避免了上下文切换开销。

---

## 16.6 能耗与热管：多变量控制

能耗管理（Power Management）是资源治理的高级形态，因为它引入了物理约束（温度、电压）。

### 16.6.1 能量预算流
我们将电池视为一个“能量桶”，可以计算出 `Signal<EnergyBudget>`。
*   **输入**: 剩余电量、用户偏好（省电模式/性能模式）、预期使用时间。
*   **输出**: 平均功率限制（Watt Cap）。

### 16.6.2 热节流回路
这是一个典型的安全关键回路：
1.  **Sensor Stream**: 温度传感器以 10Hz 频率产生事件。
2.  **Margin Calculation**: `Margin = T_critical - T_current`。
3.  **Controller**:
    *   如果 Margin 很大：允许 Turbo Boost（超频）。
    *   如果 Margin 接近 0：PID 控制器介入，精细调节电压/频率。
    *   如果 Margin < 0：**熔断器算子（Fuse Operator）** 触发，强制插入 `Idle` 周期（Duty Cycle Modulation）。
4.  **Actuator**: DVFS (Dynamic Voltage and Frequency Scaling) 驱动。

在 FRP 中，这个回路完全独立于调度器运行，但它的输出（当前最大频率）会作为 `Signal<Capacity>` 输入给调度器，导致调度器自动减少任务分配，实现了跨子系统的协同。

---

## 16.7 本章小结

本章展示了 FRP 如何将资源治理转化为信号处理问题：

1.  **标准化**: 所有资源被归一化为 Capacity, Usage, Demand 三类信号。
2.  **自动化**: 资源分配通过数据流图的依赖关系自动传播，无需显式的“管理线程”。
3.  **控制论**: 使用 PID 和反馈回路替代静态阈值，使系统具有自适应性和抗震荡能力。
4.  **背压**: 建立从底层硬件到上层应用的背压通道，确保过载时的优雅降级。

这不仅简化了内核代码（去除了大量状态同步逻辑），还赋予了操作系统前所未有的**可观测性**和**响应速度**。

---

## 16.8 练习题

### 基础题

**1. 移动平均负载 (Moving Average)**
> 设计一个算子组合，模拟 Linux 的 Load Average (1min, 5min, 15min)。
> 输入：`Stream<Tick>` (每 5秒触发), `Signal<ActiveTasks>` (当前活跃任务数)。
> 要求：使用指数加权移动平均 (EWMA) 公式。

<details>
<summary>点击展开提示与参考答案</summary>

*   **提示**：EWMA 的公式是 $S_t = \alpha \cdot Y_t + (1-\alpha) \cdot S_{t-1}$。这正是 `scan` 算子的典型应用场景。
*   **参考思路**：
    1.  定义三个衰减系数 $\alpha_1, \alpha_5, \alpha_{15}$。
    2.  `Stream<Sample> = sample(ActiveTasks, Tick)`。
    3.  `Signal<Load1> = scan(Sample, 0.0, (avg, current) => avg * (1-a1) + current * a1)`。
    4.  同理计算 Load5 和 Load15。
    5.  输出是一个包含三个值的元组流。
</details>

**2. 令牌桶限流器 (Token Bucket)**
> 实现一个 `TokenBucket` 算子。
> 输入：`Stream<Request>`，参数：`rate` (每秒令牌数), `capacity` (桶大小)。
> 输出：`Stream<Request>` (通过的请求) 和 `Stream<Reject>` (拒绝的请求)。

<details>
<summary>点击展开提示与参考答案</summary>

*   **提示**：需要维护的状态是“当前令牌数”和“上次更新时间”。
*   **参考思路**：
    1.  使用 `scan` 维护状态 `(tokens, last_time)`。
    2.  每当 Request 到达：
        *   `now = current_time()`
        *   `delta = now - last_time`
        *   `new_tokens = min(capacity, tokens + delta * rate)`
        *   如果 `new_tokens >= 1`: 发送 Request，状态更新为 `(new_tokens - 1, now)`。
        *   否则: 发送 Reject，状态更新为 `(new_tokens, now)`。
    3.  这个 `scan` 的输出需要被拆分（Unzip）成两个流。
</details>

### 挑战题

**3. 优先级反转的流式解法**
> 在资源治理中，如果低优先级任务占用了共享资源（如锁或 I/O 带宽），导致高优先级任务被饿死，称为优先级反转。
> 请设计一个 FRP 机制，当高优先级流（HighPri Stream）被阻塞时，自动通过信号提升持有资源的低优先级任务的“有效优先级”。

<details>
<summary>点击展开提示与参考答案</summary>

*   **提示**：这就需要**依赖追踪**。资源持有关系本身必须是一个可观测的 Signal。
*   **参考思路**：
    1.  每个任务有一个 `Signal<BasePriority>`。
    2.  资源（如 Mutex）维护一个 `Signal<OwnerTask>`。
    3.  等待队列维护 `Signal<WaitersList>`。
    4.  定义 `Signal<InheritedPriority>`：
        *   对于任务 T：`Max(T.BasePriority, Max(Waiters of Resources owned by T))`。
    5.  这是一个递归定义（因为 T 可能等待 R2，R2 的拥有者 T2 又在等待...）。
    6.  在 FRP 中，这构成了一个动态图。当 HighPri 任务加入等待队列，`WaitersList` 变更，触发 `InheritedPriority` 重算，信号沿依赖图传播给 OwnerTask，调度器立即根据新的优先级信号调度 OwnerTask。
</details>

**4. 预测性内存回收 (Predictive Reclaim)**
> 传统的 OOM 是事后诸葛亮。请设计一个基于**变化率**的内存保护机制。
> 如果内存分速度（Allocation Rate）持续高于回收速度（Reclaim Rate），即使当前仍有空闲内存，也应提前触发保护。请构建这个逻辑。

<details>
<summary>点击展开提示与参考答案</summary>

*   **提示**：比较一阶导数。
*   **参考思路**：
    1.  `Sig<AllocRate> = derivative(AllocCount)`。
    2.  `Sig<ReclaimRate> = derivative(FreeCount)` (注意符号)。
    3.  `Sig<TimeUntilOOM> = CurrentFree / (AllocRate - ReclaimRate)`。
    4.  如果 `AllocRate > ReclaimRate` 且 `TimeUntilOOM < SafetyWindow` (例如 2秒)：
        *   输出 `Signal<Pressure> = High`。
        *   这将提前触发降级算子（如暂停非关键 Alloc），而不是等到 `CurrentFree` 触底。
</details>

---

## 16.9 常见陷阱与错误 (Gotchas)

### 1. 积分饱和 (Integral Windup)
*   **问题**：PID 控制器中，如果执行器已达到物理极限（例如 CPU 频率已降至最低），但误差仍然存在（温度仍过高），积分项会持续累积到一巨大的负值。
*   **后果**：当干扰消失（温度下降）后，控制器需要很长时间来“抵消”那个巨大的积分项，导致频率长时间无法回升，系统性能莫名低下。
*   **修复**：实现 `clamped_integral`。当执行器饱和时，停止累积积分，或限制积分项的上下界。

### 2. 采样混叠与盲区 (Aliasing)
*   **问题**：假如你的资源监控是每 1 秒 Pull 一次。如果一个恶意进程每秒钟只工作 10ms（但在那 10ms 内占满 CPU），然后休眠 990ms。如果采样点正好在休眠期，你会以为系统空闲。
*   **后果**：漏报负载，资源计费漏洞。
*   **修复**：**不要用 Pull 采样**。使用 Push 事件流（Context Switch 事件、Page Fault 事件）进行积分（Accumulate）或计数。只有在最终输出给 UI 时才进行降采样。FRP 的 continuous semantics 必须基于事件积分，而非快照。

### 3. 反馈延迟导致的震荡
*   **问题**：测量温度 -> 决策 -> 调整风扇 -> 温度变化。这个链条有物理延迟（热容）。如果控制器反应太快（P 参数过大），风扇会狂转 -> 停转 -> 狂转。
*   **修复**：
    *   增加**死区 (Deadband)**：在目标温度 $\pm 2^\circ C$ 范围内不调整。
    *   使用预测控制（如上文的 D 项）。
    *   确保采样频率显著高于系统的固有频率。

### 4. 幽灵压力 (Phantom Pressure)
*   **问题**：在层级化治理中，父节点可能因为某个子节点短暂的尖峰而进入“恐慌模式”，对所有子节点施加背压，导致无辜的子节点被限流。
*   **修复**：在信号向上传播时使用**平滑算子**（如分位数 P95 或滑动平均），过滤掉孤立的尖峰（Outliers）。隔离故障域（Isolation），确保背压精准路由到肇事者（Blame Attribution）。
