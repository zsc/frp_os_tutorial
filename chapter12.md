# 第 12 章：文件系统：把“变化”当作数据源

## 1. 开篇段落
### 1.1 静态仓库的幻觉
在传统操作系统教材中，文件系统（File System, FS）通常被描绘成一个静态的、被动的“仓库”。它的工作模式是典型的“请求-响应”：
- 应用程序说：“给我 `/var/log/syslog` 的最后 1KB。”
- 内核说：“好的，这是数据。”（复制内存，返回）

这种模型在几十年前是足够的。但在现代计算环境中，我们越来越关注**变化**：
- 开发工具需要监听源码变化以触发热重载。
- 数据库需要原子性地追加日志（WAL）。
- 日志收集器需要实时抓取新行（`tail -f`）。
- 桌面 UI 需要实时刷新下载文件夹的内容。

为了实现这些需求，传统 OS 被迫打上各种补丁：`inotify`、`kqueue`、`FSEvents`。这些机制往往是“事后诸葛亮”——它们是建立在静态文件系统旁边的独立通知通道，不仅难以保证事件不丢失，还经常与文件系统自身的状态产生竞态条件（Race Condition）。

### 1.2 本章目标：原生反应式文件系统
本章将颠覆上述模型。我们将利用 FRP 重构文件系统，将其从“静态数据的集合”转变为“**持久化的事件流与状态信号**”。
- **文件**不再是磁盘上的字节序列，而是随时间推移不断叠加修改事件的 `Behavior<ByteString>`。
- **读取**不再是一次性的拷贝，而是对当前状态的**采样（Sampling）**或对未来更新的**订阅（Subscription）**。
- **一致性**不再依赖复杂的读写锁（RW-Lock），而是依赖**事件流的序列化（Stream Serialization）**。

---

## 2. 核心概念与架构论述

### 2.1 重新定义实体：从 Inode 到 Signal

在 FRP 视角下，文件系统的一切都是流（Stream）或信号（Signal）。我们必须区分“状态（State）”和“事件（Event）”。

#### 2.1.1 文件的双重性
一个文件在内核中表现为两个核心对象：
1.  **CommandStream (Input Event)**: 这是一个只写的流，接收如 `Write(offset, data)`, `Truncate(len)`, `Chmod(mode)` 等修改意图。它是离散的。
2.  **FileBehavior (Output Signal)**: 这是由 CommandStream 通过“折叠（Fold）”算子计算出的当前状态。它是连续的。

> **Rule-of-Thumb 12.1：读是采样，写是追加**
> 不要把“写文件”看作是修改磁盘上的某个位置。要把“写”看作是向文件的**历史日志**中追加一条记录。
> “读文件”只是计算这本日志在当前时刻的投影（Projection）。

#### 2.1.2 目录即映射信号
目录（Directory）是一个 `Signal<Map<Filename, InodeID>>`。
- `mkdir` 或 `touch` 操作是向目录流发送 `EntryAdded` 事件。
- `rm` 是发送 `EntryRemoved` 事件。
- 目录的当前内容（`ls` 的结果）是这些事件累积后的 `Map` 视图。

### 2.2 架构蓝图：基于事件溯源（Event Sourcing）的 VFS

反应式 VFS 的核心不再是锁，而是**管线（Pipeline）**。

```ascii
[用户态进程 A]          [用户态进程 B]
      | (Write "ABC")         | (Read)
      v                       v
+-------------------------------------------------------+
|  FS Gatekeeper (鉴权与路由层)                          |
|  - 验证 Capability / ACL (Reactive Security)          |
+-------------------------------------------------------+
      | (Validated Event)     | (Subscription Request)
      v                       |
[Inode Command Stream]        |
(这是一个 MPSC 队列，天然序列化) |
      |                       |
      +-----> [Journal Stream] --------> [Persistent Effect] -> (NVMe/SSD)
      |         (预写日志，用于Crash Recovery)
      |                       |
      v                       |
[State Projection Logic] <----+
(状态投影逻辑: Apply Event)
      |
      v
[Page Cache Signal]  (内存中的热点状态)
      |
      +------> [Derived Stream: Watchers] -> (inotify 订阅者)
      |
      +------> [Reader Snapshot] -> (返回给进程 B 的数据)
```

