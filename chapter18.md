# 第 18 章：图形与输入：低延迟渲染管线的 FRP 化

## 1. 开篇与核心目标

在传统操作系统（如 Linux/X11, Windows GDI/DWM）中，图形栈通常是“命令式”和“回调驱动”的混合体。应用程序调用 `drawRect`，驱动程序触发 `vsync` 中断，窗口管理器通过复杂的锁机制来同步这两者。这种架构容易导致画面撕裂（Tearing）、掉帧（Stuttering）以及输入延迟（Input Lag）。

**FRP 重构的核心理念**：
1.  **输入不是回调**：输入是源源不断的**离散事件流（Stream）**。
2.  **画面不是画布**：屏幕上的像素状态是逻辑状态随时间的**连续映射（Behavior/Signal）**。
3.  **渲染即采样**：GPU 渲染管线仅仅是在垂直同步信号（Vsync）到达的瞬间，对上述“画面信号”的一次**原子采样（Atomic Sampling）**。

**本章学习目标**：
*   掌握如何构建**从中断到应用**的零拷贝输入流管线。
*   理解**场景图（Scene Graph）作为信号**的各种组合模式。
*   深入理解**Vsync 驱动的离散化**：如何将连续的逻辑时间映射到离散的帧缓冲区。
*   设计具有**背压（Backpressure）**能力的 GPU 命令队列，防止资源耗尽。
*   实现**Late Latching（晚期锁存）**技术，将“动作-光子”延迟降至物理极限。

---

## 2. 文字论述

### 2.1 输入管线：从硬件噪声到语义意图

输入处理的本质是**去噪**和**语义提升**。在传统内核中，这往往通过中断下半部（Bottom Half）和 TTY 行规程等分散的逻辑处理。在 FRP 内核中，这是一条清晰的变换管线。

#### 2.1.1 物理层流（The Physical Stream）
硬件中断产生最原始的事件。对于高回报率鼠标（1000Hz）或触摸屏，这会产生巨大的事件暴。

```text
[ ISR: Interrupt Service Routine ]
      | (write to ring buffer)
      v
[ Kernel Worker: Hardware Stream ]
      | Event: { scancode: 0x1E, time: 10001, pressure: 0 }
      | Event: { scancode: 0x1E, time: 10002, pressure: 10 } (Jitter?)
      v
[ Operator: Debounce & Throttle ]
      | (Filter out mechanical noise < 5ms)
      v
[ Operator: Calibration & Deadzone ]
      | (Apply drift correction for joysticks)
      v
[ Operator: Map ]
      | (Scancode -> Logical Key: KEY_A)
      v
[ Output: Logical Input Stream ]
```

#### 2.1.2 语义层流与手势识别
应用层通常不关心“坐标(x,y)处有压力”，只关心“点击”或“拖拽”。这需要引入状态机算子。

*   **`scan` 算子**：用于累积状态。例如，识别“拖拽”需要记录 `MouseDown` 的位置，并持续比较 `MouseMove` 的距离是否超过阈值。
*   **`buffer` / `window` 算子**：用于多指手势。例如，收集 100ms 内的所有触摸点位移，计算其协方差矩阵判断是“缩放”还是“旋转”。

### 2.2 渲染管线：作为时间函数的 UI

FRP 最优雅的地方在于处理**随时间变化的值**。

#### 2.2.1 界面即信号 (UI as Signal)
与其命令窗口“移动到 (x,y)”，不如定义窗口的位置是一个信号 `Pos(t)`。
$$ \text{Pos}(t) = \text{InitialPos} + \int \text{Velocity}(t) \cdot dt $$

渲染引擎不需要知道窗口“何时”移动了，它只需要在每一帧询问：**“现在 (t=now)，你的值是什么？”**

