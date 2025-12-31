# 第 11 章：系统调用与通用 I/O：统一异步接口

## 1. 开篇段落

在经典的 Unix 哲学中，“一切皆文件”是一个伟大的抽象，但其背后的 API 设计（`read/write/ioctl`）却深深植根于 70 年代的同步编程模型。当用户进程发起一个 `read` 系统调用时，本质上是在说：“我暂停运行，CPU 交给你，直到数据准备好再叫醒我。”这种模型在处理成千上万个并发连接时，会导致线程爆炸和上下文切换风暴。

FRP 操作系统要求我们重新审视这一边界。在我们的设计中，**系统调用不是“函数调用”，而是“消息交换”**。用户态与内核态之间不再通过栈来同步，而是通过两个永不阻塞的流进行通信一个向下的 `Request Stream`（意图流）和一个向上的 `Completion Stream`（结果流）。

**本章学习目标**：
1.  **思维转换**：从“发起调用等待结果”转变为“提交意图订阅结果”。
2.  **模型重构**：深入理解并实现基于 Completion（完成通知）的 I/O 模型，对比 Readiness（就绪通知）模型的优劣。
3.  **内存安全**：掌握在异步环境中，跨越特权级边界的缓冲区生命周期管理（Ownership Transfer & Pinning）。
4.  **接口设计**：构建一套通用的、支持背压（Backpressure）和取消（Cancellation）的 I/O 算子库。

---

## 2. 文字论述

### 2.1 系统调用即“副作用流” (Syscall as Effect Stream)

在 FRP 架构中，内核被视为一个巨大的、管理硬件副作用（Side Effects）的“算子”。用户程序不直接操作硬件，而是产生一系列的“副作用描述符”。

#### 传统 vs FRP 交互图

**A. 传统同步模型**
```text
User Thread      Kernel Mode      Hardware
     |                |              |
     |--- read() ---->|              |
     | (Blocked)      |--- CMD ----->|
     |                | (Waiting)    | <--- Seek/DMA
     |                |<-- IRQ ------|
     |<-- return -----|              |
     | (Resumed)      |              |
     v                v              v
```

**B. FRP 异步消息模型**
```text
User Stream Logic    Syscall Bus (Ring)      Kernel Reactor
     |                       |                     |
     |-- emit(ReadReq) ----->| [Req Queue]         |
     | (Continue work)       |-------------------->| Process Req
     |                       |                     | Issue DMA -> Hardware
     |                       |                     | <--- IRQ (Data Ready)
     |<-- emit(ReadDone) ----| [Compl Queue] <-----| Wrap as Event
     |                       |                     |
     v                       v                     v
```

**Rule of Thumb**：
> 只要一个操作可能导致 CPU 让出（Yield）或等待外部事件，它在 FRP OS 中就必须被建模为一个**流（Stream）**，绝不能是一个阻塞函数。

### 2.2 为什么选择 Completion 模型？

在异步 I/O 的设计历史中，主要有两派观点：

1.  **Readiness (e.g., `select`, `epoll`, `kqueue`)**
    *   内核通知：“你可以读了”。
    *   用户行为：收到通知 -> 发起 `read` -> 真正的数据拷贝发生。
    *   **缺点**：即使收到通知，`read` 依然需要执行一次系统调用，且数据拷贝发生在用户线程的时间片内，实际上并不是纯粹的异步。

2.  **Completion (e.g., Windows IOCP, Linux `io_uring`)**
    *   用户行为：发起 `read` 请求，提供缓冲区。
    *   内核通知：“读完了，数据已经在你的缓冲区里了”。
    *   **优点**：真正实现了 computation 和 data movement 的重叠。

**FRP 的选择**：
FRP 天生契合 **Completion 模型**。因为 `Observable` 或 `Stream` 推送给订阅者的是“值”（数据本身），而不是“获取值的能力”。
*   `Readiness` 对应的流：`Stream<CanReadEvent>` -> 用户还需要调用 `read()`。
*   `Completion` 对应的流：`Stream<Buffer>` -> 数据直接到达，无需额外动作。

### 2.3 缓冲区管理的挑战：生命周期与所有权

这是实现异步 I/O 最棘手的部分。当你调用 `socket.read(buf)` 后，控制权立即返回。在内核完成填充之前，如果用户态代码释放了 `buf` 或者修改了 `buf`，会导致严重的内存破坏或安全漏洞。

**解决方案：所有权转移（Ownership Transfer）**

我们借鉴 Rust 的所有权语义，强制在类型系统中体现控制权的移交。

