# 第 15 章：安全：能力、策略与审计隔离

## 1. 开篇：从“守门员”到“免疫系统”

在传统操作系统（如 UNIX/Linux）中，安全模型通常被设计为“守门员”：
1.  **静态检查**：在 `open()` 或 `execve()` 的时刻，内核检查 UID/GID 和权限位。
2.  **一次性放行**：一旦文件描述符（FD）被创建，后续的读写操作几乎不再进行高开销的权限检查（或者仅进行极简的验证）。
3.  **撤销困难**：如果管理员在文件打开后修改了权限，已打开的 FD 通常依然有效，导致安全策略滞后。

在 Functional Reactive Programming (FRP) 重构的操作系统中，我们将安全视为一个**连续、动态的免疫系统**。
- **权限是流（Stream）**：它不是一个静态的比特位，而是一个随时间变化的信号。
- **验证是组合（Composition）**：每一次操作都是“请求流”与“策略流”的实时结合。
- **隔离是拓扑（Topology）**：如果图中没有边连接两个节点，它们就是绝对隔离的。

本章的目标是构建一个**默认拒绝（Default Deny）**、**零信任（Zero Trust）**且**形式化可验证**的内核安全子系统。

---

## 2. 核心论述：FRP 安全架构

### 2.1 威胁模型与信任边界：流的染色 (Taint Tracking)

在 FRP 内核中，数据不再是一团模糊的内存，而是有方向的流。这使我们能够极其自然地实现**动态污点分析（Dynamic Taint Analysis）**。

#### 概念模型
我们给每一个 `Event<T>` 附加元数据 `Context`，其中包含 `TrustLevel`。
- **Untrusted Source**: 用户态输入、网络包、外部中断，初始 Taint Level 为 High。
- **Sanitizer Operator**: 专门的内核算子（如解析器、验证器），负责降低 Taint Level。
- **Sensitive Sink**: 内核关键状态（如页表写操作），要求 Taint Level 为 Zero。

#### ASCII 图解：污点传播管线

```text
[ Network Input ] ---> (Stream<RawPacket>) [Taint: High]
       |
       v
[ Operator: Parse & Validate ] <--- 如果解析失败，直接转入 Error Stream
       |
       v
(Stream<ParsedRequest>) [Taint: Medium] <--- 格式正确，但内容未授权
       |
       v
[ Operator: Policy Check ] <--- 结合身份认证信号
       |
       v
(Stream<SafeCommand>) [Taint: Zero] <--- 只有这种流能连接到 Effect 算子
       |
       v
[ Effect: Write Disk ]
```

**Rule of Thumb**: 在内核类型系统中强制约束：`DiskWriteSink` 只能订阅 `Stream<T, Taint=Zero>`。任何试图将高污点流直接连入敏感 Sink 的代码都无法通过编译（如果使用 Rust 等强类型语言）或在构建流图时抛出异常。

### 2.2 能力即流 (Capability as a Stream)

在传统基于 Capability 的系统（如 seL4, Capsicum）中，Capability 是一个令牌（Token）。
在 FRP OS 中，**Capability 是对资源流的订阅权（Subscription）**。

#### 2.2.1 动态撤销 (Instant Revocation)
撤销权限在传统 OS 中非常复杂（需要遍历所有进程的 FD 表）。但在 FRP 中，这只是流的生命周期控制问题。

假设 `FileStream` 是通过以下逻辑生成的：

```text
TargetStream = ResourceSource
    .takeUntil(RevocationSignal)  // 关键算子
    .filter(AccessControlPolicy)
```

当管理员发出“撤销权限”指令时，`RevocationSignal` 发射一个事件。`takeUntil` 算子会立即触发 `TargetStream` 的 `Completed` 或 `Error` 事件。下游持有该流句柄的所有用户态进程，其下一次 `await` 或回调会立即收到“流已终止”的通知。**这是一种物理级的切断，没有竞态窗口。**

#### 2.2.2 权限委托 (Delegation)
委托即将流进行 `map` 或 `filter` 后将生成的**派生流（Derived Stream）**传递给子进程。
- 只有读权限 = 传递一个只包含 `Data` 事件，不包含 `Write` 方法的流对象。
- 只能访问前 1MB = 传递 `OriginalStream.takeWhile(bytes -> bytes < 1MB)`。

### 2.3 反应式策略引擎 (Reactive Policy Engine)