#### 2.2.2 复合与依赖 (Composition & Dependencies)
操作系统桌面是一个巨大的组合信号：
```text
RootSignal (Desktop)
    |
    +-- combineLatest (z-order sort)
          |
          +-- WindowA_Signal (Texture, Pos, Alpha)
          |
          +-- WindowB_Signal (Texture, Pos, Alpha)
          |
          +-- Cursor_Signal (Bitmap, Pos)
```
**无撕裂保证**：FRP 引擎必须保证“无毛刺传播”（Glitch-freedom）。即在同一帧内，如果 `WindowA` 的位置依赖于 `ParentContainer` 的位置，渲染引擎在采样时必须获取到两者一致的状态，不能混用旧的父坐标和新的子坐标。

### 2.3 时间模型与 Vsync 心跳

图形系统是**硬实时**系统。错过了 Vsync 就是错过了截止时间（Deadline）。

#### 2.3.1 渲染循环的流式表达
```text
( Hardware Vsync IRQ )
       |
       v
[ Vsync Stream ]  <-- (Global Pulse 60/120/144Hz)
       |
       +--(1. Input Sampling & Physics Step)--+
       |                                      |
       |  (Logic updates state signals)       |
       |                                      |
       +--(2. Scene Graph Traversal)----------+
       |                                      |
       |  (Snapshot all Signals at t=now)     |
       |                                      |
       +--(3. Command Generation)-------------+
       |                                      |
       v                                      v
[ GPU Command Stream ]                 [ Audio Stream ]
       | (Backpressure applied here)
       v
[ DMA to GPU ]
```

#### 2.3.2 延迟优化技巧：Late Latching
为了极低的延迟（如 VR），我们希望尽量推迟“读取输入”的时间。
在 FRP 中，这意味着输入流的**采样点**被推迟到 `Vsync` 事件处理管线的深处，紧邻 `Command Generation` 之前。
这要求输入流必须是 `Hot Signal`（随时可读最新值），而不是只有在事件发生时才推送的 `Cold Stream`。

### 2.4 资源治理：GPU 背压

GPU 的命令缓冲区（Ring Buffer）是有限的。如果 CPU 提交速度过快（例如游戏逻辑跑在 1000FPS，而屏幕只有 60Hz），会导致巨大的延迟队列。

**FRP 解决方案**：
*   **背压（Backpressure）**：`GPUCommandStream` 是一个有界流。
*   **反馈回路**：GPU 完成一帧渲染会产生 `FrameDone` 事件。
*   **调度策略**：渲染循环的 `zip` 算子会等待 `Vsync` **AND** `GPU_Ready`。如果 GPU 没准备好，即使用户输入更新了，渲染循环也会暂停（或丢弃该帧），从而自然地控制了 CPU 的步调。

---

## 3. 本章小结

1.  **输入去耦**：将物理设备产生的原始中断流，通过 `map/filter/scan` 等算子链，逐步提升为语义化的 `UserActionEvent` 流。
2.  **状态连续性**：UI 状态被建模为连续信号（Behavior），解决了“何时重绘”的复杂性——系统只需按 Vsync 频率对信号进行采样。
3.  **时间一致性**：利用 FRP 的事务性更新或拓扑排序，确保每一帧的渲染快照在逻辑上是原子的，彻底消除画面撕裂。
4.  **资源反馈**：显式地将 GPU 负载和队列深度作为信号反馈给调度器，利用流的背压机制实现自动的帧率平滑（Frame Pacing）。

---

## 4. 练习题

### 基础题 (熟悉概念)

<details>
<summary><strong>习题 1: 鼠标平滑与加速度曲线 (Stream Transformation)</strong></summary>

**题目**：
你有一个原始鼠标输入流 `RawMouseStream<DeltaX, DeltaY, Time>`。请设计个 FRP 变换链，实现以下功能：
1.  **去噪**：忽略 `|Delta| < 2` 且时间间隔 `< 5ms` 的微小抖动。
2.  **加速**：应用非线性公式 `Output = Delta * (1 + k * |Speed|)`。
3.  **输出**：生成 `SmoothMouseStream`。

