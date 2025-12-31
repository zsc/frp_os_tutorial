# 用 Functional Reactive Programming 重构操作系统
> 一套从“事件/信号/流”的角度，系统性重构内核到用户态的中文教程（index.md）

---

## 如何使用本教程
- **阅读方式**：建议按章节顺序阅读；每章都以“传统 OS 设计 → FRP 化建模 → 实现骨架 → 测试与观测 → 性能与边界条件”展开。
- **默认假设**：你具备基础 OS 知识（中断/系统调用/调度/虚拟内存/文件系统/网络），并对异步编程有基本理解。
- **符号约定（后续章节会用到）**
  - `Event<T>`：离散事件（中断、完成通知、消息到达）
  - `Signal<T>` / `Behavior<T>`：随时间变化的状态（负载、内存压力、权限）
  - `Stream<T>`：事件序列（可视作 `Observable`/`Publisher`/`AsyncIterator` 的抽象）
  - `Operator`：对流做变换/组合的算子（`map/filter/merge/scan/switchLatest/...`）
  - `Effect`：不可避免的副作用边界（写寄存器、切换页表、发包）
- **文件组织**
  - `index.md`
  - `chapter1.md` … `chapter22.md`

---

## 目录

### 第 1 章：为什么用 FRP 重构操作系统（chapter1.md）
- 1.1 传统 OS 的复杂性来自哪里：回调地狱、隐式状态、跨层耦合
- 1.2 FRP 的核心承诺：可组合、可推理、可回放、可观测
- 1.3 “重构整个 OS”到底指什么：内核路径、I/O、驱动、用户态服务
- 1.4 概念映射：中断/系统调用/阻塞/唤醒 → 事件流与状态信号
- 1.5 全局蓝图：事件图（Event Graph）与数据流（Dataflow）总览
- 1.6 关键约束：实时性、开销、可抢占、内存分配限制、锁与一致性
- 1.7 两条路线：新内核实验 vs 在现有内核上“叠加 FRP 层”
- 1.8 本教程的交付物：FRP 内核运行时、组件模板、测试框架、观测工具
- 1.9 推荐阅读顺序与实践方式（每章实验如何串起来）

---

### 第 2 章：FRP 基础与内核态实现约束（chapter2.md）
- 2.1 FRP 两大谱系：Signals/Behaviors 与 Streams/Observables
- 2.2 Hot/Cold、Push/Pull、同步/异步：内核语境下怎么选
- 2.3 基础算子：`map/filter/scan/merge/zip/combineLatest`
- 2.4 控制流算子：`flatMap/switchLatest/takeUntil/retry`
- 2.5 生命周期：订阅、取消、资源释放（RAII / finalizer / drop safety）
- 2.6 背压（Backpressure）：bounded queue、credit-based、丢弃策略
- 2.7 时间与调度器：真实时间 vs 虚拟时间（用于确定性测试）
- 2.8 错误语义：error channel、supervision、隔离失败域
- 2.9 与 async/await、Actor、CSP 的关系：互补与边界
- 2.10 内核态特殊限制：不可阻塞、不可随意分配、不可递归爆栈、可抢占

---

### 第 3 章：操作系统基础回顾与“可重构点”清单（chapter3.md）
- 3.1 启动与特权级：bootloader → kernel → user
- 3.2 中断/异常/陷入：硬件事件如何进入软件世界
- 3.3 系统调用路径：ABI、上下文保存、返回路径与开销点
- 3.4 进程/线程/上下切换：状态机与数据结构
- 3.5 虚拟内存：页表、TLB、缺页、写时复制
- 3.6 I/O 栈概览：块、字符、网络的共同模式
- 3.7 文件系统与 VFS：命名空间、缓存一致性、日志与恢复
- 3.8 驱动模型：probe/remove、hotplug、DMA、IOMMU
- 3.9 安全与隔离：权限模型、命名空间、审计
- 3.10 可观测性：trace/metrics/log/dump 的传统做法与痛点
- 3.11 重构切入点列表：哪些最适合先 FRP 化（调度、I/O、驱动、观测）

---

