# 第 9 章：IPC 与同步：用消息流替代锁 (chapter9.md)

## 1. 开篇与目标

### 1.1 传统内核的并发噩梦
在传统的操作系统设计教科书中，第 5 章或第 6 章通常是学生的噩梦：并发控制。我们学习了原子指令、自旋锁（Spinlock）、互斥锁（Mutex）、信号量（Semaphore）、条件变量（Condition Variable）、读写锁（RWLock）以及屏障（Barrier）。

我们在内核代码中小心翼翼地放置这些锁，试图保护共享数据结构。然而，这种“守卫式”的编程模型带来了无尽的问题：
- **死锁（Deadlock）**：ABBA 锁顺序问题时刻威胁着系统稳定性。
- **不可组合性（Lack of Composability）**：你不能简单地把两个基于锁的原子操作组合成一个新的原子操作，而不暴露锁的内部细节。
- **可观测性黑洞**：当系统挂起时，很难通过内存快照得知“谁在等谁，为什么等了这么久”。
- **优先级反转（Priority Inversion）**：低优先级线程持有锁，导致高优先级线程被阻塞，甚至导致系统看门狗超时。

### 1.2 FRP 的核心承诺：通信即共享
本章的目标是利用 FRP 的核心思想——**“不要通过共享内存来通信，而要通过通信来共享内存”**（这也是 Go 语言 CSP 模型的格言，但在 FRP 中我们用流来实现），将同步原语重构为**事件流（Streams）**和**状态信号（Signals）**。

在 FRP OS 中：
*   **没有显式的锁**：原子性通过“单一写入流”的顺序性保证。
*   **没有显式的等待**：阻塞操作变为对“完成事件”的订阅。
*   **状态即函数**：当前状态是历史事件序列对初始状态进行 `scan`（累积）的结果。

**学习目标**：
1.  **思维转换**：从“锁住资源转变为“序列化请求”。
2.  **核心模式**：掌握 `Serialized Stream`、`Backpressure Channel` 和 `Reactive State` 三大模式。
3.  **复杂场景**：解决读者-写者问题（Readers-Writer）、跨核通信（Core-to-Core）和异步 RPC。
4.  **实战推演**：如何用流构建一个无锁的进程调度队列。

---

## 2. 深度论述：流式并发架构

### 2.1 锁的消亡：序列化流 (Serialization via Streams)

#### 2.1.1 传统模型 vs. 序列化模型
在传统 OS 中，为了保护一个共享对象（比如进程控制块 PCB），任何想修改它的线程都必须先获取锁。这是一种“抢占式访问”。

在 FRP 模型中，共享对象不再是一个被动的内存块，而是一个**主动的状态机**（或称为 Actor/Reactor）。它拥有一个**输入流（Input Stream）**。所有想修改状态的组件，只能向这个流发送“意图（Intent）”或“命令（Command）”。

由于流本质上是**有序的事件序列**，流理引擎（Runtime）会保证同一个流中的事件被**串行地**（Serial）处理。

```ascii
[ 传统模型：竞争与阻塞 ]
Thread A --lock()--> | 互斥 |
                     |  锁  | <--> [ 共享数据 PCB ]
Thread B --lock()--> | 区域 |      (被动被修改)

----------------------------------------------------

[ FRP 模型：合并与流转 ]
Thread A --Event(SetPriority)--> \
                                  (Merge) --> [ Input Stream ] --> (Scan Operator) --> [ PCB Signal ]
Thread B --Event(UpdateState)--> /            (自动序列化)         (状态更新逻辑)      (派生出的只读状态)
```

#### 2.1.2 Scan 算子：状态的守护者
`scan`（或 `fold`）是 FRP 中实现状态管理的核心算子。
公式：`CurrentState = Stream<Event>.scan(InitialState, (State, Event) => NewState)`

这个 reducer 函数 `(State, Event) => NewState` 必须是**纯函数**，且执行速度极快。因为它是在临界区内执行的。这样，我们把不确定的并发修改，变成了确定性的函数变换。