**提示**：
*   需要计算速度 `Speed`，这依赖于 `Delta` 和 `Time`。
*   使用 `map` 进行纯函数计算。
*   使用 `filter` 进行去噪。

**参考答案**：
1.  **Step 1 (Speed Calc)**: `map` 原始流，计算 `Speed = sqrt(dx^2 + dy^2) / dt`。将流转换为 `{dx, dy, speed}`。
2.  **Step 2 (Filter)**: `filter` 条件：`if (sqrt(dx^2+dy^2) < 2 && dt < 5ms) return false;`
3.  **Step 3 (Accelerate)**: `map` 计算：`factor = 1 + k * speed; return {x: dx*factor, y: dy*factor};`
4.  **注意**：这里的状态主要体现在“上一帧的时间戳”用于计算 dt，可以使用 `scan` 或 `pairwise` 算子来携带上一个事件的信息。
</details>

<details>
<summary><strong>习题 2: 实现 "Drag-and-Drop" 状态机 (State Machine)</strong></summary>

**题目**：
给定 `MouseDown`, `MouseMove`, `MouseUp` 三个基础流。请组合它们，输出一个 `DragStream`，该流只在拖拽发生时发出 `{Status: Dragging, CurrentPos, StartPos}` 事件。
**规则**：按下鼠标并移动超过 10 像素才算开始拖拽；松开鼠标结束拖拽。

**提示**：
*   这是经典的 `switchLatest` 或 `flatMap` 场景。
*   拖拽是一个“临时流”，生于 Down，死于 Up。

**参考答案**：
1.  `DragStream = MouseDown.flatMap(startEvent => ...)`
2.  在 flatMap 内部：
    *   监听 `MouseMove`。
    *   使用 `takeUntil(MouseUp)` 来自动结束流。
    *   使用 `scan` 或 `map` 计算 `distance = |currentPos - startEvent.pos|`。
    *   使用 `skipWhile(dist < 10)` 来过滤掉仅仅是点击时的微小抖动。
    *   一旦通过阈值，映射为 `{Status: Dragging, ...}`。
3.  最终得到的是一个只包含有效拖拽动作的高层流。
</details>

<details>
<summary><strong>习题 3: 简单的光标闪烁 (Time-based Signal)</strong></summary>

**题目**：
在文本框中，光标需要以 1Hz 的频率闪烁（500ms 显示，500ms 隐藏）。但当用户输入字符时，光标应立即变为可见，并重置闪烁计时器。请构建 `CursorVisible` 信号 (Boolean)。

**提示**：
*   涉及时间流 `Timer` 和 输入流 `KeyPress` 的合并。
*   `switchLatest` 是重置计时器的关键。

**参考答案**：
1.  定义 `BlinkStream`: `Timer(period: 1000ms).map(t => t % 1000 < 500)`.
2.  定义 `ActivityStream`: `KeyPress.mapTo(true)`. // 按键时总是 true
3.  **组合逻辑**：我们需要在按键时“切换”到一个新的计时器流，这个新流以 `True` 开始。
4.  `CursorSignal = KeyPress.startWith(Init).switchMap(() =>`
    `   Timer(0, 500ms).map(i => i % 2 == 0)` // 产生 true, false, true...
    `)`
5.  每当 `KeyPress` 发生，`switchMap` 会丢弃旧的定时器，启动一个新的定时器（从 true 开始），完美实现“输入时常亮，停止后恢复闪烁”。
</details>

### 挑战题 (深入内核)

<details>
<summary><strong>习题 4: 垂直同步感知渲染循环 (Vsync-Aware Loop)</strong></summary>

**题目**：
设计一个渲染调度器。
输入：`SceneSignal` (包含复杂的 3D 场景)。
输出：`FrameBufferStream`。
**约束**：
1.  如果场景计算耗时超过 16ms (60Hz)，必须放弃当前帧的计算，直接复用上一帧（或插值），避免阻塞 Vsync 流导致级联延迟。
2.  统计“掉帧率”作为一个监控信号。

**提示**：
*   使用 `timeout` 算子。
*   使用 `sample` 和 `race` 机制。