1.  **提交阶段**：用户构造请求时，必须将 Buffer 的所有权“Move”给内核请求对象。用户变量不再持有该 Buffer 的引用。
2.  **执行阶段**：内核锁定（Pin）该物理页，执行 DMA。此时用户态无法访问该内存（甚至可以通过 MMU 临时取消映射来强制行，但这开销较大，通常依靠约定）。
3.  **完成阶段**：内核通过 `CompletionEvent` 将 Buffer 的所有权“Move”回给用户。

**ASCII 示意：Buffer 的流浪之旅**

```text
[User Space]                [Kernel Space]
    |
    O (Buffer created)
    |
    +--- Move into Request ----> +
    :                            | (User cannot access)
    :                            | DMA writes to Buffer
    :                            |
    <--- Move back in Result ----+
    |
    O (Buffer populated)
    |
    X (Process & Drop)
```

### 2.4 通用 I/O 接口定义

我们可以将所有 I/O 设备（Socket, File, Pipe, Serial）抽象为统一的端点（Endpoint）。

**核心接口定义（概念性）**：

```typescript
interface AsyncEndpoint {
    // 读取流：产生数据块
    // Demand 驱动：下游请求多少，内核读多少
    source(): Stream<IOBuffer>;

    // 写入流：接收数据块并写入设备
    // 返回写入结果（如实际写入字节数
    sink(inputStream: Stream<IOBuffer>): Stream<WriteResult>;
}
```

**关键算子设计**：

1.  **`read(size_hint)`**：基础读取算子。
2.  **`readExactly(n)`**：组合算子，内部累积 Buffer 直到满足 n 字节。
3.  **`lines()`**：文本流算子，自动寻找换行符并分割 Buffer。
4.  **`writeAll(data)`**：保证数据全部写入，处理“部分写入”的情况。

### 2.5 背压（Backpressure）的跨界传递

如果没有背压，一个快速的网络连接可能会瞬间耗尽系统的物理内存。FRP OS 的背压必须是**端到端（End-to-End）**的。

*   **用户态**：使用 Reactive Streams 协议（如 `request(n)`）。
*   **边界**：当用户流的 `Subscription` 请求 n 个数据项时，这个整数 n 会被转换为系统调用参数，增加内核侧该文件描述符的“配额（Credit）”。
*   **内核态**：内核只有在 Credit > 0 时，才向网卡驱动投递 Receive Descriptor。
*   **硬件态**：如果内核不投递描符，网卡内部队列变满，硬件发出 Ethernet Pause 帧或丢包（触发 TCP 拥塞控制）。

这样，用户处理得慢，网线上的包就会变慢。

### 2.6 复杂场景：取消与超时

在同步 I/O 中，中断一个卡住的 `read` 是很困难的（往往依赖信号 `SIGALRM`）。在 FRP 中，**取消是第一公民**。

**取消机制**：
1.  用户流执行 `unsubscribe()`（可能由 `takeUntil` 或 `timeout` 算子触发）。
2.  运行时向内核环形队列发送 `OP_CANCEL(req_id)`。
3.  **Best Effort**：
    *   如果 DMA 还没开始：内核从队列移除请求，立即返回 `CANCELLED`。
    *   如果 DMA 正在进行：内核标记该请求为“孤儿”。DMA 完成后，内核不产生 Completion Event，而是静默回收 Buffer。

---

## 3. 本章小结

*   **交互范式**：系统调用不再是函数调用，而是基于环形队列的异步消息传递（Request/Response Stream）。
*   **I/O 模型**：采用 **Completion 模型**，数据由内核搬运完成后再通知，最大化 CPU 与 I/O 的重叠。
*   **内存安全**：必须建立严格的 **Buffer 所有权转移机制**，防止异步竞态条件下的内存破坏。
*   **流量控制**：背压信号必须穿透用户态与内核态的边界，直接控制驱动层的读取速率。
*   **取消语义**：取消是异步流的标准操作，内核必须支持对已提交请求的撤回或标记废弃。

---

## 4. 练习题

### 基础题

#### 练习 11.1：Hello World File Read
编写一个伪代码流程，展示如何打开一个文件 `test.txt`，读取前 1024 字节，然后关闭文件。必须使用流式操作符，不能出现阻塞代码。

<details>
<summary>参考答案</summary>