### 2.3 无锁一致性：流的序列化魔力

在传统内核中，为了防止一个进程在写文件的同时另一个进程在读（导致读到一半旧一半新），我们需要 Inode 互斥锁。
在 FRP 内核中：
1.  **写的原子性**：所有针对同一个 Inode 的写操作，都会进入该 Inode 的唯一 `CommandStream`。流本身的 FIFO 特性保证了写操作的**串行化**。我们不需要锁，因为我们在单线程（或单个 Actor）的流处理器中按顺序处理事件。
2.  **读的快照隔离**：当读请求到来时，它订阅的是 `PageCacheSignal` 在那一瞬间的**不可变快照（Immutable Snapshot）**。即使后续有新的写事件进入流，也不会影响已经发出的快照。这实现了类似 MVCC（多版本并发控制）的效果，但在内存层面非常轻量。

### 2.4 路径解析：动态依赖图

路径解析（如打开 `/home/user/docs/file.txt`）在传统 VFS 中是一次性的树遍历。在 FRP 中，它建立了一个**动态依赖链**。

- 句柄（File Handle）不仅仅指向最终的 Inode，它实际上隐式订阅了路径上所有目录节点的“存活状态”。
- 如果 `/home/user` 被重命名为 `/home/user_backup`，上游目录流发出 `EntryChanged` 事件。
- 这个变化会沿着依赖图向下传播，导致所有指向 `/home/user/...` 下文件的句柄收到 `PathInvalidated` 或 `PathUpdated` 信号。
- **收益**：这使得实现“文件移动后，打开的窗口自动更新路径”或“删除父目录时自动关闭子文件句柄”变得由系统底层保证，而非应用层逻辑。

### 2.5 缓存策略：作为反馈回路的 Page Cache

我们在第 8 章讨论了内存压力。在这里，Page Cache 是内存压力的主要**被控对象**。

```ascii
(Disk Blocks) --[Load]--> (Page Cache) --[Serve]--> (Readers)
     ^                        |
     |                        | (Hit/Miss Stats)
     |                        v
[Eviction Policy Operator] <--(Memory Pressure Signal)
```

- **Cache as a Memoized Signal**: Page Cache 本质上是一个 `scan` 算子，它记住了文件内容的最新状态。
- **Backpressure**: 当 `MemoryPressure` 信号升高（红线），Eviction Operator 会向 Page Cache 发送 `Shrink` 指令。Page Cache 响应地丢弃最久未使用的页（将状态重置为 `NotLoaded`）。
- **Reactive Prefetch**: 我们可以创建一个 `AccessPatternStream`，分析读取偏移量的模式。如果检测到顺序读，流变换器会自动发出 `Preload` 事件，提前将磁盘块加载到信号中。

### 2.6 元数据与日志文件系统

传统文件系统（ext4/xfs）通过 Journaling 保证崩溃一致性。在 FRP 架构中，**Journaling 不是为了崩溃恢复而加的补丁，它就是文件系统本身**。

- **Write** = 向 Log 追加 Event。
- **Fsync** = 等待 Log Stream 的 `Persisted` 信号。
- **Crash Recovery** = 系统重启时，重放 Log Stream 来重建内存中的 Inode 状态树。

这种设计让文件系统天然具备了 LFS（Log-structured File System）的特性，极其适合闪存（Flash）存储介质。

---

## 3. 本章小结

本章我们重构了操作系统中最后一块“静态”堡垒——文件系统，将其转化为一个巨大的、持久化的反应式数据库：