策略（Policy）不应硬编码，而应建模为 **Signal（Behavior）**。
- `UserRoleSignal`: 当前用户的角色（随时间变化，如 `sudo` 超时降权）。
- `SystemThreatLevel`: 系统当前的威胁等级（由 IDS 驱动）。
- `TimeSignal`: 当前时间。

访问控制门（Access Gate）是一个通过 `combineLatest` 实现的算子：

```text
Request Stream       Policy Context Signal (Role + Time + Threat)
      |                       |
      +----------> X <--------+
                   |
             [ Operator: Gate ]
      ( IF Policy permits Request -> Emit Request )
      ( IF Denied -> Emit to Audit Stream & Error to User )
                   |
           Validated Stream
```

这彻底解决了 **TOCTOU (Time-of-Check to Time-of-Use)** 问题。因为“检查”和“流过”在逻辑上是原子的组合变换。只要策略信号变了，下一个流经的事件就会立即面对新的策略，不存在“检查通过了但策略变了”的时间窗口。

### 2.4 信息流控制与非干涉性 (Non-interference)

除了“谁能做什么”（访问控制），FRP 还擅长控制“信息能流向哪里”（信息流控制）。

**安全格（Security Lattice）**模型：
- 标签：`Public` < `Secret` < `TopSecret`
- **No Write Down**: `TopSecret` 的流不能合并到 `Public` 的 Sink 中。
- **No Read Up**: 低权限的变换逻辑不能依赖高权限的 Signal（防止侧信道推断）。

FRP 运行时可以维护一个**有向无环图（DAG）**的元数据层。如果在构建流图时，发现一条路径从 `SecretSource` 指向了 `NetworkSocket (Public)`，且中间没有经过显式的 `Declassify` 算子，内核将拒绝执行该图。

### 2.5 计：不可变事件溯源 (Event Sourcing)

审计不应该是代码里散落的 `log()` 调用（这是副作用）。审计应当是**系统核心总线的一个消费者**。

1.  **全量捕获**：所有的 Gate 算子都有两个输出口：`Pass` 和 `Reject`。
2.  **Audit Sink**：将所有 `Reject` 事件和关键的 `Pass` 事件聚合。
3.  **防篡改**：审计流直接连接到 `AppendOnlyLog` 存储（如区块链式结构的日志块）。
4.  **实时检测**：IDS（入侵检测系统）只是审计流的一个 `Observer`。它不需要轮询日志文件，而是实时响应异常模式（例如：滑动窗口内 > 5 次鉴权失败）。

---

## 3. 本章小结

- **信任边界即算子**：数据清洗和验证显式地表达为流的变换算子。
- **动态权限**：利用 `takeUntil` 和 `switchMap` 实现毫秒级的权限撤销和策略切换。
- **原子性安全**：将 Policy Signal 混入 Request Stream，消除检查与执行的时间差（TOCTOU）。
- **拓扑隔**：利用图的可达性分析（Reachability Analysis）来强制执行信息流安全策略。
- **被动审计**：审计是系统的投影，而不是入侵代码的探针。

---

## 4. 练习题

### 基础题 (熟悉模型)

<details>
<summary><b>习题 1：构建一个只读时间窗口文件流</b></summary>

**场景**：你需要创建一个文件句柄传给不可信的子进程。要求：
1. 只能读取，不能写入。
2. 只能在系统时间 12:00-13:00 之间读取，其他时间读取会阻塞或报错。

**问题**：请描述如何组合算子来实现这个派生流。

<br>
<details>
<summary><b>参考答案</b></summary>

假设原始文件对象为 `FileObj`，包含 `readStream` 和 `writeSink`。
1.  **剥离写入权**：仅选取 `FileObj.readStream`，丢弃 `writeSink`。
2.  **引入时间信号**：获取 `TimeBehavior` (Signal)。
3.  **定义时间窗口**：
    `IsAllowed = TimeBehavior.map(t => t.hour == 12)`
4.  **组合控制**：
    `RestrictedStream = FileObj.readStream.withLatestFrom(IsAllowed).filter(([data, allowed]) => allowed).map(([data, _]) => data)`
    *或者更严格地控制触发读取的动作*：
    `SafeReadOp = ReadRequest.withLatestFrom(IsAllowed).filter(allowed).flatMap(_ => FileObj.doRead())`
</details>
</details>

<details>
<summary><b>习题 2：审计流的异常检测</b></summary>