### 2.2 IPC 通信管道：Channel 设计与背压

IPC（进程间通信）不仅仅是数据搬运，更是**流速控制**。如果生产者（如高速网卡驱动）比消费者（如日志磁盘写入）快，内存就会爆掉。

#### 2.2.1 朴素流的缺陷
如果直接使用无限缓冲的 `Subject`，就是埋雷。
`NIC_RX_Stream.subscribe(Disk_Write_Stream)` —— 如果磁盘卡顿，网卡中断产生的数据包会堆积在 RAM 中，导致 OOM（Out of Memory）。

#### 2.2.2 引入背压（Backpressure）
在 FRP 内核中，一个健壮的 IPC Channel 由两条流组成：
1.  **Downstream (Data)**: `Stream<Message>` —— 承载数据。
2.  **Upstream (Credit)**: `Stream<Ack>` 或 `Signal<Capacity>` —— 承载许可。

**信用机制（Credit-Based Flow Control）**：
*   消费者初始化时发送 Credit（比如 10）。
*   生产者每发一个消息，本地 Credit 减 1。
*   当 Credit 为 0，生产者**挂起**（如果是在程中）或**丢弃/报错**（如果是硬件中断上下文）。
*   消费者处理完消息后，发送 Ack，生产者 Credit 加 1。

这种机制在 FRP 中可以通过 `zip` 或自定义的 `controlledBy` 算子实现，确保数据流动的速率由最慢的一环决定。

### 2.3 同步原语的 FRP 映射

让我们把 OS 教科书里的原语一个个干掉：

| 传统原语 | 目的 | FRP 等价物 | 原理说明 |
| :--- | :--- | :--- | :--- |
| **Mutex** | 互斥访问 | **Serialized Stream** | 利用流的串行处理特性，同一时刻只处理一个事件。 |
| **Condition Variable** | 等待特定条件 | **Filter + First** | `StateSignal.filter(condition).take(1)`。当状态满足条件时触发，取第一个。 |
| **Semaphore** | 资源计数 | **Resource Stream** | 这里的流不仅传递数据，还代表“令牌”。从流中 `take` 一个元素等于 P 操作。 |
| **Barrier** | 多方汇合 | **Zip Operator** | `Stream.zip(A, B, C)`。只有当 A, B, C 都产生事件时，zip 才输出一个元组。 |
| **Read-Write Lock** | 读多写少优化 | **MVCC Signal** | 见下文 2.4 节。 |

### 2.4 共享内存的高级模式：MVCC 与 RCU

有些场景下，消息传递太慢（例如读取页表、频繁查询路由表）。我们需要让多个读取者并行访问，且不被写入者阻塞。

**MVCC（多版本并发控制）在内核态的应用**：
1.  **状态即指针**：`StateSignal` 内部持有的不是巨大的结构体，而是一个指向不可变数据结构（Immutable Data Structure）的指针（或 `Arc/Rc`）。
2.  **写路径（串行）**：写入事件触发 `Update` 函数。函数**复制**原数据（或利用持久化数据结构的结构共享特性），修改副本，然后原子地交换指针。
3.  **读路径（并行）**：读取者只需获取当前 Signal 的值（指针）。由于数据不可变，读取者可以安全地持有这个旧版本的引用，哪怕写入者已经更新了指针指向新版本。
4.  **回收（GC/Epoch）**：旧版本数据何时释放？依靠引用计数归零，或基于 Epoch 的延迟回收流。

这种模式完美契合 Rust 的 `Arc<SwapArc>` 或类似机制，实现了**零锁、零阻塞读取**。

### 2.5 跨核通信（Core-to-Core）：硬件层面的流

在多核系统中，每个 CPU 核心都有自己的**Event Loop**。
跨核通信不再是“锁住总线”，而是“投递邮件”。

