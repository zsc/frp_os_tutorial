# 第 6 章：执行模型：进程/线程/协程的流语义

## 1. 开篇：从“对象”到“事件流”

在 Linux 或 Windows 内核中，进程（Process）和线程（Thread）是巨大的结构体（Blob of State）。当发生系统调用或中断时，内核代码会直接修改这些结构体中的字段（例如 `current->state = TASK_INTERRUPTIBLE`）。这种“原地修改（In-place Mutation）”的设计是并发错误、竞态条件和难以调试的“幽灵状态”的温床。

**本章的核心变革**：
我们不再将执行体视为一个静态的**对象（Object）**，而是将其视为一个**流（Stream）**。
- **静态视角**：线程是一个放在内存里的盒子，我们要不断去修改盒子里面的数据。
- **FRP 视角**：线程是一个函数 $S_{t+1} = f(S_t, Event)$。它是一系列状态随时间展开的序列。

**学习目标**：
1.  理解如何用 `Signal`（连续信号）建模进程的资源视图（内存、权限）。
2.  掌握用 `Stream`（离散事件流）建模线程的生命周期与状态机。
3.  学习用 **Effect System**（副作用系统）替代传统的“阻塞（Blocking）”，在内核中实现原生的协程（Coroutine）语义。
4.  利用 **结构化并发（Structured Concurrency）** 彻底解决僵尸进程和资源泄漏问题。

---

## 2. 核心概念论述

### 2.1 进程：资源视图的连续信号 (Process as a Context Signal)

在 FRP 架构中，进程本身并不执行代码，它是**线程运行的上下文环境（Context）**。这个环境包含页表（VSpace）、文件描述符表（FD Table）、权限凭证（Credentials）等。

在传统内核中，`setuid()` 是一个瞬间动作，修改了当前结构体。
在 FRP 内核中，进程被建模为一个 `Behavior<ProcessContext>` 或 `Signal<ProcessContext>`。这意味着“进程”在任何时间点都有一个确定的值，而且当这个值变化时，会自动推送到所有依赖它的观察者（即运行在其中的线程）。

#### 资源状态模型
```ascii
[ Signal: Process P1 ]
      |
      +--- t0: { uid: 0,    mem_usage: 4MB,  files: [0,1,2] }  <-- 初始状态
      |
      +--- t1: { uid: 1000, mem_usage: 4MB,  files: [0,1,2] }  <-- setuid() 触发更新
      |
      +--- t2: { uid: 1000, mem_usage: 12MB, files: [0,1,2] }  <-- 缺页处理后更新
      |
      v
   (下游的所有线程自动感知到上下文变化)
```

**Rule-of-Thumb 6.1**：**上下文不可变性**。`ProcessContext` 结构体本身应该是不可变的（Immutable）。每次修改（如申请内存），都会生成一个新的 `ProcessContext` 实例并通过信号发布出去。这使得无锁读取（Lock-free Reader）变得微不足道——线程总是持有某一时刻的有效快照。

### 2.2 线程：由事件驱动的状态机流 (Thread as a State Stream)

线程是调度的原子单位。在 FRP 中，线程被建模为一个**状态流（Stream of States）**。

#### 输入与变换
线程的演进由外部事件驱动。我们可以定义线程流的核心公式为：
$$ \text{ThreadStream} = \text{InputEvents} \xrightarrow{\text{scan}} \text{ThreadState} $$

- **InputEvents (输入源)**:
    1.  `Syscall`: 用户态发起的主动请求。
    2.  `Interrupt/Fault`: 硬件产生的被动事件（时钟、缺页）。
    3.  `Wakeup`: 其他流发来的通知（如 I/O 完成）。
- **ThreadState (状态快照)**:
    包含 CPU 寄存器上下文、当前调度状态（Running/Ready/Blocked）、阻塞原因等。

#### 状态流转换图
```ascii
Events:      [Start]      [Syscall:Read]     [DiskIRQ]     [TimeSlice]
                |               |                |              |
                v               v                v              v
Transformation (Pure Function f: (State, Event) -> State)
                |               |                |              |
                v               v                v              v
Stream:      [Ready] ---> [Blocked(IO)] ---> [Ready] ---> [Running] ...
```

这种设计的最大优势是**可回放性**。如果记录了 `InputEvents` 流，我们可以在任何时候重放整个线程的执行历史，复现任何诡异的 Bug。

### 2.3 拒绝阻塞：基于 Effect 的内核协程

**关键原则**：在 Reactive Kernel 中，内核线程**永远不允许阻塞**（Block）。
传统的 `sleep()` 或 `mutex_lock()` 会挂起当前的执行栈，这在基于流的系统中是灾难性的，因为它会阻塞事件传播的管线。

