# 第 10 章：中断、DMA 与设备驱动：把硬件变成流

## 10.1 核心范式转变：硬件即流

在编写 FRP 风格的驱动之前，我们需要改变对硬件的认知模型。

### 10.1.1 传统视角 vs FRP 视角

*   **传统视角（被动与中断）**：硬件是一块寄存器集合。CPU 发送指令，然后“等待”硬件成（忙轮询或睡眠）。当硬件完成时，它通过中断“打断”CPU，强迫 CPU 跳转到 ISR 上下文执行代码。这种模式迫使开发者在两个极其不同的上下文（中断上下文 vs 进程上下文）之间通过锁来同步数据。
*   **FRP 视角（主动流）**：硬件是一个**独立的主体**。
    1.  **输入流（Downstream）**：CPU 并不“操作”硬件，而是向硬件的**命令流**（Command Stream）发送请求。
    2.  **输出流（Upstream）**：硬件并不“打断”逻辑，它是**事件流**（Event Stream）的生产者。中断只是通知流中有新数据的信号。

### 10.1.2 驱动架构的分层

在 Reactive Kernel 中，驱动不再是一大块代码，而是分为三个清晰的阶段：

```text
       [ Physical World ]
              ^
              | (Electrical Signals / DMA)
              v
+-----------------------------+
| 1. Capture Layer (ISR)      |  <-- 极简，无逻辑，不可阻塞
|    Subject.next(RawEvent)   |
+-----------------------------+
              |
              v (Stream<RawEvent>)
+-----------------------------+
| 2. Transform Layer (Logic)  |  <-- 纯函数，状态机，协议解析
|    map/filter/scan/buffer   |  <-- 运行在普通的内核线程池中
+-----------------------------+
              |
              v (Stream<ParsedPacket>)
+-----------------------------+
| 3. Effect Layer (Consumer)  |  <-- 只有这里会对系统状态产生副作用
|    NetworkStack / FS / ...  |
+-----------------------------+
```

---

## 10.2 中断处理：ISR 的消亡与重生

在传统 OS 中，为了性能，我们把逻辑拆分为 Top Half（硬中断，关闭中断）和 Bottom Half（软中断，开启中断）。在 FRP 中，这种区分自然地映射为 **Stream Source** 与 **Stream Operator**。

### 10.2.1 黄金法则：ISR 零逻辑

**Rule of Thumb #1**：FRP 内核中的 ISR（中断服务例程）除了**发布事件**和**必要的硬件 ACK** 之外，不应做任何事情。

ISR 伪代码逻辑：
1.  **ACK**：读取并清除硬件中断状态位（防止硬件死循环触发中断）。
2.  **Mask**（可选）：如果使用 NAPI 模式，屏蔽该中断。
3.  **Emit**：将硬件状态字（Status Word）推送到对应的 `GlobalEventBus` 或 `DeviceSubject`。

### 10.2.2 调度器的介入

一旦 ISR 执行了 `Subject.next(event)`，硬件上下文的任务就结束了。接下来的流变换（Operator）由**调度器（Scheduler）**接管。

*   **传统 Softirq** $\rightarrow$ **高优先级流**：对于网卡接收等高频事件，流的订阅者被标记为高优先级，调度器会优先在当前核心唤醒处理线程。
*   **传统 Workqueue** $\rightarrow$ **普通流**：对于磁盘 IO 完成等允许睡眠的事件，流的处理被分派到普通工作窃取队列中。

这种设计将“何时执行”（调度策略）与“执行什么”（业务逻辑）彻底解耦。

---

## 10.3 DMA 与环形缓冲区：异步副作用管理

DMA（直接存访问）是高性能 IO 的基石。它允许硬件直接读写 RAM。在 FRP 中，DMA 是最复杂的场景，因为它涉及**资源所有权的转移**。

### 10.3.1 所有权流转模型

当我们将一块内存交给 DMA 时，CPU **绝对不能**再触碰它，直到硬件归还所有权。

我们建立两个流来形成闭环：
1.  **Submission Stream (Tx)**：包含 `MemoryRegion` 的事件流。
    *   **Side Effect**：在流的末端（Sink），将物理地址写入硬件寄存器，并“Ring Doorbell”通知硬件。
    *   **Resource Guard**：流经过时，增加内存页的引用计数（Pinning），防止被 Swap 出去。