1.  **数据即流（Data as Streams）**：文件是时间维度上的字节流，读写操作分别是采样和追加。
2.  **原生通知（Native Notification）**：`inotify` 不再是外挂，任何对文件的读写都天然产生可供订阅的事件流。
3.  **序列化替代锁（Serialization over Locking）**：利用流的 FIFO 特性解决并发写冲突，利用不可变数据结构解决读写冲突。
4.  **动态拓扑（Dynamic Topology）**：路径解析建立的是实时的依赖关系图，能够自动响应目录树的结构变化。

---

## 4. 练习题

### 基础题

#### 练习 12.1：Touch 命令的流式表达
设计一个简单的模型，当用户执行 `touch file.txt` 时，系统中发生了什么？请描述输入流（Input Stream）、中间变换（Transformation）和最终产生的状态变更（State Change）。假设文件已存在。

<details>
<summary><strong>参考答案与提示</strong></summary>

*   **提示**：`touch` 本质上是一个更新元数据（Metadata）的事件，它不改变文件内容。
*   **答案**：
    1.  **输入流**：用户 Shell 发送 `UpdateMetaEvent(path="file.txt", atime=Now, mtime=Now)` 进入 VFS。
    2.  **变换 (Transformation)**：
        *   **Path Resolver**: 将 `file.txt` 转换为 `InodeID(1024)`。
        *   **Router**: 将事件路由到 `Inode(1024).CommandStream`。
    3.  **状态变更 (State Change)**：
        *   Inode 的状态折叠器（State Folder）接收事件。
        *   更新内存中 Inode 结构体的 `mtime/atime` 字段。
        *   该 Inode 的 `MetadataSignal` 发生变化。
        *   任何订阅了该文件属性的 UI（如文件管理器）收到推送，刷新显示时间。
    4.  **副作用**：事件被并行写入 `JournalStream` 确保持久化。

</details>

#### 练习 12.2：实现 `cat` 与 `tail -f` 的统一接口
在传统 OS 中，`cat` 读取到 EOF 就退出，`tail -f` 读取到 EOF 会阻塞等待。请用 FRP 的 **Stream** 语义，设计一个统一的 `ReadFile` 接口来同时支持这两种模式。

<details>
<summary><strong>参考答案与提示</strong></summary>

*   **提示**：区别在于流何时发送“完成（Completion）”信号。
*   **答案**：
    *   **接口设计**：`open_stream(inode_id, start_offset) -> Stream<DataChunk>`
    *   **`cat` 的实现 (Finite Stream)**：
        *   调用 `open_stream`。
        *   当读取到当前文件末尾（EOF）时，文件系统源发出 `Complete` 件。
        *   流正常终止，`cat` 进程退出。
    *   **`tail -f` 的实现 (Infinite Stream)**：
        *   调用 `open_stream`，但带有一个标志 `follow=true`（或者使用操作符 `concat(file_content, file_updates)`）。
        *   当读取到当前 EOF 时，流**不发送** `Complete`。
        *   流进入 `Idle` 状态。
        *   一旦有新的 `AppendEvent` 进入 Inode，数据被推送到该流中。
        *   除非用户按 Ctrl-C（取消订阅），否则流永远不会结束。

</details>

#### 练习 12.3：动态权限变更的传播
假设一个文件的权限从 `0644` (rw-r--r--) 变为 `0600` (rw-------)。此时，另一个非拥有者进程已经打开了该文件并持有一个 `Handle`。在 FRP 模型中，如何确保该进程的下一次读取操作被拒绝？

<details>
<summary><strong>参考答案与提示</strong></summary>

*   **提示**：`Handle` 不应是静态指针，它应该持有对 `PermissionSignal` 的引用。这被称为 "Revocation"（撤销）。
*   **答案**：
    *   **Handle 的结构**：`FileHandle` 内部持有一个 `PermissionSignal` 的订阅，以及当前的 `ReaderIdentity`。
    *   **鉴权算子**：在 `read()` 操作的数据流管道中，插入一个 `gate` 算子：
        `stream.gate(PermissionSignal.map(|p| p.allows(user)))`
    *   **流程**：
        1.  管理员执行 `chmod`，`Inode` 的 `PermissionSignal` 更新为 `0600`。
        2.  `gate` 算子检测到信号变化，重新计算 `allows(user)`，结果为 `False`。
        3.  `gate` 关闭阀门，不仅阻止后续数据通过，还可以主动向 `ReadStream` 发送一个 `AccessRevokedError` 终止流。
    *   **结果**：进程下次尝试从该流 `pull` 数据时，会立即收到错误，即使它之前已经打开了文件。

