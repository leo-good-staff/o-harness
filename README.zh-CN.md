# o-harness

[English](README.md) · [交互架构指南](https://leo-good-staff.github.io/o-harness/?lang=zh)

**面向真实工程的多智能体全栈架构框架。** 单进程提示词壳一旦面对多智能体并发、账号限流、权限越界与上云隔离，就会失控退化为黑盒脚本。`o-harness` 通过**五层架构 + 独立洁净室**将接入生态、确定性控制面、钩子与零密钥出向网关、隔离执行面、同构账本与血缘记忆以及环外验真物理分层，以同一内核驱动本机、云控本地节点与云沙箱。

| 核心卖点 | 工程保证 |
| --- | --- |
| **01 · 一套内核，三种部署形态** | 同一套 `L0` 状态机与契约驱动 `local` 本机工作树、`hybrid-edge` 云控本地节点（源码与登录态留本机）及 `cloud` 零密钥云沙箱，切换底座不改业务规则。 |
| **02 · 机械治理替代口头提示词** | CI 依赖红线、`PreToolUse` 退出码 2 铁笼、V1 机械检查、不可变 `Mandate` 授权令与权威栅栏把规矩焊死在代码里，不靠祈祷模型自觉。 |
| **03 · 写手与裁判物理隔离** | V1 零词元闸门、盲写 V2 `SpecTester`（`403` 屏蔽补丁）、跨家族 V3 `Reviewer` 与 `:ro` 锁定判分器在环外收口，未关闭 P0 异议直接阻止结项。 |
| **04 · 稳前缀上下文与源码血缘记忆** | 四区帧冻结 `Z1`/`Z2` 保前缀缓存，超 4 KB 输出卸载至 `artifact://`；记忆携带 `AnchorProvenance`，启动按 `base_sha` 复核失配即标旧隔离。 |

![从接入生态到持久化账本的五层架构与独立验真洁净室](docs/assets/architecture.zh-CN.svg)

*图 1*　沿 ① 至 ⑥ 依次追踪请求、派单、钩子拦截、零密钥租约代填、快照封存与环外独立验真。实线表示请求，虚线表示回传，赤褐色标出信任校验边界。

本仓库提供架构参考设计与离线交互指南。用浏览器打开 `docs/index.html`（或访问[在线指南](https://leo-good-staff.github.io/o-harness/?lang=zh)）即可查看节点契约并运行本地模拟。运行时、服务与 `oh` 命令目前均为规划态。

## 01 · 五层架构与独立洁净室

图 1 展示运行组件与存储底座。隔离沙箱中只有受控执行工人和边车。沙箱访问外部模型与 Git 远端（EXT）时，由代理代填凭证。

| 层次 | 解决什么工程痛点 | 核心组件与协同 | 守住哪条硬不变量 |
| --- | --- | --- | --- |
| **01 · 多端接入与扩展生态** | 渠道模板与编辑器协议侵入核心，业务技能与判分题集捆绑导致插件可篡改判分。 | 客户端发意图并凭 `since_seq` 重放增量；界面与会话网关（`OH Surface API v1`）原地更新单卡并验签；`PluginHost` 校验 `oh-plugins.lock`（提交 + SHA-256），`oh-evals` 独立只读挂载。 | **`INV-5`** · 一任务一主卡，签名绑定 `principal_id`、`mandate_id`、`tree_hash`、`rev`、`nonce` 与 `exp`。 |
| **02 · 确定性控制面** | 状态逻辑混入 I/O 或系统时钟导致不可重放；时间戳进系统提示击穿前缀缓存。 | 纯函数 `L0 kernel` 将事件、命令与注入时钟归约为新状态与 `outbox_effects`；`ContextCompiler` 编译 `Z1–Z4` 并卸载超 4 KB 输出；`apps/daemon`（云端 `oh-controller`）是唯一组装根。 | **`INV-1`** · L0 仅依赖 `contracts` 与注入时间。**`INV-6`** · `Z1`/`Z2` 无时间戳（仅 `Z2` 按 `memory_id` 排序），卸载留首尾各 10 行与报错。 |
| **03 · 运行治理与零密钥网关** | 口头提示拦不住越权；容器长期 Key 易被注入窃取；旧工人复活覆盖新写手。 | 钩子总线归一化 8 类生命周期钩子（`pre_tool_use` 退出码 2）。配额路由器遇到 `429` 时按账号指纹冷却并换棒。工作区与快照调度器分配隔离工作树并按游标恢复。DMZ `oh-egress-proxy` 查权威 `active_fencing_token`、流前预扣、代填限权凭证、流后结算。 | **`INV-2`** · 上游密钥仅留代理内存。**`INV-3`** · 旧栅栏 `409`，失联 `503 fail-closed`，单机换棒先 `SIGKILL` 旧进程组。 |
| **04 · 隔离执行沙箱** | 控制面直接托管子进程会在滚发时杀任务；沙箱直连数据库放大失陷影响面。 | 工人持短期租约执行授权单步；约 4 MB 零密钥 Go 守护 `oh-sidecar` 用环形缓冲保活终端会话，经 `mTLS` 回传显式结构化终端状态帧（免正则抓屏），大对象仅用 60 秒单对象预签名 URL；出向仅经 `oh-egress-proxy`。 | **`INV-2`** · 沙箱零长期密钥、零直连数据库或对象存储凭证；控制面滚发不杀在跑命令。 |
| **05 · 持久化账本与血缘存储底座** | 纯内存会话断线即丢；大日志撑爆窗口；无锚点向量记忆在重构后反复投毒。 | 权威事务状态账本在单个事务内写入事件、发件箱与预算流水，使用 12 张同构表（SQLite WAL / PostgreSQL 16）；`shadow_tree_sha` 无污染还原代码树，`artifact://` 按角色鉴权；源码血缘记忆库维护 `AnchorProvenance` 并在启动时复核 `base_sha`。 | **`INV-6`** · 超 4 KB 输出卸载至 `artifact://` 并留首尾各 10 行与报错上下文（活跃期指针锁存属暂存回收规则）。**`INV-7`** · 仅过 V1–V3 的事实进默认 `Z2`，失配即标 `STALE_NEEDS_REVERIFY`。 |
| **V · 独立洁净室验真区** | 写手自测掩盖假跑、同构用例与同家族盲区；可写判分脚本易被候选降低标准。 | 隔离工作树或无网只读 Pod 执行 V1 零词元闸门、盲写 V2 `SpecTester`（`403` 屏蔽补丁）与跨家族 V3 `Reviewer`（登记 `DissentRecord`）；`locked_grader.py` 以 `:ro` 挂载 `evals/` 并核验控制面 `frozen_manifest.sha256`。 | **`INV-4`** · 写手与裁判物理隔离，未关闭 P0 阻断 `COMPLETED`。**`INV-7`** · 候选分支禁改判分基准。 |

<a id="orthogonality"></a>

### 为什么叫「正交」：层间解耦机制、三层扩展与四仓信任边界

六个 Port 接口全部定义在控制面的 `oh-core/packages/contracts` 中。`apps/daemon` 启动时按部署模式装配各接口的实现。例如，`SandboxPort` 接入第 4 层的本地工作树或云沙箱，`StorePort` 接入第 5 层的 SQLite WAL 或 PostgreSQL 16 账本。代码通过这六个接口解耦，更换底座时内核规则保持不变。架构图展示实际运行的子系统和存储底座。

| 端口 | 服务哪一层 | 核心职责 | 可替换实现 |
| --- | --- | --- | --- |
| `SurfacePort` | 01 · 接入层 | 归一化请求、验签审批、补齐增量事件 | `oh-ui-web` 或 `oh-ui-chatops` |
| `RunnerPort` | 03 · 运行治理 | 映射 8 类钩子、选号路由、启动回合 | 编程命令行或无头接口 |
| `SandboxPort` | 03/04 · 执行面 | 隔离工作区并保存代码树游标 | 本地工作树或云沙箱 |
| `StorePort` | 05 · 账本层 | 单事务提交事件、发件箱与预算预留 | SQLite WAL 或 PostgreSQL 16 |
| `ContextMemoryPort` | 05 · 记忆层 | 对照 `base_sha` 复核历史事实锚点 | 本机搜索或共享索引 |
| `VerifierPort` | V · 洁净室 | 在写手工作树之外收集 V1–V3 证据 | 隔离工作树或一次性验证实例 |

- **四圈依赖防火墙**：`0 kernel` → `contracts`；`1 ContextCompiler` → `contracts`；`2 Adapters` → `contracts`（禁止跨端口引用内部或混引本地/云端包）；`3 DMZ` → `oh-egress-proxy`（边车禁导代理代码）。
- **三层扩展**：**Port** 负责底座互斥替换；**Bridge** 是仓外独立进程（不限语言），经标准协议与超时熔断对接配额池、聊天端或既有索引；**Plugin** 按 `oh-plugins.lock` 摘要叠加领域技能、角色、钩子与零词元门禁。
- **四个核心仓**：`oh-core`（无头控制面与命令行）、`oh-sandbox-plane`（`oh-sidecar` 与独立部署的 `oh-egress-proxy`）、`oh-evals`（只读题集与 `locked_grader.py`）、`oh-deploy-gitops`（云端基础设施）。外部 UI、配额桥与插件均在四仓之外独立演进。

[精读五层全景、变更爆炸半径模拟器与四仓目录树](https://leo-good-staff.github.io/o-harness/?lang=zh#architecture)

## 02 · 三种部署形态与多机全链路

| 模式 | 执行位置 | 中断或等待后的处理 |
| --- | --- | --- |
| `local` | 本机守护进程管理可信工作树与本地命令行会话。 | 复用目录前先 `SIGKILL` 旧进程组。 |
| `hybrid-edge` | 配对节点主动 `wss://` 外连，源码与个人登录态留在本机。 | 启用 `code_stay_local=true` 时进入 `WAIT_LOCAL_NODE` 等待原设备上线。 |
| `cloud` | 控制面向一次性沙箱签发短期租约。 | 在新租约与新栅栏下恢复已封存游标。 |

- **边界不变量**：沙箱零长期密钥（`INV-2`）；代理校验权威 `active_fencing_token`（旧租约 `409`、失联 `503 fail-closed`，`INV-3`）；`AWAITING_DECISION` 提交末步游标后销毁沙箱进入 **0-Pod** 休眠，与会诊席位等点名的 `PARKED` 严格区分（`INV-5`）。
- **暂存双指针与 TTL**：`shadow_tree_sha` 还原代码树，`artifact://` 指向按角色鉴权的证据。活跃期全程锁存；终态后中间对象本地保留 **7 天**、云端保留 **14 天**，孤儿对象 **24 小时**清扫，显式晋升的证据转入 `durable/` 永久保留。

[打开 26 节点多机拓扑图与三模模拟器](https://leo-good-staff.github.io/o-harness/?lang=zh#runtime)

## 03 · 核心工程机制深潜

- **三档协同与 `DRAINING_GEAR` 切档**：`Board` 并行排队、`Lead` 协调共享文件、`Swarm` 只读白板会诊并让空闲席位 `PARKED` 零词元等待。仅人类或 `Lead` 可在 `Mandate.allowed_gears` 内发起切档：排空当前步并封存 `shadow_tree_sha` → 精简 `GearSwitchReceipt` 写入 `Z4` → 同步递增 `gear_epoch` 与 `active_fencing_token` → 替换工具铁笼。
- **8 事件钩子总线与三道机械防线**：`session_start` → `turn_start` → `pre_tool_use` → `post_tool_use` → `pre_compact` → `subagent_stop` → `stop` → `session_end`。构建期由 CI（`dependency-cruiser` / `depguard`）拦越层导入；调用前由 `PreToolUse` 以退出码 2 拦越权（解析异常同样拒放行）；交卷时由 V1 复查差异、密钥、假跑参数与原生测试。
- **影子 Git 与 `Dual Rewind`**：独立对象库（`alternates` + 临时 `GIT_INDEX_FILE`）绝不污染 `HEAD` 与开发者暂存区。双撤回先停旧工人，再恢复 `shadow_tree_sha` 并截断对话副本到配对行（分叉创建子运行；无逐行轨迹的引擎从代码树与账本摘要重起）。
- **上下文、记忆结晶与洁净室**：`Z1`/`Z2` 无时间戳冻结（`INV-6`），超 4 KB 输出卸载至 `artifact://`；重复返工按「笔记 → 复用技能 → `:ro` `locked_grader.py` 校验的零词元门禁」结晶（`INV-7`）；V1–V3 物理隔离写手与裁判（`INV-4`）。

[查看钩子总线、三道防线与机制细节](https://leo-good-staff.github.io/o-harness/?lang=zh#capabilities)

## 04 · 数据模型、状态机与开放契约

- **12 张同构表**（SQLite WAL 与 PostgreSQL 16 共享）：`edge_nodes`、`tasks`、`mandates`、`runs`、`events`、`outbox_effects`、`leases`、`budget_ledger`、`cursors`、`artifacts`、`memory_anchors`、`dissent_records`。`runs.target_node_id` 引用 `edge_nodes.node_id`，确保设备绑定任务重连不丢。
- **状态机对齐**：`CREATED → LEASED → RUNNING → VERIFYING → COMPLETED`。`AWAITING_DECISION` 有效批准后恢复 `RUNNING`，超时进入 `CANCELLED` 并退款，**不存在 `AWAITING_DECISION → COMPLETED` 直达边**。任一非终态支持 `REWINDING` 撤回或分叉。
- **两套内部开放契约**（均由 `o-harness` 内部定义，非外部行业标准）：**OH Surface API v1**（6 个控制与 `since_seq` 重放端点）与 **OH Quota Bridge API v1**（`selectSlot`、`reportOutcome`、`getPoolSnapshot`，支持 `passthrough`、`static-rr`、`external-http`、`external-stdio`）。
- **7 × 6 可见性墙**（`V2 SpecTester` 读取 `impl_private` 与 `swarm_board` 返回 `403`）及 **9 条核心逻辑链路**（覆盖任务准入至云控本地反向节点）。

[浏览状态机、12 表 SQL、接口、可见性矩阵与 9 条链路](https://leo-good-staff.github.io/o-harness/?lang=zh#contracts)

## 05 · 分期路线、横向对比与工程代价

1. **单机执行**：先落地 `L0` 内核与 `oh` 命令行，跨切档重放并验证无污染双撤回。
2. **独立验真**：验证盲写 V2 测试、产物分权读取与格式化下的锚点误标旧率。
3. **云端隔离**：压测 `oh-egress-proxy` 失联 `503`、并发预扣与 `0-Pod` 休眠冷恢复延迟。

| 方案 | 控制与交接 | 防线与隔离 | 上下文与记忆 | 适用场景与代价 |
| --- | --- | --- | --- | --- |
| 单 CLI 包装壳 | 本机会话持有文件与对话，换棒靠手工快照 | 提示词约束与本机权限 | 单一长对话，压缩易丢精确报错 | 上手最快，不耐受并发与不可信代码 |
| 图编排 SDK | 应用进程内手写 DAG 与状态图 | 防线自写，默认共享密钥与库连接 | 提示词与缓存前缀自行维护 | 适合定制流程，租约/洁净室/双撤回需自建 |
| 云端单体 Agent | 托管服务捆绑队列、会话与容器 | 密钥与判分常共处同一仓库或信任域 | 向量记忆通常缺 `base_sha` 复核 | 开箱即用，难保源码留本地与底座替换 |
| **`o-harness`** | 五层绑定授权令、租约、栅栏与双游标 | CI 红线 + 退出码 2 铁笼 + V1–V3 + `:ro` 判分 + DMZ 代理 | `Z1`/`Z2` 稳前缀、`artifact://`、`AnchorProvenance` | 可审计多智能体工程；代价是额外验收调用、游标落盘与失联硬停 |

**诚实工程代价**：全档位运行 V1–V3 预计增加约 1.3–1.5 倍词元开销（微改按风险分级跳过 V2）；账本失联时主动阻断云端出向（`503`）以换取不脑裂不透支；`code_stay_local` 下节点离线须等重连；大面积纯格式化可能误标锚点为旧。所有延迟与成本指标仍属待实测设计目标。

[查看完整对比表与可检索词典](https://leo-good-staff.github.io/o-harness/?lang=zh#roadmap) · [MIT 许可证](LICENSE)