**场景：Core 0 想唤醒运行在 Core 1 上的任务。**
1.  Core 0 构造一个 `WakeupEvent`。
2.  Core 0 将事件推入 Core 1 的硬件/软件队列（Lock-free Ring Buffer）。
3.  Core 0 触发 Core 1 的 IPI（核间中断）或置位 Doorbell。
4.  Core 1 的中断处理流（Interrupt Stream）捕获信号，从队列取出事件，注入到 Core 1 的主事件流中。

这实际上构建了一个分布式的 Actor 系统。每个核心是一个 Actor，通过消息流交互。这消除了昂贵的 Cache Line 颠簸（False Sharing）。

### 2.6 异步 RPC 与结构化并

内核中充斥着“请求-等待”模式（如 `read()` syscall）。
一个 RPC 调用 `call(arg)` 被拆解为：
1.  **Request Stream**: 发出请求。
2.  **Response Stream**: 这是一个 `Observable`。
3.  **生命周期绑定**：

```haskell
// 伪代码：带超时的 RPC
responseStream = service.request(args)
    .take(1)                        // 只要一个结果
    .timeout(50ms, ErrorStream)     // 组合时间流，50ms 后切换到错误流
    .takeUntil(CancelSignal)        // 如果用户取消（Ctrl-C），立即截断流
```

这展示了 FRP 的强大之处：**超时、取消、错误处理**不再是散落在各处的 `if/else`，而是声明式的算子组合。

---

## 3. 本章小结

*   **同步即序列化**：不要试图在并发中从外部控制顺序，而是将并发请求汇聚成一条有序的流。`Stream Merge` + `Scan` 是替代 Mutex 的万能公式。
*   **通信即背压**：没有背压的 Channel 只是内存泄漏的倒计时。所有 IPC 必须含反向的 Credit 流。
*   **等待即订阅**：将所有的阻塞等待（Wait）转化为对特定事件的订阅（Subscribe）。利用 `filter` 和 `zip` 表达复杂的同步逻辑。
*   **读取即快照**：利用不可变数据结构和原子指针交换（MVCC），实现高性能的无锁读取路径。

---

## 4. 练习题

### 基础题

#### 练习 9.1：消灭互斥锁（计数器）
**场景**：系统统计模块。多个线程试图增加全局计数器 `pkt_count`。
**问题**：
1. 请定义该场景下的 Input Stream 和 State Signal。
2. 描述当两个线程几乎同时发出增加请求时，Runtime 是如何处理的。
**提示**：关注 `merge` 算子的行为和 `scan` 的原子性。

<details>
<summary>参考答案</summary>

1.  **定义**：
    *   **Input Stream**: `Stream<int> IncrementStream`。输入事件是增加的数量（如 `+1`, `+100`）。
    *   **State Signal**: `Signal<long> TotalCountSignal`。
    *   **Logic**: `IncrementStream.mergeAll().scan(0, (acc, delta) => acc + delta)`.

2.  **运行时行为**：
    *   虽然两个线程可能在不同的核心上并发产生事件，但 `IncrementStream` 的实现（通常基于 MPSC 队列）会将这些事件排队。
    *   消费端的 `scan` 算子运行在单一的上下文（或受保护的临界区）中，依次从队列取出事件：先处理 Event A，更新 State；再处理 Event B，更新 State。
    *   因此，不存在 Read-Modify-Write 的竞态条件。

</details>

#### 练习 9.2：条件变量的流化
**场景**：一个线程需要等待 `BatteryLevel > 20%` 才能开始执行耗电任务。
**问题**：用流算子写出这个逻辑。假设有一个 `Signal<int> BatterySignal`。
**提示**：使用 `filter` 和 `first`（或 `take(1)`）。

<details>
<summary>参考答案</summary>

```typescript
// 伪代码
TaskStartStream = BatterySignal
    .map(level => level > 20)       // 转换为 Signal<bool>
    .distinctUntilChanged()         // 只在状态跳变时触发
    .filter(isReady => isReady)     // 过滤掉 false 的情况
    .take(1);                       // 只取第一次满足条件

// 订阅这个流来启动任务
TaskStartStream.subscribe(() => startHeavyTask());
```
相比于传统的 `while(level <= 20) cond_wait(&cond, &lock)`，这种方式不需要持有锁，也不会虚假唤醒。