</details>

---

### 挑战题

#### 练习 12.4：原子重命名（Atomic Rename）的流处理
在 POSIX 中，`rename(A, B)` 必须是原子的。如果 B 存在，它会被原子替换。这涉及两个目录（源目录和目标目录）的状态变更。如果每个目录都有自己的 Command Stream，如何保证跨流的原子性？

<details>
<summary><strong>参考答案与提示</strong></summary>

*   **提示**：这涉及到分布式事务的微观版本。你需要一个“全局序”或“协调者”。
*   **答案**：
    *   **方案：全局拓扑流 (Global Topology Stream)**
    *   为了简化一致性模型，所有涉及目录树结构变更（Rename, Link, Unlink, Mkdir, Rmdir）的操作，不直接发给单个目录的流，而是先发给一个**全局序列化器**（或分区的序列化器）。
    *   **步骤**：
        1.  `Rename(A, B)` 事件进入 `GlobalTopologyStream`。
        2.  该流为事件分配一个全局逻辑时间戳 `T`。
        3.  事件被**分发（Fan-out）**到源目录 A 的流和目标目录 B 的流。
        4.  **原子性保证**：由于所有观察者（如文件系统快照逻辑）都遵循时间戳 `T`。系统状态在 `T-1` 时 A 存在 B 不存在（或旧 B），在 `T` 时 A 消失 B 出现（或新 B）。不存在中间状态。
    *   在实现层面，这通常意味着目录项的锁被“流的定序”所取代。

</details>

#### 练习 12.5：基于流的写时复制（COW）快照
设计一个机制，允许用户瞬间对整个文件系统创建一个“快照”。该快照在之后的时间里是只读的，且不占用额外空间（直到原始数据被修改）。要求使用 FRP 的 **Signal Graph** 结构来描述。

<details>
<summary><strong>参考答案与提示</strong></summary>

*   **提示**：快照本质上是一个分叉（Fork）的流，它忽略之后所有的 Update 事件。
*   **答案**：
    *   **模型**：文件系统的当前状态 `CurrentFS` 定义为 `InitialState + scan(EventStream)`。
    *   **创建快照**：
        1.  用户触发 `Snapshot` 指令，系统捕获当前 EventStream 的序列号（Sequence Number），记为 `N`。
        2.  创建一个新的虚拟信号 `SnapshotFS`。
        3.  `SnapshotFS` 的定义逻辑上等于：`EventStream.takeUntil(seq > N).fold(InitialState)`。
    *   **实现优化**：
        *   我们当然不会重放历史。实际中，`CurrentFS` 是由持久化数据结构（如 Merkle Tree 或 B-Tree）支撑的。
        *   `Snapshot` 仅仅是持有了该树在时刻 `N` 的根节点引用（Root Reference）。
        *   由于数据结构是不可变（Immutable）的，新的写入会创建新节点，而老节点（被快照引用的）保持不变。这天然实现了 COW。
    *   **FRP 语义**：快照就是一个被 `filter` 截断了未来输入的流。

</details>

#### 练习 12.6：死锁与环形符号链接
在设计反应式文件系统时，符号链接（Symlink）可能导致无限递归的流解析（例如 A 指向 B，B 指向 A）。设计一个 **Operator** 或 **Effect** 策略来检测并中断这种环形依赖。

<details>
<summary><strong>参考答案与提示</strong></summary>