### 第 4 章：Reactive Kernel 架构：事件总线 + 状态存储（chapter4.md）
- 4.1 反应式内核分层：Capture（采集）/Transform（变换）/Effect（落地）
- 4.2 内核事件总线设计：typed event、topic、routing、隔离域
- 4.3 状态存储：不可变快照 + 增量更新（incremental computation）
- 4.4 “反应式状态机”模板：驱动/协议栈/调度策略的统一写法
- 4.5 一致性与并发：版本戳、RCU、单写多读、无锁读路径
- 4.6 因与顺序：happens-before、事件时间线、跨核顺序
- 4.7 运行时核心：工作队列、work-stealing、pinning、可抢占点
- 4.8 错误与恢复：error stream、隔离、熔断、降级
- 4.9 模块化：算子即服务（Operator as Kernel Service）
- 4.10 代码骨架：目录结构、组件边界、跨章复用的基础库

---

### 第 5 章：时间模型：把“时间”做成一等公民（chapter5.md）
- 5.1 时间源：TSC/HPET/APIC timer 与外设时间戳
- 5.2 Tickless：从周期 tick 到 deadline 驱动的 timer stream
- 5.3 event-time vs processing-time：测量、校准、漂移处理
- 5.4 定时器结构：min-heap、timer wheel、分层轮
- 5.5 延迟预算：从中断到可见响应的端到端路径
- 5.6 省电与合并：timer coalescing、sleep states 触发条件
- 5.7 实时与抖动：jitter bound、deadline miss 的可观测化
- 5.8 虚拟时间：确定性模拟与回放
- 5.9 时间戳传播：为网络/日志/追踪提供统一时间语义
- 5.10 常见：timer storm、溢出、闰秒/频率切换引发的不一致

---

### 第 6 章：执行模型：进程/线程/协程的流语义（chapter6.md）
- 6.1 进程作为信号：`ProcessState`、资源占用、权限、命名空间
- 6.2 线程生命周期流：create → runnable → blocked → exit
- 6.3 协程与 continuations：把阻塞系统调用改写为挂起/恢复
- 6.4 Structured Concurrency：取消、超时、作用域（避免泄漏与僵尸）
- 6.5 信号（Signals）与异步事件：POSIX signal 的 FRP 化建模
- 6.6 等待队列流化：waitqueue/condvar/futex 的统一抽象
- 6.7 CPU affinity 与拓扑：per-core streams 与跨核迁移事件
- 6.8 多核一致性：共享状态的版本化与读写边界
- 6.9 资源清理：进程退出的“尾部事件”与可验证的回收
- 6.10 可观测化：线程为何阻塞/为何被抢占的因果链

---

### 第 7 章：调度器：Reactive Scheduler（chapter7.md）
- 7.1 目标函数：吞吐、延迟、公平、能耗、隔离
- 7.2 Ready/Blocked 队列的反应式表达：事件 + 派生状态
- 7.3 动态优先级：priority as signal（交互性、I/O、RT 需求）
- 7.4 公平性预算：CFS/WFQ 思路与 reactive budgeting
- 7.5 抢占事件：preemption points、latency bound
- 7.6 负载均衡：work-stealing、迁移代价、NUMA 亲和
- 7.7 实时：EDF/RM、admission control 与 deadline 监控流
- 7.8 与 I/O 的耦合：完成事件驱动的“唤醒-加速”策略
- 7.9 cgroup/租户调度：组级 quota 信号与隔离
- 7.10 可验证调度：不变量、模型检查、回放定位“调度抖动”

---

### 第 8 章：内存管理：压力反馈回路与一致性（chapter8.md）
- 8.1 物理页分配器：buddy/bitmap 的流化视角
- 8.2 虚拟内存映射：页表更新作为受控 effect
- 8.3 缺页流：page fault stream → 处理流水线（prefetch、COW）
- 8.4 内存压力信号：pressure、watermark、工作集变化
- 8.5 回收策略：LRU/分代/主动回收（reactive policy）
- 8.6 slab/object cache：缓存命中率作为反馈信号
- 8.7 NUMA：节点压力、页迁移、远端访问惩罚建模
- 8.8 零拷贝与 pinning：DMA-safe buffer 生命周期
- 8.9 安全：W^X、guard pages、UAF/越界的“可观测迹象”
- 8.10 调试与剖析：碎片、泄漏、抖动（thrashing）如何定位
- 8.11 与用户态运行时协作：allocator hints、内存 QoS 接口