我们使用 **Effect System** 和 **Continuations** 来模拟阻塞行为：

1.  **发起请求**：当线程需要等待（如等待磁盘读取）时，它**不等待**，而是发出一个 `Effect` 对象（例如 `Effect::IoWait(disk_id, sector)`）。
2.  **挂起**：发出 Effect 后，变换函数返回一个新的状态 `ThreadState::Blocked`，并附带这个 Effect。
3.  **调度器接管**：系统的 `GlobalScheduler` 订阅了所有线程流。看到 `Blocked` 状态和 `IoWait` Effect 后，它将该线程移出运行队列，并将一个“唤醒触发器”注册到磁盘驱动的完成流上。
4.  **恢复**：当磁盘驱动发出 `CompletionEvent`，调度器将其注入回该线程的 `InputEvents` 流中。线程的 `scan` 函数收到唤醒事件，将状态变回 `Ready`。

这在本质上将操作系统内核变成了一个**巨大的异步运行时（Async Runtime）**，每个系统调用处理都是一个协程步进。

### 2.4 结构化并发 (Structured Concurrency)

传统 OS 中，父进程创建子进程后，二者除了 PID 关系外往往是松散耦合的。如果父进程崩溃，子进程可能变成孤儿或僵尸。

FRP OS 引入**结构化生命周期**：
- **父子关系即流的嵌套**：子进程流是由父进程流通过 `flatMap` 或类似算子派生出来的。
- **生命周期绑定**：
  - 使用 `takeUntil(parent.terminationSignal)` 算子。
  - 当父流发出终止信号（或发生错误）时，该算子自动切断子流的订阅。
  - 触发子流的 `finalize` 清理逻辑（回收页表、关闭句柄）。

**这意味着**：只要父进程死了，整个进程树（Process Tree）会自动、递归地、确定性地被清理。不存在“忘记 wait 子进程”导致僵尸进程的问题，因为资源回收是流生命周期结束的固有副作用。

### 2.5 统一的信号处理 (Unified Signals)

POSIX 信号（SIGINT, SIGKILL）在传统内核中实现非常丑陋，需要在从内核态返回用户态的边界处进行“劫持”。

在 FRP 中，POSIX 信号只是另一种**输入事件**。
```haskell
-- 伪代码描述
ThreadInput = merge(
    HardwareInterrupts, -- 时钟、缺页
    SyscallEvents,      -- 主动调用
    PosixSignals        -- kill() 发出的信号
)
```
线程的 `scan` 函数处理逻辑如下：
- 如果收到 `SyscallEvent` -> 执行业务逻辑。
- 如果收到 `PosixSignal(SIGKILL)` -> 立即转换状态为 `Terminated`。
- 如果收到 `PosixSignal(SIGSTOP)` -> 转换状态为 `Stopped`。

这种统一消除了“信号处理竞态”的大部分复杂性。

---

## 3. 本章小结

- **进程即信号 (Signal)**：进程是随时间变化的资源上下文（Context）的不可变快照序列。
- **线程即流 (Stream)**：线程是由外部事件（中断、系统调用）驱动的状态机。状态转换是纯函数。
- **Effect 取代阻塞**：内核通过返回 Effect 对象来描述“我想做什么”，而不是直接阻塞去“做这件事”。这是反应式内核高并发的基础。
- **生命周期绑定**：利用流的组合算子（如 `takeUntil`）实现结构化并发，自动管理进程树的资源回收。
- **确定性**：状态 $S_{n+1}$ 仅取决于 $S_n$ 和事件 $E_n$，使得系统天然具备可测试性和可回放性。

---

## 4. 练习题

### 基础题 (熟悉模型)

**练习 6.1：状态机转换逻辑**
设计一个纯函数 `next_state(current: ThreadState, event: InputEvent) -> (ThreadState, Option<Effect>)`。
请处理以下场景：
1. 当前是 `Running`，收到 `TimerTick`（时间片耗尽）。
2. 当前是 `Running`，收到 `Syscall(Sleep, 100ms)`。
3. 当前是 `Blocked(WaitingTimer)`，收到 `TimerExpiry`。
<details>
<summary>点击查看提示</summary>

注意区分状态转换和产生的副作用。Sleep 调用不仅改变状态，还产生一个需要调度器处理的 Effect。
</details>
<details>
<summary>点击查看参考答案</summary>