2.  **Completion Stream (Rx)**：硬件完成操作后的通知流。
    *   **Source**：中断触发。
    *   **Cleanup**：流处理逻辑包含 `unpin` 操作，释放或回收内存。

### 10.3.2 环形缓冲区（Ring Buffer）的流式抽象

硬件通常使用环形队列来管理 DMA 描述符。
*   **硬件指针 (Head)**：硬件更新，表示硬件处理到了哪里。
*   **软件指针 (Tail)**：软件更新，表示软件提交到了哪里。

在 FRP 中，我们将 Ring Buffer 视为一个 **Windowed Stream**：

```text
Stream View:
[Desc 0] [Desc 1] [Desc 2] ... [Desc N] ... (无限序列)

Physical View (Ring):
Buffer[0..Size]

Mapping Operator:
.map((event, index) => {
    physical_index = index % RING_SIZE;
    write_descriptor(physical_index, event);
    update_tail_register(physical_index); // Side Effect
})
```

**Gotcha**：必须小心处理“回绕（Wrap-around）”和“满（Full）”的状态。如果 `Submission Stream` 太快，超过了 `Completion Stream` 的回收速度，流必须**背压（Backpressure）**，暂停上游的发射。

---

## 10.4 驱动生命周期：状态机模式

驱动不仅处理数据，还要管理设备状态（如初始化、挂起、错误恢复）。不要使用散落在各处的 `is_initialized` 布尔标志，使用 FRP 的 **State Machine**。

### 10.4.1 用 `scan` 构建状态机

定义设备状态：
`State = Detached | Probing | Idle | Active | Suspended | Error`

定义控制事件：
`Event = Plug | Unplug | ErrorIRQ | PacketArrived | PowerSaveTimer | Wakeup`

驱动核心逻辑就是一行代码：
```text
DriverStateStream = ControlEventStream.scan(InitialState, (state, event) => Transition(state, event));
```

### 10.4.2 示例：热插拔与错误恢复

```text
Transition Function:
(Probing, InitSuccess) -> Idle
(Idle, PacketArrived)  -> Active
(Active, Timeout)      -> Idle
(Any, HardwareError)   -> Error
(Error, ResetSuccess)  -> Idle  <-- 自动恢复逻辑
(Any, Unplug)          -> Detached
```

这种模式使得驱动程序的逻辑**可测试**且**可视化**。我们可以通过向流中注入模拟事件序列，验证驱动是否会在特定错误组合下死锁。

---

## 10.5 高性能模式：NAPI 与流切换

在高速网络（10Gbps+）中，每个包一个中断会杀死 CPU（Livelock）。Linux 使用 NAPI（混合中断与轮询）。FRP 处理这种模式切换（Switching）异常优雅。

### 10.5.1 `switchLatest` 算子

我们定义两种源流：
1.  **IRQ_Source**：基于中断，一次一个事件。
2.  **Poll_Source**：基于定时器，一次从 DMA Ring 批量拉取多个事件。

我们需要一个 **Strategy Signal（策略信号）**，根据当前负载（Load）决定使用哪个源。

```text
// 负载信号：基于最近 10ms 的包数量计算
LoadSignal = PacketStream.window(10ms).map(count => count > Threshold ? High : Low);

// 最终的数据包流
ActualPacketStream = LoadSignal.map(mode => {
    if (mode == High) {
        DisableIRQ();
        return Poll_Source; // 切换到轮询流
    } else {
        EnableIRQ();
        return IRQ_Source;  // 切换到中断流
    }
}).switchLatest();
```

**Rule of Thumb #2**：当系统负载过高时，**丢弃（Drop）**必须发生在流水线的最前端（甚至在硬件层）。流的背压机制应该能传播到网卡驱动，使其直接丢包或通过 Pause Frame 通知交换机。

---

## 10.6 驱动开发中的常见陷阱 (Gotchas)