---

### 第 9 章：IPC 与同步：用消息流替代锁（chapter9.md）
- 9.1 锁的系统性问题：死锁、优先级反转、不可观测等待
- 9.2 Channel 设计：bounded/unbounded、背压语义与选择策略
- 9.3 事件驱动 RPC：请求/响应流与超时/取消
- 9.4 共享内存：版本化视图、快照、增量更新
- 9.5 等待原语统一：futex/epoll/condvar → subscribe/wake
- 9.6 跨核通信：per-core mailbox、IPI 事件化
- 9.7 一致性与顺序：消息因果链、幂等、重放策略
- 9.8 性能：批处理、零拷贝、cache locality
- 9.9 安全：端点能力（capability endpoint）与最小权限通信
- 9.10 观测：消息流 tracing、拥塞点与背压传播可视化

---

### 第 10 章：中断、DMA 与设备驱动：把硬件变成流（chapter10.md）
- 10.1 ISR 最小化：只 capture，其他交给流处理（defer）
- 10.2 bottom-half/softirq：作为算子执行的调度语义
- 10.3 DMA 完成事件：ring buffer、batch、cache 友好处理
- 10.4 驱动状态机模板：probe → init → running → error → remove
- 10.5 热插拔：发现流、资源声明、撤销与清理
- 10.6 中断合并与 NAPI：吞吐-延迟折中作为策略信号
- 10.7 电源管理：runtime PM 作为 signal（设备忙闲 → 状态切换）
- 10.8 错误恢复：重试/退避/熔断/降级（supervision）
- 10.9 安全：IOMMU、DMA 攻击面与隔离策略
- 10.10 驱动测试：虚拟设备、record/replay、故障注入

---

### 第 11 章：系统调用与通用 I/O：统一异步接口（chapter11.md）
- 11.1 把 syscall 建模为 effects：同步语义如何“外覆”在异步内核上
- 11.2 Completion 模型：completion stream、future/promise、回调桥
- 11.3 统一端点：fd/socket/pipe/eventfd → stream endpoint
- 11.4 等待机制：epoll/kqueue 的 FRP 等价物
- 11.5 Buffer 管理：池化、零拷贝、splice/tee 思路
- 11.6 端到端背压：用户态 → 内核 → 驱动 → 设备
- 11.7 I/O 公平与隔离：租户级 I/O 调度与优先级
- 11.8 取消与超时：structured cancellation 贯穿内核与用户态
- 11.9 兼容层：POSIX 阻塞 API 在 FRP 内核上的实现策略
- 11.10 观测与调优：尾延迟、队列深度、批处理尺寸的反馈控制

---

### 第 12 章：文件系统：把“变化”当作数据源（chapter12.md）
- 12.1 文件系统语义拆解：metadata/data 的事件与状态
- 12.2 VFS 的反应式视角：inode/dentry 作为派生状态图
- 12.3 变更流：inotify/fanotify 的泛化与一致性保证
- 12.4 日志与事务：event sourcing 与 crash recovery
- 12.5 缓存一致性：page cache 作为派生信号（命中率反馈）
- 12.6 快照与回滚：一致性切面（consistent cut）与时间旅行调试
- 12.7 并发语义：rename 原子性、目录竞争、锁分解
- 12.8 权限与 ACL：权限状态信号、审计事件流
- 12.9 可靠性：掉电、部分写、校验与自愈
- 12.10 测试：断电模拟、故障注入、模型一致性测试
- 12.11 分布式/远程 FS 扩展点（为后续网络与可靠性铺垫）

---

### 第 13 章：存储栈：块层、NVMe、缓存与持久性（chapter13.md）
- 13.1 Block layer：bio/request 的流式管线
- 13.2 I/O 调度：deadline/BFQ 思路与反应式策略切换
- 13.3 多队列：per-CPU/per-queue 流与合并点
- 13.4 NVMe：submission/completion queue 的事件建模
- 13.5 RAID/纠删码：算子化组合与故障域隔离
- 13.6 持久内存：flush/fence 的显式 effect 语义
- 13.7 写回与缓存：writeback 作为反馈控制系统
- 13.8 数据完整性：校验/巡检（scrubbing）作为后台流
- 13.9 延迟分析：排论视角下的批处理与背压
- 13.10 可靠性：坏块、磨损、降级与恢复
- 13.11 可观测性：I/O trace、队列水位、设备健康信号