**场景**：审计流 `AuditStream` 源源不断地产生 `AuthEvent { user, success/fail }`。
**问题**：请设计一个流管道，检测“暴力破解”行为（定义为：同一用户在 10 秒内连续失败 5 次以上），并输出 `BanUser` 信号。

<br>
<details>
<summary><b>参考答案</b></summary>

1.  **Filter**: `Stream.filter(e => !e.success)` (只看失败事件)。
2.  **GroupBy**: `.groupBy(e => e.user)` (按用户分流)。
3.  **Window**: 对每个用户流，`.window(time = 10s)` (切分时间窗)。
4.  **Count & Threshold**: 对每个窗口内的流进行 `.count()`，如果 `count > 5`。
5.  **Output**: 发射 `BanSignal(user)`。
这个 `BanSignal` 可以反馈给系统的 `UserStatus` 信号，从而立即阻断该用户的所有后续请求。
</details>
</details>

<details>
<summary><b>习题 3：污点清除 (Declassification)</b></summary>

**场景**：用户上传了一张图片（High Taint），系统需要生成缩略图并存入公共缓存（Low Taint）。
**问题**：在流图中，这个过程的“安全瓶颈”在哪里？如何用类型系统保证安全性？

<br>
<details>
<summary><b>参考答案</b></summary>

安全瓶颈在于**图像处理算子（ImageProcessor）**。
1.  **输入**：`Stream<Image, Taint=High>`。
2.  **输出**：`Stream<Thumbnail, Taint=Low>`。
3.  **保证**：`ImageProcessor` 必须被标记为 **Trusted Operator**。它不仅是功能代码，更是安全边界。
4.  **类型约束**：系统不允许普通算子将 `Taint=High` 转换为 `Taint=Low`。只有持有特权签名的 `Sanitizer` 类型的算子才能执行此转换。如果开发者试图用普通的 `map` 算子做这件事，编译器会报错：`Type Mismatch: Expected LowTaint, found HighTaint`.
</details>
</details>

### 挑战题 (架构设计)

<details>
<summary><b>习题 4：防御侧信道攻击 (Timing Side-Channels)</b></summary>

**背景**：在 FRP 中，事件传播的延迟可能泄露信息。例如，检查密码时，如果密码错误在前几位就快速返回 `false`，正确则需要更久。攻击者通过测量 `LoginRequest` 到 `LoginResponse` 的时间差就能推断密码。
**问题**：如何在不牺牲 FRP 异步特性的前提下，设计一个抗计时攻击的认证算子？
**提示**：思考 `debounce`, `delay`, `zip` 等算子。

<br>
<details>
<summary><b>参考答案</b></summary>

**策略：恒定时间/量化响应 (Constant Time / Quantized Response)**
1.  **时钟节拍流**：创建一个高精度的 `TickStream`（例如每 100ms 一次）。
2.  **处理逻辑**：
    `AuthStream = RequestStream.flatMap(req => asyncVerify(req))`
3.  **对齐输出**：
    `SafeResponseStream = AuthStream.zip(TickStream).map(([response, _]) => response)`
    或者使用 `buffer` + `scheduler`：确保响应永远在请求发出的 `T + FixedDelay` 时刻发出。
4.  **恒定计算**：即使验证在 1ms 内失败，算子内部也必须空转（dummy work）或挂起，直到填满预算时间，或者利用 `zip` 等待下一个统一的“发车时间”。
这使得攻击者看到的响应时间永远是节拍的整数倍，抹平了数据依赖的细微时间差。
</details>
</details>

<details>
<summary><b>习题 5：分布式 Capability 的一致性</b></summary>

**场景**：FRP OS 扩展到了多机集群。进程 A（节点 1）将一个 Capability 流委托给了进程 B（节点 2）。
**问题**：当节点 1 的管理员撤销权限时，如何保证节点 2 的“物理切断”？网络分区（Partition）会带来什么安全风险？
**提示**：思考 Lease（租约）和 Heartbeat（心跳）在流中的表现。

<br>
<details>
<summary><b>参答案</b></summary>

**基于心跳的 Capability 流 (Heartbeat-backed Capability)**
1.  **设计**：跨节点的 Capability 不是一根无限长的管子，而是一个需要不断“加油”的流。
2.  **实现**：
    `RemoteCap = DataStream.combineLatest(LeaseStream)`
    `LeaseStream` 源自节点 1，每秒发送一个 `Renew` 事件。