### 1. **ISR 中的分配（Allocation in ISR）**
*   **错误**：在 `Source` 的 `map` 操作中 `new Event()`，但这实际上是在中断上下文中运行。
*   **后果**：内存分配器可能试图获取锁或睡眠，导致内核 Panic。
*   **解法**：使用 **Pre-allocated Object Pools（对象池）**。ISR 只是填充池中对象的字段，并将其指针推入流。

### 2. **缓存一致性（Cache Coherency）**
*   **错误**：CPU 写入命令到 RAM，然后通知设备。但数据还在 CPU 的 L1 Cache 中，设备通过 DMA 读到了内存中的旧数据。
*   **解法**：FRP 链中的 Effect 必须显式包含 `dma_sync_for_device`。这应建模为流的一个必然副作用，甚至可以将其封装在 `DmaWriter` 算子内部，对开发者透明。

### 3. **乱序执行（Out-of-Order Execution）**
*   **错误**：编译器或 CPU 为了优化，重排了“写数据”和“写控制寄器（Doorbell）”的指令顺序。
*   **解法**：在流的 Side Effect 阶段，必须使用 **Memory Barriers（内存屏障）**。在 FRP 算子实现层面，确保 `Emit(Data)` 和 `Emit(Trigger)` 之间有屏障保护。

---

## 10.7 本章小结

1.  **中断即消息**：ISR 被降级为极简的消息发布者。
2.  **DMA 即异步流**：利用 Request/Response 流模型管理 DMA 内存的所有权生命周期。
3.  **状态显式化**：使用 `scan` 算子维护驱动状态，替代散乱的标志位。
4.  **动态策略**：使用 `switchLatest` 在中断模式和轮询模式间无缝切换，解决中断风暴。

---

## 10.8 练习题

### 基础题

<details>
<summary><strong>习题 1：按键防抖（Debounce）</strong></summary>

**场景**：GPIO 中断检测物理按键。按下时，电压会抖动多次，产生一串中断。
**任务**：使用 FRP 操作符，将原始中断流 `RawIntStream` 转换为干净的 `KeyPressStream`。要求：滤除间隔小于 20ms 的动。

<details>
<summary><strong>参考答案</strong></summary>
使用 `debounceTime` 或 `throttleTime` 算子。

```text
CleanStream = RawIntStream
    .map(read_gpio_level)       // 1. 读取当前电平 (High/Low)
    .distinctUntilChanged()     // 2. 只有电平变化才通过
    .debounceTime(20ms)         // 3. 必须稳定保持 20ms 才发射
    .filter(level => level == 1); // 4. 只关心按下事件
```
</details>
</details>

<details>
<summary><strong>习题 2：简单的 UART 接收器</strong></summary>

**场景**：UART 串口每收到一个字节产生一个中断。
**任务**：设计一个流，累积字符，直到遇到换行符 `\n`，然后发射整个字符串。

<details>
<summary><strong>参考答案</strong></summary>
这需要状态累积。

```text
CharStream = UART_IRQ_Source.map(read_char);

LineStream = CharStream.scan({buf: "", ready: false}, (acc, char) => {
    if (char == '\n') {
        return {buf: acc.buf, ready: true}; // 标记完成
    } else {
        return {buf: acc.buf + char, ready: false};
    }
})
.filter(acc => acc.ready) // 只通过已完成的行
.map(acc => {
    // 副作用：需要在发射后清空内部 buffer，
    // 这里简化模型，实际 scan 可能需要更复杂的重置逻辑，
    // 或者使用 buffer(boundaryStream) 算子。
    return acc.buf; 
});
```
更优雅的方式是使用 `buffer` 算子配合一个只发射 `\n` 的辅助流。
</details>
</details>

<details>
<summary><strong>习题 3：看门狗（Watchdog）流</strong></summary>

**场景**：硬件有一个心跳要求。如果 CPU 超过 1秒 不“喂狗”（写寄存器），硬件会复位系统。
**任务**：设计一个 FRP 结构，确保只要系统主循环还在运行，就自动喂狗。

<details>
<summary><strong>参考答案</strong></summary>
使用 `interval` 和 `sample`。