---

### 第 14 章：网络栈：从“包处理”到“流处理”（chapter14.md）
- 14.1 NIC RX/TX：环形队列与批处理事件流
- 14.2 协议栈组合：Ethernet/IP/TCP/UDP 作为算子管线
- 14.3 Offload 与聚合：TSO/GRO/LRO 作为变换算子
- 14.4 拥塞控制：cwnd/RTT 作为信号，反馈回路可观测化
- 14.5 Socket API：把连接/读写/关闭统一成流语义
- 14.6 连接生命周期：accept stream、连接状态信号
- 14.7 可插拔数据面：eBPF/XDP 在流图中的位置与验证
- 14.8 网络安全：过滤/防火墙/ACL 的反应式策略引擎
- 14.9 多租户隔离：namespace、虚拟 NIC、限速与背压
- 14.10 高性能路径：轮询与中断混合、零拷贝、缓存亲和
- 14.11 测试：网络模拟、包回放、时序与乱序一致性

---

### 第 15 章：安全：能力、策略、审计隔离（chapter15.md）
- 15.1 威胁模型：你要防什么，信任边界在哪里
- 15.2 Capability 模型：权限作为可组合 token（最小权限）
- 15.3 反应式访问控制：策略随上下文变化（身份/位置/时间/风险）
- 15.4 安全资源图：subject/object/rights 的流式关联
- 15.5 审计：audit events、关联分析、可回放的安全时间线
- 15.6 隔离：进程/容器/VM 的边界如何映射到流边界
- 15.7 密钥生命周期：生成/使用/轮换/吊销 → 事件流
- 15.8 安全启动与度量：TPM/度量日志的事件溯源
- 15.9 侧信道与时间：FRP 时间模型下的风险与缓解
- 15.10 安全测试：fuzz、污点传播、策略回归测试

---

### 第 16 章：资源治理：cgroups、QoS、能耗与过载保护（chapter16.md）
- 16.1 统一资源模型：CPU/Mem/IO/Net 作为可度量信号
- 16.2 cgroup/租户治理：配额与优先级作为动态策略
- 16.3 QoS/SLO：以“目标信号”驱动调度与限流
- 16.4 反馈控制：PID/自适应阈值/学习型策略（可插拔算子）
- 16.5 能耗与热：温度/频率/DVFS 的反应式调参
- 16.6 计费与归因：usage metering、因果链归属
- 16.7 背压策略谱系：drop/delay/degrade 的选择与证明
- 16.8 noisy neighbor：争用检测与隔离策略
- 16.9 过载保护：熔断、降级、应急模式
- 16.10 可解释性：为什么被限流/为什么被降级（trace to cause）

---

### 第 17 章：用户态：服务编排与反应式应用框架（chapter17.md）
- 17.1 内核↔用户态边界：syscall stream、capabilities、资源句柄
- 17.2 init/服务管理：依赖图、监督树（supervision tree）
- 17.3 配置管理：config as stream（热更新、渐进发布、回滚）
- 17.4 统一事件管线：日志/指标/追踪一体化流处理
- 17.5 反应式 CLI/Shell：命令作为算子（可组合、可回放）
- 17.6 应用框架模板：daemon/server/ui 的通用 reactive skeleton
- 17.7 多语言绑定：Rust/Go/Java/JS 的最小公约数设计
- 17.8 兼容语义：POSIX/Win32 行为如何用适配层表达
- 17.9 包管理与更新：更新事务、策略与观测回路
- 17.10 用户态安全：权限提示、沙箱、最小能力分发
- 17.11 开发体验：hot reload、调试工具、事件图可视化

---