3.  **节点 2 的策略**：
    `ValidStream = RemoteCap.timeout(1.5s, Error("Lease Expired"))`
4.  **撤销**：节点 1 停止发送 `Renew` 事件。
5.  **网络分区风险**：如果网络断开，节点 2 会在 1.5s 后自动丢弃权限（Fail-safe / Default Deny）。虽然会造成可用性问题（误杀），但保证了安全性（不会在无授权下继续运行）。
</details>
</details>

<details>
<summary><b>习题 6：零信任网络访问 (ZTNA) 的 FRP 实现</b></summary>

**场景**：内核网络栈。我们不希望任何 socket 默认能联网。只有当进程持有证明其身份的 Signal，且目标 IP 在该身份的白名单内时，包才能发出。
**问题**：请画出这个 `NetFilter` 的内部流图结构。

<br>
<details>
<summary><b>参考答案</b></summary>

```text
Process Identity Signal (Subject)     Dynamic Policy Signal (Map<ID, Whitelist>)
          |                                       |
          +------------------+--------------------+
                             |
                             v
                   [ Computed AllowedSet Signal ]
                             |
 Packet Stream (TX) -------->+
                             |
                  [ Operator: withLatestFrom ]
                             |
                             v
           (Packet, AllowedSet) -> Check: is packet.dst in AllowedSet?
                             |
                  +----------+----------+
                  | (Yes)               | (No)
                  v                     v
            Driver TX Queue        Audit Log (Drop reason)
```
**关键点**：传统的防火墙是静态规则表。这里的 Policy Signal 是动态的（例如，当 User 登录 OAuth 后，他的 ID 对应的 AllowedSet 会实时更新），并且这个更新会立即反映在下一个数据包的处理上，无需重载防火墙配置。
</details>
</details>

---

## 5. 常见陷阱与错误 (Gotchas)

### 5.1 隐式降级 (Implicit Downgrade)
**错误**：在错误处理逻辑中泄露数据。
**场景**：`FileStream.catchError(e => console.log("Failed to read context: " + e.data))`。
**问题**：如果 `e.data` 包含了敏感内容（例如解析失败的密钥片段），把它打印到低安全级别的日志流中就是一种污点泄露。
**对策**：安全相关的 Error 对象必须是**不透明的（Opaque）**。只返回 `AccessDenied` 或 `InvalidFormat`，内部详细日志应仅导向高权限的 `SecureAuditStream`。

### 5.2 策略振荡 (Policy Oscillation)
**错误**：策略依赖于系统状态，系统状态又受策略影响。
**场景**：策略：“当 CPU 负载 > 90% 时，拒绝低优先级户的请求”。
**现象**：
1. 负载 91% -> 拒绝用户 -> 负载降至 80%。
2. 负载 80% -> 允许用户 -> 负载升至 91%。
3. 系统进入“拒绝-允许”的高频振荡。
**对策**：引入**滞后（Hysteresis）**或**去抖动（Debounce）**算子。
策略信号定义修改为：`HighLoadSignal = CPULoad.map(l => l > 90).distinctUntilChanged().delay(5s)`，或者使用施密特触发器逻辑（上阈值 90%，下阈值 70%）。

### 5.3 永远等待的流 (The Hanging Subscription)
**错误**：在权限检查中使用了 `zip` 而不是 `combineLatest` 或 `withLatestFrom`。
**场景**：`RequestStream.zip(AuthSignal)`。
**问题**：`zip` 等待成对数据。如果 `Request` 发出了 10 个，但 `AuthSignal` 只更新了 1 次，整个流会阻塞，等待第 2 到第 10 个 Auth 信号。这在内核中会导致严重的拒绝服务（DoS）。
**Rule of Thumb**：在做门控（Gating）或元数据附加时，永远使用 `withLatestFrom`（主流驱动）或 `combineLatest`（任一变动驱动），极少在安全路径使用 `zip`。

### 5.4 侧信道：内存分配模式
**错误**：即使算子是恒定时间的，但如果它不断创建和销毁临时对象（如闭包中的 Buffer），攻击者可以通过观测系统的内存压力（GC 频率或 Allocator 耗时）来推断流的吞吐量或内部状态。
**对策**：在安全关键路径（Critical Path）上，使用**对象池（Object Pooling）**和**预分配的流管道**，避免在运行时动态分配内存。所有事件对象应在系统启动时分配好的 RingBuffer 中流转。