```text
// 系统健康信号，例如每完成一个主要任务发射一次
SystemHealthStream = ...; 

// 每 500ms 尝试喂狗
FeedDogStream = timer(500ms).withLatestFrom(SystemHealthStream)
    .filter(([_, lastHealthTime]) => now() - lastHealthTime < 200ms) 
    // 只有当最近 200ms 内系统是健康的，才喂狗
    .map(() => write_watchdog_register());
```
这比在死循环里喂狗更安全，因为如果 `SystemHealthStream` 停止（死锁），喂狗也会停止，系统将正确复位。
</details>
</details>

### 挑战题

<details>
<summary><strong>习题 4：DMA 完成与超时竞争（Race Condition）</strong></summary>

**场景**：你发出一个 DMA 请求，期待 100ms 内完成。如果超时，必须取消 DMA 并报错。但在超时回调执行的一瞬间，DMA 完成中断可能正好到达。
**任务**：使用 FRP 算子（如 `race`, `takeUntil`）设计一个无竞态的请求处理流。

<details>
<summary><strong>参考答案</strong></summary>

```text
function performDmaRequest(req) {
    // 1. 定义完成流
    const completion$ = HardwareInterruptStream
        .filter(id => id == req.id)
        .take(1); // 取一次
    
    // 2. 定义超时流
    const timeout$ = timer(100ms)
        .map(() => { throw new Error("DMA Timeout"); });
    
    // 3. 竞争
    return merge(completion$, timeout$)
        .take(1) // 谁先到取谁，自动取消另一个流的订阅
        .finally(() => {
            // 资源清理：无论成功还是超时，确保解绑内存
            unpin_memory(req.buffer);
        });
}
```
FRP 的 `take(1)` 会自动 unsubscribe 输掉的那个流，如果超时先到，completion 流被取消（忽略后续中断）；如果中断先到，timer 被取消。
</details>
</details>

<details>
<summary><strong>习题 5：流式背压控制（Backpressure Implementation）</strong></summary>

**场景**：用户态写入速度远快于磁盘 IO 速度。
**任务**：设计一个机制，当内核的 `DirtyPageCount` 信号超过高水位线时，阻塞（或暂停）用户态的 `WriteSyscallStream`。

<details>
<summary><strong>参考答案</strong></summary>
这不是简单的流变换，这涉及到跨层协调。

1.  **信号**：`PressureSignal = DirtyPageCount.map(c => c > HighWatermark ? PAUSE : RESUME)`。
2.  **控制**：用户态 `WriteSyscallStream` 必须是一个 **Pull-based** 或 **Controlled** Stream。
3.  **实现**：
    *   在系统调用入口，检查 `PressureSignal`。
    *   如果是 `PAUSE`，不直接执行写操作，而是将当前任务挂起到一个 `WaitQueue` 中。
    *   当 `PressureSignal` 变为 `RESUME` 时，触发 `WaitQueue` 作为一个新的 Event Source，重新注入任务。
    *   在 FRP 中，这可以用 `pausable` 算子或 `windowToggle` 建模。

</details>
</details>

<details>
<summary><strong>习题 6：优先级反转的流式解法</strong></summary>

**场景**：低优先级流（日志）和高优先级流（网络心跳）共享同一个 I2C 总线（需要互斥）。如果不加锁，如何保证高优先级流不被无限期阻塞？
**提示**：思考“单一消费者”模式。

<details>
<summary><strong>参考答案</strong></summary>
将 I2C 控制器建模为一个 **Actor** 或 **Single Stream Consumer**。

1.  **Merge**：`RequestStream = merge(NetworkHeartbeat$, LogWrite$)`。
2.  **Priority Queue**：在 `RequestStream` 和实际硬件执行之间，插入一个**优先级缓冲算子（PriorityBufferOperator）**。
    *   它不是简单的 FIFO。
    *   它根据请求的 QoS 标签排序。
3.  **Execution**：驱动从这个 Buffer 中拉取（Pull）请求执行。
4.  **Result**：执行结果通过每个请求附带的 `Promise/Future` 返回给原流。

这样，即使 Log流 积压了 100 个请求，一旦 Heartbeat 请求进入 Buffer，它会插队到最前面，并在上一个 Log 请求完成后立即执行。无锁，无优先级反转。
</details>
</details>
