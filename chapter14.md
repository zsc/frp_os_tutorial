# 第 14 章：网络栈：从“包处理”到“流处理”

## 1. 开篇：当网络包遇见函数式流

在传统的操作系统内核（如 Linux 或 BSD）中，网络栈通常被实现为一个深度嵌套的回调系统。一个数据包（Packet）的生命周期往往开始于网卡中断，经历驱动程序的 `alloc_skb`，通过软中断（SoftIRQ）上下文中的 Netfilter 钩子，最终在复杂的锁保护下进入 socket 接收队列。

这种“过程式”设计的痛点显而易见：
1.  **控制流碎片化**：状态分散在全局变量、socket 结构体和协议控制块中。
2.  **难以观测**：如果你想知道“为什么这个包被丢弃了？”，通常需要动态追踪（eBPF）或重新编译内核打开调试日志。
3.  **背压（Backpressure）困难**：当用户态处理慢时，如何优雅地通知网卡减少中断频率？传统内核需要复杂的 NAPI 机制和 socket 缓冲限额配合。

本章我们将采用 **Functional Reactive Programming (FRP)** 的视角重构网络栈。在这里：
*   **网络不是数据的“传输”，而是事件的“流动”**。
*   物理网卡是一个产生 `RawPacket` 事件的 **Source（源）**。
*   协议层（Ethernet, IP, TCP）是不可变的 **Operator（算子）** 管线。
*   拥塞控制和流量整形是基于 **Signal（信号）** 的反馈控制回路。

**本章学习目标**：
1.  理解如何将 NIC（网卡）的 Ring Buffer 映射为支持背压的事件流。
2.  掌握利用组合算子（Map/Filter/Merge/GroupBy）构建零拷贝协议解析管线。
3.  学会用 `scan`（累加器）和状态机算子重构 TCP 的复杂生命周期（握手、重传、乱序重组）。
4.  设计一个基于信号的拥塞控制算法，替代传统的 `if-else` 逻辑。

---

## 2. 核心论述

### 2.1 网卡作为流的源头 (NIC as a Stream Source)

在最底层，网卡通过 DMA 将数据包写入内存中的环形缓冲区（RX Ring），并触发中断。在 FRP 内核中，我们不能简单地在中断处理程序中 `emit` 事件，因为这会导致“中断风暴”。我们需要一个混合了 **Push（推）** 和 **Pull（拉）** 的模型。

#### 2.1.1 混合驱动模型 (Hybrid Push-Pull)

我们将网卡抽象为一个 `Stream<Batch<Packet>>`。

1.  **中断作为信号**：中断不再直接处理数据，而是作为一个 `Notification Signal`，告诉调度器“有数据可读”。
2.  **轮询算子**：调度器根据当前系统的负载信号，决定何时从 Ring Buffer 中“拉取”一批数据。

这实际上是 NAPI（New API in Linux）的 FRP 化表达：

```text
硬件层 (HW Layer)
+----------------+      Interrupt       +------------------+
| NIC RX Ring    | -------------------> | Interrupt Stream |
| [P1][P2][P3]...|                      +------------------+
+----------------+                               |
        ^                                        v
        | DMA Write                     [ Operator: SwitchMap ]
        |                               (切换策略：中断驱动 <-> 轮询模式)
+----------------+                               |
| Memory Pool    | <----(Return/Drop)---+ [ Batched Stream ]
+----------------+                      | {P1, P2, P3}
```

#### 2.1.2 资源的生命周期

FRP 强调不可变性（Immutability），但网络包很大，不能随意拷贝。我们定义 `Packet` 为一个持有底层 DMA 内存引用的 **句柄（Handle）**。
*   **创建**：当包进入流时，引用计数 +1。
*   **销毁**：当流处理完成（无论是被用户消费、被防火墙丢弃，还是发送完成），触发 `onDispose` 钩子，引用计数 -1。归零时内存归还给 `Memory Pool`。

---

### 2.2 协议栈即算子管线 (Protocol Stack as Pipeline)

传统协议栈是“洋葱模型”（层层解包）。FRP 协议栈是 **DAG（有向无环图）流水线**。

#### 2.2.1 解析与多路复用

我们将每一层协议处理看作流的一次 `transform`（变换）或 `demultiplex`（分流）。

*   **Ethernet Layer**: `map(parseEthHeader)`。
*   **IP Layer**: `map(parseIPHeader) -> filter(validateChecksum)`.
*   **Routing**: `groupBy(protocol)`。