</details>

#### 练习 9.3：Channel 背压实现
**场景**：管道（Pipe）实现。Writer 进程写数据，Reader 进程读数据。缓冲区大小 4KB。
**问题**：设计 Writer 端的流控逻辑。
**提示**：Writer 需要消费 Reader 发回的 `BytesReadEvent` 来补充 Credit。

<details>
<summary>参考答案</summary>

1.  Writer 维护一个本地状态 `AvailableSpace`，初始值为 4096。
2.  Writer 监听两个流的混合：
    *   `WriteRequest` (来自用户，减少 Space)
    *   `AckEvent` (来自 Reader，增加 Space)
3.  **逻辑**：
    *   当 `WriteRequest` 到来且 `AvailableSpace >= data.len`：允许写入，`AvailableSpace -= data.len`。
    *   当 `WriteRequest` 到来且 `AvailableSpace < data.len`：**挂起**该请求（将其存入 pending 队列，不处理）。
    *   当 `AckEvent` 到来：`AvailableSpace += ack.amount`。检查 pending 队列，如果空间足够，重新激活挂起的请求。

</details>

### 挑战题

#### 练习 9.4：解决优先级反转 (Priority Inversion)
**场景**：高优先级流 H 需要等待低优先级流 L 释放资源。在 FRP 中，这表现为 H 的事件排在 L 的一堆耗时处理事件后面（在同一个队列中）。
**问题**：如何在不引入复杂的优先级继承互斥锁的情况下，设计流调度器来缓解此问题？
**提示**：不要只用一个 FIFO 队列。思考多队列 + 抢占。

<details>
<summary>参考答案</summary>

在 FRP OS 中，解决此问题的关键是**基于优先级的事件调度**：

1.  **多级队列**：调度器不维护单一的 Event Queue，而是维护 `HighPriorityQueue` 和 `LowPriorityQueue`。
2.  **占式执行（Preemptive Execution）**：
    *   调度器 loop 总是优先检查 High 队列。
    *   如果 L 流正在执行一个耗时的 `fold` 操作（例如处理大块数据复制），必须设计为可中断的（chunked processing）。
    *   在处理完 L 的一个小 chunk 后，调度器检查 High 队列。如果有 H 事件，立即切换去处理 H。
3.  **资源提升（Boost）**：如果 H 确实逻辑上依赖 L 的结果（数据依赖），系统应发送一个 `BoostSignal` 给调度器，临时将 L 流的剩余事件提升到 High 队列处理，直到依赖解除。

</details>

#### 练习 9.5：无锁的读写锁 (Reader-Writer Problem)
**场景**：全局路由表。每秒查询 10 万次，每小时更新 1 次。
**问题**：设计一个机制，使得读取者**永远不会被阻塞**（Zero Blocking），且总是读到一致的（虽然可能是旧的）数据。
**提示**：结合 RCU (Read-Copy-Update) 和 FRP 的 Signal 概念。

<details>
<summary>参答案</summary>

这是经典的 RCU 场景在 FRP 中的实现：

1.  **数据结构**：路由表是**不可变**的（例如 Immutable Map）。
2.  **Signal**：全局持有一个 `Atomic<Arc<RoutingTable>>`，这是 `Signal` 的当前值。
3.  **读路径**：
    *   Reader 只是加载这个 Atomic 指针，增加引用计数（Clone Arc）。
    *   然后在一个只读的上下文中查询。
    *   查询结束，引用计数减少。
    *   **全过程无锁，无阻塞，无等待**。
4.  **写路径**：
    *   Update Stream 收到更新请求。
    *   Processor 读取当前表，**深拷贝**（或利用结构共享创建新树），应用修改。
    *   原子地将全局 Atomic 指针指向新表。