**参考答案**：
1.  **触发源**：`VsyncTrigger` 流。
2.  **渲染任务**：`RenderTask = SceneSignal.take(1).map(scene => heavy_computation(scene))`。
3.  **竞态逻辑**：
    对于每个 Vsync 脉冲：
    `CurrentFrame = race(`
      `RenderTask.map(frame => { status: OK, data: frame }),`
      `Timer(15ms).map(_ => { status: TIMEOUT, data: last_frame })`
    `)`
4.  **状态更新**：如果 `status == TIMEOUT`，则触发降级策略（例如降低下一帧的 LOD/分辨率），并更新 `DropCountSignal`。
5.  **输出**：将赢得竞态的数据送入 Scanout。
</details>

<details>
<summary><strong>习题 5: 自适应分辨率 (Adaptive Feedback Loop)</strong></summary>

**题目**：
为了保持 60FPS，当 GPU 负载过高时，我们需要动态降低渲染分辨率。请构建一个反馈回路。
输入：`FrameTime` (上一帧 GPU 耗时)。
输出：`RenderScale` (0.5 ~ 1.0)。
**要求**：使用 PID 控制或简单的增量控制逻辑，使 `FrameTime` 稳定在 14ms 左右。

**提示**：
*   这是一个典型的控制系统 `Error -> Correction -> Process -> Output`。
*   使用 `scan` 算子维护当前的 `RenderScale` 状态。

**参考答案**：
1.  **误差流**：`ErrorStream = FrameTimeStream.map(t => 14ms - t)`。
2.  **控制流**：
    `TargetScale = ErrorStream.scan((currentScale, error) => {`
       `delta = error * Kp;` // P 控制器
       `newScale = clamp(currentScale + delta, 0.5, 1.0);`
       `return newScale;`
    `}, initialScale=1.0)`
3.  **应用**：渲染管线订阅 `TargetScale`。
4.  **注意**：为了避免画面忽大忽小（Oscillation），可能需要对 `TargetScale` 加上 `movingAverage` 滤波或迟滞（Hysteresis）处理。
</details>

<details>
<summary><strong>习题 6: 零拷贝合成器的所有权流转 (Zero-Copy Ownership)</strong></summary>

**题目**：
在合成器（Compositor）中，App 生产 Buffer，合成器消费 Buffer。如何利用 Rust 风格的生命周期或 Move 语义，在 FRP 流中表达 Buffer 的所有权转移？
目标：App 只有在合成器释放 Buffer 后才能复用它。

**提示**：
*   使用两个流：`SubmitStream` (App -> Comp) 和 `ReleaseStream` (Comp -> App)。
*   这形成了一个基于令牌（Token）的背压循环。

**参考答案**：
1.  **资源池**：App 维护一个 `FreeBuffers` 队列。
2.  **生产**：
    `AppRenderStream = FreeBuffers.available().flatMap(buf => render(buf))`
    产生事件 `FrameReady(buf_handle)`。此时所有权移交。
3.  **消费**：
    合成器订阅 `FrameReady`。
    `CompositorStream = FrameReady.map(buf => {`
       `scanout(buf);`
       `return buf; // Pass through`
    `})`
4.  **回收**：
    当 `CompositorStream` 完成显示（下一个 Vsync 到来，翻页完成），触发 `FrameDisplayed(buf)`。
    App 订阅 `FrameDisplayed`，将 `buf` 放回 `FreeBuffers`。
5.  **背压**：如果 `FreeBuffers` 为空，`AppRenderStream` 自动挂起（如果不使用 `available()` 挂起，则需要丢弃绘制请求）。这是最自然的显存流控。
</details>

<details>
<summary><strong>习题 7: 安全输入路径与防点击劫持 (Secure Input Path)</strong></summary>

**题目**：
恶意 App 可能创建一个透明窗口覆盖在“支付按钮”上。在 FRP 架构中，如何确保点击事件只路由给**用户肉眼看到**的那个窗口？