```rust
// 伪代码逻辑
fn next_state(current, event) {
  match (current.status, event) {
    (Running, TimerTick) => {
      // 被抢占，无副作用，只是放回就绪队列
      (ThreadState { status: Ready, ..current }, None)
    },
    (Running, Syscall(Sleep, duration)) => {
      // 主动阻塞，发出副作用
      let effect = Effect::SetTimer(duration);
      (ThreadState { status: Blocked, ..current }, Some(effect))
    },
    (Blocked(_), TimerExpiry) => {
      // 唤醒，无副作用
      (ThreadState { status: Ready, ..current }, None)
    },
    _ => (current, None) // 忽略无效事件
  }
}
```
</details>

**练习 6.2：Fork 的流式表达**
在 `fork()` 系统调用中，如何表示“一次调用，两次返回”？在流模型中，这意味着一个事件产生了两条独立的后续流。请描述这一过程的数据流向。
<details>
<summary>点击查看提示</summary>

思考流的“分叉（Branching）”。父流产生一个 `Fork` Effect，调度器处理该 Effect 时会发生什么？
</details>
<details>
<summary>点击查看参考答案</summary>

1. **事件触发**：父线程流发出 `Syscall(Fork)` 事件。
2. **状态变换**：父线程流产生 `Effect::CloneProcess`。
3. **调度器介入**：
   - 调度器执行 `CowCopy(ParentContext)` 创建新的子进程上下文信号。
   - 调度器创建一个新的 `ChildThreadStream`，初始状态为父线程当前状态的副本。
   - **关键点**：调度器向父线程流注入 `SyscallRet(ChildPID)` 事件；向子线程流注入 `SyscallRet(0)` 事件。
4. **结果**：原本的一条流在时间轴的这一点变成了两条独立的流，各自处理不同的返回事件。
</details>

**练习 6.3：结构化消亡**
如果一个进程 P 拥有 3 个线程。当主线程调用 `exit()` 时，如何保证其他 2 个线程被正确终止？请使用 FRP 的 `takeUntil` 或 `switchLatest` 语义描述。
<details>
<summary>点击查看提示</summary>

考虑进程对象（Process Signal）是否应该包含一个 `Liveness` 信号。线程流是否应该订阅所属进程的 `Liveness`？
</details>
<details>
<summary>点击查看参考答案</summary>

1. 定义进程信号 `ProcessLiveness = Signal<Alive | Dead>`。
2. 每个线程流 `T` 在创建时，都应用操作符：`T.takeUntil(ProcessLiveness.filter(x => x == Dead))`。
3. 当主线程调用 `exit()`，它触发 `Effect::KillProcess`。
4. 该 Effect 导致 `ProcessLiveness` 信号变为 `Dead`。
5. 所有订阅该信号的线程流瞬间收到通知，触发 `OnComplete` 或 `OnDispose` 清理逻辑，从而终止自身。
</details>

**练习 6.4：用户态栈的切换**
FRP 主要管理内核态状态。当线程从内核“流”回用户态时，需要切换寄存器和栈。这个操作在流模型中处于什么位置？
<details>
<summary>点击查看提示</summary>

这是一个 Effect 吗？还是流的“汇（Sink）”？
</details>
<details>
<summary>点击查看参考答案</summary>

这是一个 **Side Effect**，通常处于流的末端（Sink）。
流的输出是 `ThreadState`。
执行引擎（Executor/Driver）订阅这个流：
- 当收到 `Running` 状态且上下文包含用户态 IP/SP 时，执行引擎执行底层的汇编指令 `iret` 或 `sysret`，真正将 CPU 控制权交给用户代码。
- 当发生中断，CPU 控制权回到内核，产生新的 `Event` 进入流的源头（Source）。
所以，用户态执行是两个内核事件之间的“物理副作用”。
</details>

### 挑战题 (深入思考)

**练习 6.5：解决优先级反转 (Priority Inversion)**
在 FRP 中，线程优先级不再是静态整数，而是一个 `Behavior<Priority>` 信号。
假设线程 A (高优) 等待 线程 B (低优) 持有的锁。请设计一个反应式数据流网络，使得 B 的优先级能自动跟随 A 变化。
<details>
<summary>点击查看提示</summary>

优先级是一个派生信号（Derived Signal）。
`EffectivePriority(B) = max(BasePriority(B), Max(Waiters(B).Priority))`。
你需要构建这个依赖图。
</details>
<details>
<summary>点击查看参考答案</summary>

1. **锁也是信号**：锁对象包含一个 `Waiters` 信号，类型是 `Signal<List<ThreadID>>`。
2. **反向依赖**：系统维护一个全局的依赖图当 A 等待锁 L (持有者 B) 时，在图中建立边 `A -> L -> B`。
3. **聚合算子**：
   线程 B 的优先级信号定义为：
   ```rust
   let inherited_prio = lock_held_by_B.waiters
       .flatMap(waiter_ids => combineLatest(waiter_ids.map(id => get_prio_signal(id))))
       .map(priorities => priorities.max());

   let effective_prio = combineLatest(B.base_prio, inherited_prio, Math::max);
   ```