*   **提示**：在解析路径流时，需要携带上下文（Context），不能是无状态的。
*   **答案**：
    *   **上下文传播**：`PathResolutionStream` 中的每个事件不仅包含路径字符串，还携带一个元数据包 `Context { visited_inodes: Set<ID>, hop_count: Int }`。
    *   **算子逻辑 (The Loop Detector)**：
        ```rust
        // 伪代码算子
        stream.flatMap(|event| {
            if event.hop_count > MAX_SYMLINKS {
                return Stream::error(ELOOP); // 检测到过深
            }
            if event.visited_inodes.contains(current_inode) {
                return Stream::error(ELOOP); // 检测到环
            }
            
            if current_inode.is_symlink() {
                let target = current_inode.read_link();
                let new_ctx = event.ctx.add(current_inode).inc_hop();
                return resolve_path(target, new_ctx); // 递归解析，携带新上下文
            }
            return Stream::emit(current_inode);
        })
        ```
    *   **关键点**：将递归解析转化为平坦的事件循环，利用带状态的 `flatMap` 切断过长的链。

</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 事件粒度过细 (Event Granularity)
*   **陷阱**：将文件的**每个字节**修改都作为一个独立的事件发送。例如，用户调用 `write(1MB buffer)`，如果系统内部将其拆分为 100 万个 `ByteChanged` 事件。
*   **后果**：系统吞吐量极低，事件总线过载，垃圾回收（GC）压力剧增。
*   **调试技巧**：使用 `Trace` 工具观察事件频率。
*   **对策**：
    1.  **Chunking**：使用 `Page` (4KB) 或 `Block` 作为最小事件负载单位。
    2.  **Debounce/Buffer**：引入缓冲算子，将短时间内的多次微小写入（如逐字节写入日志）合并为一个 `BlockUpdate` 事件后再推送到持久化流。

### 5.2 反馈回路震荡 (Feedback Loops)
*   **陷阱**：某个监控程序（Watcher）监目录 `/tmp` 的变化，每当检测到文件变化时，它写入一行日志到 `/tmp/watch.log`。
*   **后果**：文件变化 -> 触发监控 -> 写入日志 -> 触发文件变化（日志变了）-> ... 无限递归，瞬间填满磁盘或耗尽 CPU。
*   **调试技巧**：如果 CPU 占用率 100% 且磁盘 IO 飙升，检查是否有递归订阅。
*   **对策**：
    1.  **递归深度限制**：事件处理链限制最大级联深度。
    2.  **源过滤 (Source Filtering)**：监控程序在订阅时应明确排除自身产生的事件，例如 `stream.filter(|evt| evt.process_id != self.pid)`。

### 5.3 内存中的元数据膨胀 (Metadata Bloat)
*   **陷阱**：为了实现快速反应，将所有磁盘上的 Inode 都加载为内存中的活跃 Signal 对象。
*   **后果**：内存耗尽（OOM）。文件系统通常包含数百万个文件，远超内存容量。
*   **对策**：**Cold Signal (冷信号)** 与 **Lazy Loading**。
    - 只有当有活跃的订阅者（如打的文件句柄、正在运行的 `ls`）时，Inode Signal 才是 Hot 的。
    - 一旦订阅者归零（RefCount == 0），Signal 应被释放（Dispose），其状态退化回磁盘上的被动数据。这被称为 "Reactive Activation"。

### 5.4 忽视副作用的顺序 (Async Effect Ordering)
*   **陷阱**：在流处理链中，假设 `write_to_disk` 是同步的。
    ```rust
    stream.map(|data| write_to_disk(data)) // 返回 Future
          .map(|_| notify_user("Saved"))   // 立即执行，不等 Future 完成
    ```
*   **后果**：用户收到“保存成功”通知，拔掉电源，结果数据还没落盘，导致数据丢失。
*   **对策**：
    - 所有的磁盘 I/O 必须显式建模为返回 `Future/Promise` 的 Effect。
    - 必须使用 `flatMap` (在某些语言中叫 `then` 或 `chain`) 来确保前一个写操作（Effect）完全完成（Resolved）后，才发出下一个事件。
    - 只有在收到 `JournalPersisted` 信号后，才能向用户态返回 `write` 系统调用的成功状态。