```text
Stream<RawBuffer>
      |
      v
[Op: Parse Ethernet] -> Stream<EthFrame>
      |
      v
[Op: Parse IP] -> Stream<IPPacket>
      |
      +---- filter(addr != local) ----> [Forwarding Stream]
      |
      v
[Op: GroupBy Protocol]
      |
      +-- Key: UDP --> Stream<UdpPacket>
      |                 |
      |                 +-- groupBy(Port) -> [UDP Socket Streams]
      |
      +-- Key: TCP --> Stream<TcpSegment>
                        |
                        v
                 [ TCP Connection Demultiplexer ]
```

**关键点**：`groupBy` 算子动态地创建新的流。当一个新的五元（SrcIP, DstIP, SrcPort, DstPort, Proto）出现时，系统会自动衍生出一个新的 `Stream<TcpSegment>`，这对应着一个新的连接。

---

### 2.3 TCP：反应式状态机 (Reactive State Machine)

TCP 是网络栈中最复杂的部分，因为它必须处理**状态**（Sequence Number, Window Size, RTT）。在 FRP 中，我们拒绝使用全局变量修改状态，而是使用 **`scan` (累积扫描)** 算子。

#### 2.3.1 连接状态模型

一个 TCP 连接可以被建模为一个函数：
`State_{t+1} = Function(State_t, Event)`

*   **Events**: `IncomingSegment`, `UserWriteData`, `Timeout`。
*   **State**: `CurrentSeq`, `AckNum`, `CongestionWindow`, `ReceiveBuffer`。

```text
                         [ User Write Stream ]
                                  |
                                  v
[ Network Input ] ---> [ Merge Events ] ---> [ Combined Event Stream ]
                                                      |
                                                      v
                                              [ Op: Scan (State Machine) ]
                                              (处理握手、状态迁移、重组)
                                                      |
                                                      v
[ User Read Stream ] <--- [ Split Output ] ---> [ Network Output Stream ]
(Payload Data)                                   (ACKs, Retransmits)
```

#### 2.3.2 乱序重组与 Map 算子

TCP 最大的挑战是乱序到达。在 `scan` 的内部状态中，我们需要维护一个 `PendingMap`。
*   当 `Seq == Expected`：发射数据，更新 `Expected`，检查 Map 中是否有后续数据。
*   当 `Seq > Expected`：存入 `PendingMap`（即所谓的 OOO Queue）。
*   当 `Seq < Expected`：丢弃（重复包），发射重复 ACK（DupAck）。

---

### 2.4 拥塞控制作为反馈回路 (Congestion Control as Feedback Loop)

传统内核中拥塞控制算法（如 Reno, Cubic）往往嵌入在 ACK 处理逻辑中。在 FRP OS 中，我们将拥塞控制分离为一个独立的 **信号处理模块**。

我们可以构建一个信号图（Signal Graph）：
1.  **RTT Signal**: `scan` 输入的 ACK 流，计算平滑往返时间（SRTT）。
2.  **Loss Event Stream**: 当发生超时或 3 次重复 ACK 时产生事件。
3.  **BDP Signal**: 带宽延迟积（Bandwidth-Delay Product）。

**拥塞窗口 (cwnd) 信号**：
```typescript
cwndSignal = merge(ackStream, lossStream).scan(initialCwnd, (w, event) => {
    if (event is Loss) return w * 0.5;      // 乘法减小
    if (event is Ack)  return w + (MSS/w);  // 加法增大 (拥塞避免)
    return w;
});
```
这种设计使得更换拥塞控制算法变得极其简单：只需替换计算 `cwndSignal` 的算子即可（例如换成基于梯度的 BBR 模型）。

---

### 2.5 背压与 Socket 接口的消亡

在 FRP OS 中，没有 `read()` 和 `write()` 系统调用，只有 **流的订阅**。

#### 2.5.1 发送端背压
用户态程序向 `Connection.OutboundStream` 写入数。如果内核的 TCP 发送缓冲区（Send Buffer）满了，或者 `cwnd` 限制了发送，内核会通过 FRP 的 **Backpressure** 机制暂停用户态的流（例如暂停拉取用户态的 `Iterator`，或者返回 `Pending` 状态）。

#### 2.5.2 接收端背压
这是真正的端到端流控：
1.  用户态处理 `InboundStream` 的速度变慢。
2.  内核中的 `ReceiveBuffer` 逐渐填满。
3.  内核计算出的 `ReceiveWindow` 信号值下降。
4.  发送给对端的 ACK 包中 `win` 字段变小。
5.  对端发送速率降低。

这一连串的反应不需要任何显式的代码逻辑，而是由流的 **Bounded Buffer（有界缓冲）** 属性自然导出的。

---

## 3. 本章小结