### 第 18 章：图形与输入：低延迟渲染管线的 FRP 化（chapter18.md）
- 18.1 输入事件流：键鼠/触控/手柄 → 合并、滤波、手势识别
- 18.2 场景图信号：UI 状态作为 Signal，渲染为派生结果
- 18.3 帧调度：vsync/VRR 作为时间流
- 18.4 低延迟技巧：预测、late latching、缓冲策略
- 18.5 GPU 资源治理：显存/队列深度作为信号
- 18.6 安全输入：焦点策略、输入隔离、反欺骗（anti-spoof）
- 18.7 多屏/HDR：色彩与显示管线的状态信号
- 18.8 无障碍：辅助功能作为派生流（语音/放大/高对比）
- 18.9 远程桌面：编码管线与背压（带宽作为信号）
- 18.10 录制与回放：输入/帧时间线的确定重放

---

### 第 19 章：可靠性与故障恢复：自愈、回滚、升级（chapter19.md）
- 19.1 故障分类：瞬态/永久/资源耗尽/一致性破坏
- 19.2 监督树：内核与用户态的 restart strategy
- 19.3 事件溯源恢复：从 event log 重建状态
- 19.4 checkpoint/snapshot：一致性切面与恢复点选择
- 19.5 滚动升级与热补丁：版本边界与兼容算子
- 19.6 数据损坏检测：校验流、巡检流与隔离域
- 19.7 优雅降级：负载卸载（shedding）、功能分级
- 19.8 事故复盘：从事件时间线重建因果
- 19.9 安全关键系统：fail-safe 与“可证明的降级”
- 19.10 生产化策略：SLO 驱动的自愈闭环

---

### 第 20 章：可观测性与调试：可回放、可解释的系统（chapter20.md）
- 20.1 统一追踪：trace events 作为主干流
- 20.2 指标信号：metrics as signals（派生指标、窗口统计）
- 20.3 结构化日志：关联 ID、上下文传播、采样策略
- 20.4 分布式追踪：跨进/跨核/跨机器的因果链
- 20.5 时间旅行调试：deterministic replay、事件断点
- 20.6 开销控制：动态采样/自适应观测（观测也受背压）
- 20.7 可视化：事件图、依赖图、火焰图、尾延迟追踪
- 20.8 工具链整合：gdb/perf/bpf 与 FRP 内核事件系统对接
- 20.9 现场分析：crash dump、postmortem 重放
- 20.10 数据治理：隐私/安全/保留策略（observability policy）

---

### 第 21 章：测试、验证与性能工程（chapter21.md）
- 21.1 可测试性设计：pure core + effect boundary
- 21.2 单元测试：虚拟时间、确定性调度、可重复构造竞态
- 21.3 属性测试：模型驱动（stateful generators）
- 21.4 形式化验证：LTS/时序逻辑/精化（refinement）
- 21.5 竞态与死锁检测：happens-before、数据竞争探测
- 21.6 Fuzz：syscall fuzz、协议 fuzz、文件系统 fuzz
- 21.7 性能工程：吞吐/延迟/尾延迟的测量与优化路径
- 21.8 基准体系：可复现 harness、回归门（perf CI）
- 21.9 实时验证：抖动分析、deadline miss 统计与解释
- 21.10 安全验证：策略回归、capability 正确性证明思路

---

### 第 22 章：迁移路线与案例：从现有 OS 渐进式重构（chapter22.md）
- 22.1 迁移总策略：strangler fig、适配器、双栈并行
- 22.2 先从哪里下手：观测 → I/O → 调度 → 驱动 → 文件/网络
- 22.3 兼容 ABI：POSIX/现有应用无感迁移的边界设计
- 22.4 子系统替换策略：风险分级、回滚点、灰度发布
- 22.5 性能回归治理：基准门禁、尾延迟报警、自动二分定位
- 22.6 生产化清单：SLO、应急模式、数据治理、升级流程
- 22.7 案例：把 epoll/kqueue/IOCP 迁到统一 reactive API
- 22.8 案例：内存回收的压力反馈闭环（从指标到策略）
- 22.9 案例：拥塞控制/限速的 signal 化与可解释化
- 22.10 未来方向：分布式 OS、边缘、可信执行环境、可验证内核算子
- 22.11 推荐阅读与参考实现清单（按主题分类）