4. **自动传播**：当 A 的基础优先级提升时，信号沿 `A -> L -> B` 自动传播，B 的 `effective_prio` 立即更新，触发调度器重新排序。无需显式编码复杂的优先级继承算法。
</details>

**练习 6.6：多核亲和性 (CPU Affinity) 的流语义**
在多核系统中，一个线程流可能需要从 Core 1 迁移到 Core 2。如果每个 Core 都有自己的调度流，如何实现这种“跨流”传输？
<details>
<summary>点击查看提示</summary>

这不仅是状态变更，更是“所有权的转移”。
</details>
<details>
<summary>点击查看参考答案</summary>

1. **Core 即流处理器**：每个 CPU Core 运行一个本地的 `SchedulerStream`。
2. **迁移即路由**：
   - 线程 T 在 Core 1 上发出 `Effect::MigrateTo(Core 2)`。
   - Core 1 的调度器处理该 Effect：将线程 T 的状态快照和剩余的事件流**打包**。
   - 将这个包发送到 Core 2 的 `IncomingMigrationQueue`（这也是一个输入流）。
   - Core 1 移除对 T 的订阅。
3. **接收**：Core 2 的调度器从队列中取出 T，将其合并（Merge）到自己的调度池中。
4. **一致性**：必须确保在 Core 1 停止处理和 Core 2 开始处理之间，T 不会丢失任何外部事件（需要暂存或重放机制）。
</details>

**练习 6.7：协程的资源配额 (Quota)**
如何利用 FRP 防止恶意的协程（或线程）通过无限循环耗尽 CPU？注意 FRP 的变换函数通常假设是瞬间完成的。
<details>
<summary>点击查看提示</summary>

在 FRP 中，你不能强行中断一个正在运行的 `map` 函数。必须依靠协作或沙箱。但如果是内核级抢占呢？
</details>
<details>
<summary>点击查看参考答案</summary>

这是一个 FRP 内核的典型 Gotcha。
1. **原则**：内核态的 `scan/map` 函数必须是 O(1) 或极短的。
2. **用户态代码**：运行在用户态的代码不受 FRP 约束，它们消耗时间片。
3. **机制**：
   - 硬件时钟中断产生 `TickEvent`。
   - 该事件进入线程流，`scan` 函数更新 `RemainingSlice` 状态。
   - 如果 `RemainingSlice <= 0`，状态机输出 `Preempted` 状态。
   - 调度器（Sink）看到 `Preempted`，强制保存用户态上下文，切换其他线程。
   - **关键**：我们不中断流的处理逻辑，我们是通过流的逻辑来决定是否中断用户态的执行。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 陷阱：在 Stream 内部修改全局状态
**错误代码**：
```rust
// 绝对禁止！
my_thread_stream.map(|state| {
    global_process_list.count += 1; // 副作用！
    state
})
```
**问题**：FRP 严重依赖函数的纯度（Purity）。如果有隐藏的副作用，并发执行时会导致竞态，且无法回放调试。
**修正**：应该发出一个 `Effect::UpdateProcessCount`，由专门负责全局状态的单一流（Single Writer）来处理。

### 5.2 陷阱：流的“冷”与“热” (Cold vs Hot Observables)
**概念**：
- **Cold**: 只有被订阅时才开始产生数据（如读取文件的流）。
- **Hot**: 无论有无订阅，数据都在产生（如时钟中断、鼠标移动）。
**内核中的问题**：如果你创建了一个代表“重要硬件事件”的流，但暂时没有线程订阅它（例如驱动还未加载），这些事件是丢弃还是缓存？
**修正**：内核中的硬件中断流通常必须是 **Multicast Hot Observables**，并且配合 **ReplaySubject**（缓存最近 N 个事件）或显式的事件队列，以防关键中断丢失。

### 5.3 陷阱：变换算子的递归深度
**问题**：果线程 A 唤醒 B，B 唤醒 C，C 唤醒 A... 如果这在同一个同步的事件传播周期内发生，会导致内核栈溢出。
**修正**：使用 **Trampoline**（蹦床）调度或 `observeOn(Scheduler)`。在内核中，这意味着将唤醒操作放入“待处理队列”，在当前处理循环结束后再处理下一轮，将递归转为迭代。

### 5.4 陷阱：过度细粒度的事件
**问题**：将每一次寄存器修改都建模为事件。
**后果**：性能崩溃。FRP 的开销在于事件分发和对象创建。
**Rule-of-Thumb**：只有“跨越边界”的行为才建模为事件（如系统调用、中断、I/O 完成、状态转换）。线程内部的指令执行仍然是黑盒的。