*   **硬件即源**：网卡驱动适配层将中断和 DMA 转换为 `Stream<Batch<Packet>>`，利用切换算子实现 NAPI 风格的轮询。
*   **协议即算子**：分层协议被展平为算子管线，利用 `groupBy` 动态创建连接流。
*   **状态即累积**：TCP 复杂的生周期和状态（如序列号、重组缓冲）被封装在 `scan` 算子内部，外部看到的是纯净的数据流。
*   **控制即信号**：拥塞控制算法被显式建模为对 RTT 和丢包信号的响应函数。
*   **流量控制**：利用 FRP 内置的背压机制，自动实现了从用户态到物理线路的端到端流控。

---

## 4. 练习题

### 基础题 (50%)

#### 练习 14.1：实现 Ping (ICMP Echo) 响应器
**题目**：给定 `Stream<IPPacket>`，过滤出 ICMP Echo Request，并生成对应的 Echo Reply 流。
<details>
<summary><strong>提示 (Hint)</strong></summary>
你需要解析 IP 包的 Protocol 字段，再解析 ICMP 类型。生成的 Reply 包需要交换源/目的 IP，并重新计算校验和。这是一个纯粹的 `map` + `filter` 练习。
</details>
<details>
<summary><strong>参考答案</strong></summary>
```text
icmpStream = ipStream.filter(p => p.proto == ICMP);
echoReqs = icmpStream.filter(p => p.type == ECHO_REQUEST);
echoReplies = echoReqs.map(req => {
    reply = new Packet();
    reply.dst = req.src;
    reply.src = localIP;
    reply.type = ECHO_REPLY;
    reply.payload = req.payload;
    reply.checksum = calcChecksum(reply);
    return reply;
});
```
</details>

#### 练习 14.2：UDP 端口分流器
**题目**：实现一个 `Dispatcher` 算子。它维护一个端口订阅表。输入是 `Stream<UdpPacket>`，输出是 `Map<Port, Stream<Data>>`。当收到一个包时，如果端口有订阅者，数据进入对应流；否则，发送 ICMP Port Unreachable。
<details>
<summary><strong>提示 (Hint)</strong></summary>
可以使用 `groupBy` 算子，但需要处理“未匹配”的情况（Default Case）。在 FRP 中，这通常通过 `split` 或 `partition` 来分离“已处理”和“未处理”的流量。
</details>
<details>
<summary><strong>参考答案</strong></summary>
1. 维护一个活跃端口集合 `activePorts`（可以是 Signal）。
2. 使用 `partition` 算子将流分为 `matchedStream` 和 `unmatchedStream`。
3. `matchedStream` 使用 `groupBy(packet.dstPort)` 分发数据。
4. `unmatchedStream` 连接到一个生成 ICMP 错误的算子。
</details>

#### 练习 14.3：简单的滑动窗口发射器
**题目**：假设你有一个待发送的字节流 `Stream<Byte>` 和一个允许发送的信号 `Signal<CanSend>` (Boolean)。请实现一个算子，只有在 `CanSend` 为 true 时才从输入流取数据并发射。
<details>
<summary><strong>提示 (Hint)</strong></summary>
这是流控的基础。FRP 中通常有 `pausable` 或 `gate` 算子。
</details>
<details>
<summary><strong>参考答案</strong></summary>
使用 `zip` 或 `sample` 的变体。
`outputStream = dataStream.zip(canSendSignal).filter(([data, can]) => can).map(([data, _]) => data)`。
更好的实现是使用支持背压的 `valve` 算子，当信号为 false 时，暂停上游的拉取。
</details>

### 挑战题 (50%)

#### 练习 14.4：TCP 零拷贝重传队列
**题目**：TCP 需要在收到 ACK 前保留已发送数据的副本。零拷贝系统中，我们不能复制数据。请设计一个机制，使得 `Packet` 对象只有在收到 ACK 后才释放底层内存；如果超时，则重用同一个 `Packet` 对象进行重传。
<details>
<summary><strong>提示 (Hint)</strong></summary>
你需要一个 `RetransmissionQueue` 结构，它持有 Packet 的引用（RefCount > 1）。输入流（发送）和 ACK 流（确认）都会作用于这个队列。
</details>
<details>
<summary><strong>参考答案</strong></summary>
1. **数据结构**：`PriorityQueue<PacketHandle>`，按 sequence number 排序。
2. **逻辑**：
   - 发送时：Packet 引用计数 +1，入队。设置重传 Timer。
   - 收到 ACK(N)：从队列中移除 seq < N 的包，引用计数 -1（可能触发物理释放）。
   - 超时：从队列中取出包，引用计数不变，再次推入网卡发送流。
3. **FRP 实现**：这不仅是流的变换，更是资源生命周期的管理。可以将队列封装在一个 `scan` 中，输出是一个 `Effect`（释放内存 或 重发）。