```typescript
// 假设 open/read/close 都是返回 Stream 的纯函数

// 1. 打开文件流
const fileStream = fs.open("test.txt", O_RDONLY);

// 2. 变换流：打开 -> 读取 -> 关闭
fileStream.flatMap(fd => {
    // 创建一个 1024 字节的 buffer (所有权转移给核)
    const buf = Buffer.alloc(1024);
    
    return fs.read(fd, buf)
        .take(1) // 只读一次
        .map(result => {
             console.log("Read bytes:", result.bytes_read);
             return result.buffer; // 拿回 buffer 所有权
        })
        .finalize(() => fs.close(fd).subscribe()); // 流结束时自动关闭 fd
}).subscribe(
    data => console.log("Data:", data),
    err => console.error("Error:", err)
);
```
</details>

#### 练习 11.2：实现 `readExactly` 算子
系统调用 `read` 可能返回少于请求字节数的数据（Short Read）。请用基础的 `read` 流组合出一个 `readExactly(n)` 算子，保证返回 n 字节，否则报错。

<details>
<summary>提示与答案</summary>

**提示**：你需要使用 `scan`（累加状态）或者递归地调用 `read`。

**参考答案**：
```typescript
function readExactly(fd: FileDesc, n: number): Stream<Buffer> {
    return Stream.create(observer => {
        let buffer = Buffer.alloc(n);
        let offset = 0;

        function loop() {
            // 计算剩余需要读取的量
            let slice = buffer.slice(offset, n); 
            // 发起读取请求
            fs.read(fd, slice).subscribe({
                next: (res) => {
                    if (res.bytes_read === 0) {
                        observer.error(new Error("EOF before filling buffer"));
                        return;
                    }
                    offset += res.bytes_read;
                    if (offset < n) {
                        loop(); // 递归继续读
                    } else {
                        observer.next(buffer); // 完成
                        observer.complete();
                    }
                },
                error: (err) => observer.error(err)
            });
        }
        loop();
    });
}
```
</details>

#### 练习 11.3：超时控制
设计一个逻辑，从网络 Socket 读取数据。如果 5秒内没有任何数据到达，抛出 TimeoutError 并取消底层的 Socket 取请求。

<details>
<summary>参考答案</summary>

```typescript
const socketSrc = net.connect("example.com:80");

socketSrc.flatMap(socket => {
    // timeout(5000) 算子：如果源流在 5s 内没有 emit，则发出 error
    // 当发出 error 时，整个流链条断裂，触发 unsubscribe
    // unsubscribe 会向内核发送 CancelOp
    return socket.readStream().timeout(5000);
}).subscribe({
    next: packet => process(packet),
    error: err => console.log("Connection timed out or failed", err)
});
```
</details>

### 挑战题

#### 练习 11.4：零拷贝 Pipe（Splice 语义）
在 Linux 中，`splice` 可以在两个文件描述符之间移动数据而无需拷贝到用户空间。在 FRP OS 中，如何设计一个 `pipeTo` 算子，使得 `sourceStream.pipeTo(destStream)` 能够利用内核的零拷贝特性？

<details>
<summary>参考答案</summary>

**设计思路**：
1. **Handle 传递**：`sourceStream` 不应该发出 `Buffer`（包含数据指针），而应该发出 `KernelBufferHandle`（仅包含内核对象的引用）。
2. **不透明处理**：用户态代码持有 `KernelBufferHandle`，但无法解引用读取其内容（防止缺页或缓存不一致）。
3. **透传**：
   - Source 产生 `Stream<KernelBufferHandle>`。
   - 该流直接连接到 `destStream` 的输入。
   - 运行时识别出数据源和目的地都支持“Handle 模式”。
4. **内核优化**：
   - 运行时不发起 `Read(UserBuf)` + `Write(UserBuf)`。
   - 运行时发起 `SpliceOp(fd_in, fd_out, len)`。
   - 这是一个“元数据流”的操作，数据从未进入用户态内存。

**FRP 签名**：
```typescript
// 特殊优化路径
if (source instanceof KernelSource && dest instanceof KernelSink) {
    return Kernel.splice(source.fd, dest.fd);
} else {
    // 降级回普通拷贝模式
    return source.map(buf => dest.write(buf));
}
```
</details>

#### 练习 11.5：I/O 优先级的 FRP 表达
假设我们有 3 个任务流：`Critical`（实时信号处理），`Interactive`（UI 响应），`Background`（日志压缩）。它们都需要写入同一个磁盘。设计一个调度算子，确保高优先级流总是优先获得磁盘 I/O 槽位。

<details>
<summary>参考答案</summary>