**提示**：
*   输入路由（Input Routing Table）不能是静态的。
*   它必须是渲染结果的**派生信号**。

**参考答案**：
1.  **真理来源**：场景图信号 `SceneSignal` 包含了所有窗口的位置、大小、层级（Z-Order）和透明度（Alpha）。
2.  **派生 HitTest Map**：
    定义 `HitTestMap = SceneSignal.map(scene => generate_collision_tree(scene))`。
    **关键逻辑**：在生成碰撞树时，忽略 `Alpha ~= 0` 的区域，且遵循从上到下的遮挡剔除（Occlusion Culling）。
3.  **事件路由**：
    `ClickStream.withLatestFrom(HitTestMap, (click, map) => map.query(click.x, click.y))`
4.  **安全性**：
    由于 `HitTestMap` 是直接从渲染数据派生的，且由受信任的合成器内核计算。
    只要合成器不被攻破，任何未被渲染（不可见）的窗口在数学上就不存在于 `HitTestMap` 中，因此永远无法接收点击事件。这从架构层面根除了点击劫持。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 采样混叠 (Sampling Aliasing)
*   **现象**：高频移动鼠标画圆，屏幕上却显示为多边形或断断续续的线段。
*   **原因**：渲染循环只在 Vsync 时刻采样一次位置 `Pos(t)`。在这 16ms 期间丢失了所有中间的历史轨迹。
*   **解决**：对于绘图类应用，不能只订阅 `Signal<Position>`。必须订阅 `Stream<Event>` 并在 Vsync 间隔内进行**聚合（Accumulate）**，将这一帧内的所有点连成线段一次性提交。

### 5.2 信号“闪烁” (Glitches / Diamond Problem)
*   **现象**：窗口背景变黑了一帧，或者按钮文字跑到了按钮外面一瞬间。
*   **原因**：依赖图中的菱形结构。
    ```text
          [ Theme (Signal) ]
         /                  \
    [Button Color]      [Text Color]
         \                  /
          [ Draw Command ]
    ```
    如果 `Theme` 更新，`Button Color` 先更新并触发重绘，此时 `Text Color` 还是旧值，导致一瞬间的颜色不匹配。
*   **解决**：使用支持 **Glitch-Free** 传播的 FRP 库（通常基于拓扑排序的 Push 引擎，或基于 Pull 的采样引擎）。在 OS 内核中，通常采用“双缓冲状态”：在 Vsync 计算期间，冻结所有依赖图的输入，计算完成后统一原子切换。

### 5.3 优先级反转 (Priority Inversion in Input)
*   **现象**：系统负载很高（正在编译代码），鼠标光标变得卡顿，甚至无法移动。
*   **原因**：鼠标渲染流被合并到了主渲染循环中，或者处理鼠标中断的线程被抢占。
*   **解决**：**硬件光标（Hardware Cursor）**。
    将光标位置建模为一个独立的、高优先级的 `Signal<Pos>`，直接映射到显卡的硬件寄存器，绕过主合成器的繁重计算。即便主界面卡死，光标依然流畅，这对于用户体验至关重要。

### 5.4 内存带宽饱和
*   **现象**：FRP 鼓励不可变数据和函数式变换，初学者容易写出 `Scene.map(scene => clone(scene).modify())` 的代码。
*   **后果**：每帧 60 次的全场景深拷贝会瞬间吃光内存带宽。
*   **解决**：使用**持久化数据结构（Persistent Data Structures）**或**写时复制（COW）**技术。只复制变化的节点，共享不变的子树。

### 5.5 冷热流混淆
*   **现象**：窗口最小化后，依然在消耗大量 CPU 进行动画计算。
*   **原因**：动画流是 `Hot` 的，即便没有观察者（渲染器不采样），它依然在跑 `scan` 更新内部状态。
*   **解决**：利用 `switch` 或 `refCount` 机制。当窗口 `VisibleSignal` 变为 false 时，断开上游动画流的订阅，使其休眠。