5.  **资源回收**：旧表不会立即释放。它会等待所有持旧引用的 Reader 完成（引用计数归零）后，自动被 Drop。这利用了语言层面的 RAII 或 GC 机制。

</details>

#### 练习 9.6：分布式事务（两阶段提交）的流化
**场景**文件系统事务。需要同时更新数据块位图（Bitmap）和 Inode 表。两个都成功才算成功，否则回滚。
**问题**：如何用流算子 `zip` 或 `combineLatest` 来实现这个“全有或全无”的逻辑？
**提示**：将操作分为 `PreCommit` 和 `Commit` 两个阶段流。

<details>
<summary>参考答案</summary>

1.  **Phase 1 (Prepare)**:
    发出 `BitmapPrepareStream` 和 `InodePrepareStream`。它们返回 `Result<Token, Error>`。
2.  **Coordination**:
    ```typescript
    CombinedStream = Stream.zip(BitmapResult, InodeResult);
    
    CombinedStream.subscribe(([res1, res2]) => {
        if (res1.isOk() && res2.isOk()) {
            // Phase 2: Commit
            BitmapCommitStream.emit(res1.token);
            InodeCommitStream.emit(res2.token);
        } else {
            // Rollback
            if (res1.isOk()) BitmapRollbackStream.emit(res1.token);
            if (res2.isOk()) InodeRollbackStream.emit(res2.token);
            // Report Error
        }
    });
    ```
3.  **关键点**：`zip` 算子充当了同步屏障（Barrier），它等待所有参与者都给出了第一阶段的答复，才决定下一步行动。

</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 陷阱：在 Map/Filter 中执行副作用
**错误**：
```javascript
eventStream.map(msg => {
    write_to_register(msg); // 错误！这是一个副作用
    return msg;
})
```
**后果**：
1.  **不仅是阻塞**：如果这个流被多个订阅者订阅（Multicast），副作用可能会执行多次！
2.  **难以测试**：测试时无法把硬件操作 mock 掉。
**修正**：`map` 只能做纯数据变换。副作用必须推迟到最终的 `subscribe` 处，或封装在专门的 `Effect Operator` 中（如 `doOnNext` 或 `flatMap` 到一个 IO Task）。

### 5.2 陷阱：死锁的变形——流循环依赖 (Stream Cycles)
**错误**：流 A 的输出触发流 B，流 B 的输出又触发流 A。
**后果**：
1.  **无限递归**：栈溢出（Stack Overflow）
2.  **活锁（Livelock）**：CPU 100%，系统无响应。
**修正**：
*   **使用 `observeOn(Scheduler)`**：在回环路径上强制插入一个异步调度点（打破同步递归栈）。
*   **设计原则**：严格分层。上层可以驱动下层，下层通过独立事件通知上层，但尽量避免紧密的同步回环。

### 5.3 陷阱：未处理的背压 (Unbounded Buffering)
**错误**：消费者处理慢，生产者狂发事件，中间算子（如 `map` 或 `merge`）内部的缓冲区无限增长。
**后果**：内核 Panic（OOM）。在 OS 开发中，**永远不要使用无界队列**。
**修正**：
*   显式使用背压算子。
*   配置 `OnOverflow` 策略：Drop Oldest（丢弃旧包，如视频流）、Drop Newest（丢弃新包，如日志）、Error（报错，如系统调用）。

### 5.4 陷阱：事件风暴 (Glitch) 与中间状态
**错误**：菱形依赖。A 派生出 B 和 C，D 依赖 B 和 C。当 A 变化时，D 可能会收到两次更新（一次来 B 的路径，一次来自 C 的路径），且中间可能出现不一致的临时状态。
**后果**：状态瞬间闪烁，导致错误的逻辑判断（例如权限检查瞬间失效）。
**修正**：使用支持 **Glitch Freedom** 的 FRP 库（如利用拓扑排序传播更新），或者使用 `zip` 等待所有依赖都更新完毕后再触发 D。