你需要实现一个 **PriorityMerge** 算子。

**逻辑**：
1. **输入**：接受多个流，每个流附带一个优先级权重。
2. **内部状态**：维护多个等待队列（HighQ, MidQ, LowQ）和一个“正在进行的请求数”计数器（用于背压）。
3. **调度循环**：
   - 当 `DiskReady` 信号到达（表示可以发送下一个写请求）：
   - 优先检查 HighQ。如果有，出队发送。
   - 若 HighQ 空，检查 MidQ。
   - 若都空，检查 LowQ。
4. **饥饿防止**：给 LowQ 增加“老化”机制，如果等待太久，临时提升优先级。

**代码形态**：
```typescript
const diskWriter = Stream.priorityMerge(
    { stream: criticalStream, priority: 100 },
    { stream: uiStream,       priority: 50 },
    { stream: logStream,      priority: 10 }
).bufferedThrottle(diskConcurrencyLimit);
```
</details>

#### 练习 11.6：多路复用的 Scatter/Gather
设计一个系统调用接口，允许用户一次性提交多个非连续的 Buffer 进行写入（Vectored I/O，如 `writev`），并在流中表达其完成状态。如果部分 Buffer 写入失败怎么办？

<details>
<summary>参考答案</summary>

**请求结构**：
`WriteVReq { fds: [fd1, fd2], buffers: [buf1, buf2, buf3] }` (注意：通常 writev 是针对一个 fd 写多个 buf，这里假设是标准的 scatter/gather)。

**流的设计**：
1. **原子性**：通常 `writev` 具有原子性语义。
2. **结果流**：返回 `Stream<WriteResult>`。
3. **部分失败**：
   - 如果是磁盘写满，通常返回“已写入字节数”。
   - 在 FRP 中，这被视为一个 `Success Event`（带 `bytes_written`），但如果 `bytes_written < total_len`，用户态算子需要决定是重试剩余部分还是报错。
   
**复杂场景**：如果是向个 socket 写（Multiplexing）：
- 应该拆分为多个独立的 Request。
- 使用 `Stream.zip(req1, req2, ...)` 等待所有完成。
- 如果其中一个失败，`zip` 会立即抛出错误，触发其他流的取消（Cancellation）。
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 幽灵写入 (The Phantom Write)
*   **现象**：用户复用了 Buffer。比如在循环中：`buf.fill(A); write(buf); buf.fill(B); write(buf);`
*   **后果**：由于 `write` 是异步的，第二次 `fill(B)` 发生时，第一次 `write` 的内核 DMA 可能还没启动。结果文件里记录了两次 `B`，或者 `A` 和 `B` 的混合乱码。
*   **调试**：这在传统同步编程中是合法的，但在 FRP 中是致命的。
*   **防御**：必须每次分配新 Buffer，或者使用“Buffer Pool + 引用计数”，只有当 `write` 完成归还 Buffer 后，该 Buffer 才能回到池中被再次分配。

### 5.2 背压死锁 (Backpressure Deadlock)
*   **现象**：`socket.read().map(process).write(socket)`（Echo Server）。如果 `write` 速度慢于 `read`，写缓冲区满，反压导致 `read` 停止。
*   **陷阱**：如果这是同一个单线程 Event Loop，且 `write` 的完成事件依赖于 Loop 继续转动，而 `read` 的背压逻辑阻塞了 Loop（虽然 FRP 不该阻塞，但错误的实现可能会），就会死锁。
*   **对策**：确保背压逻辑纯粹是“调整 Credit 计数器”，绝不阻塞线程。

### 5.3 错误吞噬 (Swallowing Errors)
*   **现象**：文件读写失败，但 UI 没反应，日志也没报错。
*   **原因**：流的 `subscribe` 没有处理 `error` 回调。在很多 FRP 库中，未捕获的异常会导致流静默终止（Dispose）。
*   **Rule of Thumb**：所有的副作用流订阅（Subscribe）必须包含 `error` 处理逻辑，或者使用全局的 `UncaughtExceptionHandler`。

### 5.4 滥用 `merge` 导致乱序
*   **现象**：向文件写入 "Header", "Body", "Footer"。使用了 `Stream.merge(header$, body$, footer$)`。
*   **后果**：文件内容可能是 "BodyHeaderFooter"。
*   **原因**：`merge` 不保证顺序，它按照事件到达时间交错合并。
*   **对策**：应该使用 `Stream.concat(header$, body$, footer$)`，它会等待前一个流 `complete` 后才订阅下一个流。