</details>

#### 练习 14.5：基于 BBR 思想的带宽探测
**题目**：BBR 算法不依赖丢包，而是探测最大带宽（BtlBw）和最小延迟（RTprop）。请设计一组算子，从 ACK 流中实时计算当前的传输速率，并维护一个 `max_bandwidth` 的滑动窗口信号。
<details>
<summary><strong>提示 (Hint)</strong></summary>
速率 = `delivered_bytes / interval`。你需要测量两个 ACK 之间的时间差和确认的数据量。滑动窗口最大值需要一个高效的 MinMax 堆或单调队列算法。
</details>
<details>
<summary><strong>参考答案</strong></summary>
1. **Rate Sample**: `ackStream` 经过 `pairwise()` 算子，获取 `(prevAck, currAck)`。
   - `interval = curr.time - prev.time`
   - `bytes = curr.acked - prev.acked`
   - `rate = bytes / interval`
2. **Window Max**: 将 `rate` 流输入一个 `slidingWindow(10RTT)` 算子。
3. **Operator**: 在窗口内维护一个单调递减队列，队头即为窗口内最大带宽 `BtlBw`。
</details>

#### 练习 14.6：防御 SYN Flood 的无状态流
**题目**：当检测到 SYN Flood 攻击（连接请求速率过高）时，内核应自动切换到 SYN Cookie 模式。请用 `switchLatest` 或类似机制，设计一个能在“有状态握手”和“无状态 Cookie 握手”之间动态切换的管线。
<details>
<summary><strong>提示 (Hint)</strong></summary>
构造一个 `Signal<Mode>`，基于当前的半连接队列长度。主处理流程订阅 `Mode.map(m => m == NORMAL ? StatefulHandler : CookieHandler)`。
</details>
<details>
<summary><strong>参考答案</strong></summary>
1. **Sensor**: `synArrivalStream` 计算速率，生成 `AttackDetected` 信号。
2. **Strategy A (Normal)**: 分配 TCB (Transmission Control Block)，加入半连接队列。
3. **Strategy B (Cookie)**: 计算 Cookie，构造 SYN-ACK，不分配内存。
4. **Switching**:
   ```typescript
   handlerStream = attackSignal.map(isAttack => 
       isAttack ? cookieStrategy : normalStrategy
   );
   // 使用 switchMap 动态切换处理逻辑
   responseStream = synStream.withLatestFrom(handlerStream).flatMap(([syn, handler]) => handler(syn));
   ```
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 隐式的内存拷贝 (Implicit Copying)
**错误**：在 `map` 函数中随意修改包的内容（例如 `packet.header.ttl--`）。
**陷阱**：如果在 FRP 框架中 `packet` 是不可变对象（Immutable），修改操作可能会导致整个 Payload 的深拷贝。
**调试**：检查内核 Profiler 中的 `memcpy` 热点。
**修正**：使用写时复制（COW）优化，或者使用“Delta Description”——只记录修改的元数据，不修改实际 Buffer，直到网卡 DMA 发送前一刻才应用修改。

### 5.2 调度器饿死 (Scheduler Starvation)
**错误**：在一个高优先级的流中进行极其复杂的协议解析（例如正则表达式匹配 DPI）。
**陷阱**：FRP 运行时通常是协作式调度的。如果一个算子运行时间过长（超过几微秒），会阻塞同一个核心上的其他流（如心跳包处理），导致连接超时。
**修正**：确保所有算子都是 O(1) 或 O(n) 且 n 很小的。对于重型计算，必须使用 `observeOn(WorkerPool)` 将事件转移到后台线程处理。

### 5.3 错误的背压传播 (Broken Backpressure)
**错误**：使用了无界的中间 Buffer（如 `observeOn` 默认队列），或者算子丢弃了下游的“暂停”信号。
**现象**：发送端用户进程狂发数据，内存被内核 Buffer 撑爆，最后 OOM。
**修正**：全链路必须支持 **Reactive Streams** 规范。如果 Socket 发送缓冲区满，`Source` 必须停止从用户空间拉取数据（Return `NotReady`），而不是将其缓存在内核堆中。

### 5.4 环路依赖 (Dependency Cycles)
**错误**：TCP 的 `Output` 依赖 `State`，而 `State` 更新依赖 `Input`，`Input` 的处理（ACK）又依赖 `Output`（触发重传）。
**陷阱**：在构造流图时形成闭环，导死锁或递归爆栈。
**修正**：必须引入 `feedback` 或 `delay` 算子来打破同步循环，明确状态更新发生在当前时间步（Time Step）结束之后。
