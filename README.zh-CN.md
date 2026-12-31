# o-harness

[English](README.md) · [交互架构指南](https://leo-good-staff.github.io/o-harness/?lang=zh)

**面向真实工程的多智能体全栈架构框架（`v1.4`）。** 单进程提示词壳一旦面对多智能体并发、账号限流、权限越界、不可逆外部副作用与上云隔离，就会失控退化为黑盒脚本。`o-harness` 通过**五层架构 + 独立洁净室**将接入生态、确定性控制面、钩子与零密钥出向网关、隔离执行面、16 表同构账本与血缘记忆以及环外验真物理分层，以同一内核驱动本机、云控本地节点与云沙箱。

| 核心卖点 | 工程保证 |
| --- | --- |
| **01 · 一套内核，三种部署形态** | 同一套 `L0` 状态机与契约驱动 `local` 本机工作树、`hybrid-edge` 云控本地节点（源码与登录态留本机）及 `cloud` 零密钥云沙箱，切换底座不改业务规则。 |
| **02 · 机械治理替代口头提示词** | CI 依赖红线、`PreToolUse` 退出码 2 铁笼、受控 `CodeMode` 四关穿透、不可变 `Mandate` 授权令与权威栅栏把规矩焊死在代码里。 |
| **03 · 写手与裁判物理隔离** | V1 零词元闸门、盲写 V2 `SpecTester`（`403` 屏蔽 `impl_private` 域补丁/日志/媒体/句柄及 `swarm_board`）、跨家族 V3 `Reviewer` 与 `:ro` 锁定判分器在环外收口，未关闭 P0 异议直接阻止结项。 |
| **04 · 稳前缀、回退屏障与安全效应器** | 四区帧冻结 `Z1`/`Z2`、输出无墙钟 `BoundedReceipt`（`<=4 KB`）、`MediaRef`（活动窗 `<=4` 张）、三类 `Dual Rewind` 屏障，以及代次绑定独占效应器租约与两阶段带外 `E-Stop`。 |

![从接入生态到持久化账本的五层架构与独立验真洁净室](docs/assets/architecture.zh-CN.svg)

*图 1*　沿 ① 至 ⑥ 依次追踪请求、派单、钩子拦截、零密钥租约代填、快照封存与环外独立验真。实线表示请求，虚线表示回传，赤褐色标出信任校验边界。

本仓库提供架构参考设计与离线交互指南。用浏览器打开 `docs/index.html`（或访问[在线指南](https://leo-good-staff.github.io/o-harness/?lang=zh)）即可查看节点契约并运行本地模拟。运行时、服务与 `oh` 命令目前均为规划态。

## 01 · 五层架构与独立洁净室

图 1 展示运行组件与存储底座。隔离沙箱中只有受控执行工人和边车。沙箱访问外部模型与 Git 远端（EXT）时，由代理代填凭证。

| 层次 | 解决什么工程痛点 | 核心组件与协同 | 守住哪条硬不变量 |
| --- | --- | --- | --- |
| **01 · 多端接入与扩展生态** | 渠道模板侵入核心；业务技能与判分捆绑导致插件可篡改判分或核心表。 | 客户端发意图并凭 `since_seq` 重放增量；界面网关（`OH Surface API v1`，7 端点含 `/estop`）原地刷新单卡并验单次防重放签名（含 `confirm_forward_replan`）；`PluginHost` 校验 `oh-plugins.lock`（提交 + SHA-256）并隔离执行插件迁移，`oh-evals` 独立只读挂载。 | **`INV-5`** · 一任务一主卡，签名绑定 `approver_principal_id`、`mandate_id`、`tree_hash`、`action_kind`、`barrier_digest?`、`card_rev`、`nonce` 与 `exp`。 |
| **02 · 确定性控制面** | 状态逻辑混入 I/O 或系统时钟导致不可重放；回执带动态墙钟击穿前缀缓存。 | 纯函数 `L0 kernel` 负责授权令、`DRAINING_GEAR`、`CodeMode` `40/4/8` 熔断、`StateHandle` 鲜度、`planDualRewind` 全序三类屏障与 `ESTOP_INTERRUPTED`；`ContextCompiler` 拼装 `Z1–Z4`、裁剪零 `wall_s` `BoundedReceipt`（`<=4096 B`）、投射 `<=4` 张 `MediaRef` 变体并离散分桶遥测进 `Z4`；`apps/daemon` 装配 7 端口、注入共享 `CapabilityGateway` 并隔离 `estop-fastpath.ts`。 | **`INV-1`** · L0 仅依赖 `contracts` 与注入时间。**`INV-6`** · `Z1`/`Z2` 无时间戳（`Z2` 按 `memory_id` 排序），回执剥离 `wall_s`。 |
| **03 · 运行治理与零密钥网关** | 口头提示拦不住越权；脚本绕过铁笼或偷读宿主私密目录；旧工人复活覆盖新写手。 | 共享 `CapabilityGateway` 串行穿透四关（`Exposure+Mandate` → 退出码 2 `PreToolUse` → 权威栅栏+流前预扣 → `40/4/8` 熔断记 `parent_call_id`）；单机 `clean_proc` 套 OS 沙箱（`sandbox-exec` / `bwrap+Landlock` 禁读 `~/.oh` 与 `~/.ssh`，不可用返 `403` 仅留 `monty` 与两元 CLI）；配额路由按指纹冷却 `429`；DMZ `oh-egress-proxy` 查权威栅栏并在 `E-Stop` 后秒拒 `409`。 | **`INV-2`** · 密钥仅留代理内存，本地脚本必套 OS 沙箱。**`INV-3`** · 旧栅栏 `409`，失联 `503 fail-closed`，换棒与切档先 `SIGKILL` 排空。**`INV-8`** · 子调用全穿透。 |
| **04 · 隔离执行沙箱** | 控制面托管子进程会在滚发时杀任务；沙箱直连数据库放大失陷影响面。 | 工人持短期租约执行授权单步；约 4 MB 零密钥 Go 守护 `oh-sidecar` 用环形缓冲保活终端，经 `mTLS` 回传显式结构化终端状态帧（免正则抓屏），承载双向 `RunCodeBatch` + 4B 大端 `JsonChannel` 子调用流及 `PolicyProcesses` `SIGKILL` 排空守护；大对象仅用 60 秒单对象预签名 URL。 | **`INV-2`** · 沙箱零长期密钥、零直连数据库或对象存储凭证；控制面滚发不杀在跑命令。 |
| **05 · 持久化账本与血缘存储底座** | 会话断线即丢；原始媒体撑爆账本；无锚点记忆重构后投毒；插件裸 DDL 毁库。 | 权威事务状态账本含 **16 张同构表**（SQLite WAL / PostgreSQL 16，显式 `NOT NULL` 主键），涵盖游标先行同事务 `state_handles`、代次绑定 `effector_leases`、带校验和 `schema_migrations`（本地非软链 `flock` + `BEGIN IMMEDIATE`；云端独立池 `pg_advisory_lock`）与 `plugin_state_records`。`MediaRef` 按魔数验 MIME `0440` 封存；记忆库启动复核 `base_sha`。 | **`INV-6`** · 超 4 KB 输出卸载至 `artifact://`（`wall_s` 仅写 `host_trace`）。**`INV-7`** · 仅过 V1–V3 事实进默认 `Z2`；插件禁跑核心表 DDL。 |
| **V · 独立洁净室验真区** | 写手自测掩盖假跑、同构用例与同家族盲区；可写判分脚本易被候选降低标准。 | 隔离工作树或无网只读 Pod 执行 V1 零词元闸门、盲写 V2 `SpecTester`（`403` 屏蔽 `impl_private` 域补丁/日志/媒体/句柄及 `swarm_board`）与跨家族 V3 `Reviewer`（登记 `DissentRecord`）；`locked_grader.py` 以 `:ro` 挂载 `evals/` 并核验控制面 `frozen_manifest.sha256`。 | **`INV-4`** · 写手与裁判物理隔离，未关闭 P0 阻断 `COMPLETED`。**`INV-7`** · 候选分支禁改判分基准。 |

<a id="orthogonality"></a>

### 为什么叫「正交」：层间解耦机制、三层扩展与四仓信任边界

**七个 Port 接口**全部定义在控制面的 `oh-core/packages/contracts` 中。`apps/daemon` 启动时按部署模式装配各接口的实现，并向本地与云端统一注入同一个共享 `CapabilityGateway`；`StorePort` 向插件投影受限 `PluginStatePort`，将插件持久化限制在跨任务配置与可重建派生缓存域内。架构图仅展示实际运行的子系统与物理存储底座，不出现 `*Port` 接口名。

| 端口 | 服务哪一层 | 核心职责 | 可替换实现 |
| --- | --- | --- | --- |
| `SurfacePort` | 01 · 接入层 | 归一化请求、验单次防重放签名、补齐增量事件、转发带外 `E-Stop` | `oh-ui-web`、`oh-ui-chatops` 或 `oh-ui-tui` |
| `RunnerPort` | 03 · 运行治理 | 映射 8 类钩子、选号路由、经共享 `CapabilityGateway` 启动回合 | 编程命令行（`oh cap`）或无头接口（`<=6` 原语） |
| `SandboxPort` | 03/04 · 执行面 | 隔离工作区、保存树游标、托管三档 `CodeMode` 槽与 `PolicyProcesses` 排空 | 本地工作树（OS 沙箱 `clean_proc` / `monty`）或云端 `oh-sidecar` |
| `StorePort`（含 `PluginStatePort`） | 05 · 账本层 | 16 表同构事务、游标先行 `state_handles`、加锁回退事务与双模前向迁移 | SQLite WAL（`flock`）或 PostgreSQL 16（独立咨询锁池）+ OSS |
| `ContextMemoryPort` | 05 · 记忆层 | 对照 `base_sha` 复核历史事实锚点并隔离失配项 | 本机 FTS5 或共享锚点索引 |
| `VerifierPort` | V · 洁净室 | 在写手工作树之外收集 V1–V3 证据并执行 `:ro` 锁死判分 | 隔离工作树或一次性无网验证实例 |
| `EffectorPort`（`v1.4`） | 03/04 · 独占目标 | 封闭 `OBSERVE`/`ACTUATE` 分类、代次绑定留行租约与无插件 `emergencyStop` | `NoopEffectorAdapter`、`LocalDeviceEffectorAdapter` 或 `RemoteLeasedEffectorAdapter` |

- **依赖防火墙**：`0 kernel` → `contracts`；`1 ContextCompiler` → `contracts`；`builtin-kit`（`CapabilityGateway`）→ `contracts`；`2 Adapters` → `contracts`（禁止跨端口互引或混引本地/云端包）；`plugin-host` 与插件仅获 `PluginStatePort`（禁跑核心表 DDL）；`estop-fastpath.ts` 硬禁导入 `RunnerPort`、LLM 或 `plugin-host`；`3 DMZ` → `oh-egress-proxy`（边车禁导代理代码）。
- **三层扩展**：**Port** 负责底座互斥替换；**Bridge** 是仓外独立进程（不限语言），经标准协议与超时熔断对接配额池、聊天端或既有索引；**Plugin** 按 `oh-plugins.lock` 摘要叠加领域技能、角色、钩子、零词元门禁与隔离迁移。
- **四个核心仓**：`oh-core`（无头控制面与命令行）、`oh-sandbox-plane`（`oh-sidecar`、`codebatch` 与独立部署的 `oh-egress-proxy`）、`oh-evals`（只读题集与 `locked_grader.py`）、`oh-deploy-gitops`（云端基础设施，含 `core` 迁移 `InitContainer`）。外部 UI、配额桥与插件均在四仓之外独立演进。

[精读五层全景、变更爆炸半径模拟器与四仓目录树](https://leo-good-staff.github.io/o-harness/?lang=zh#architecture)

## 02 · 三种部署形态与多机全链路

| 模式 | 执行位置 | 中断、切档或等待后的处理 |
| --- | --- | --- |
| `local` | 本机守护进程管理可信工作树、CLI 会话与 OS 沙箱 `clean_proc` / `monty` 槽（缺 OS 沙箱返 `403`）。 | 复用目录前先 `SIGKILL` 旧进程组并排空 `PolicyProcesses`。 |
| `hybrid-edge` | 配对节点主动 `wss://` 外连，源码、登录态与本地设备留在本机。 | 启用 `code_stay_local=true` 时进 `WAIT_LOCAL_NODE` 等待原设备上线；权威失联 `503 fail-closed`。 |
| `cloud` | 控制面向一次性沙箱签发短期租约，并建立双向 `RunCodeBatch` mTLS 流。 | 在新租约与新栅栏下恢复游标与 `state_handles`；`oh-egress-proxy` 阻断旧流量（`409`）。 |

- **边界不变量**：沙箱零长期密钥（`INV-2`）；代理与 `CapabilityGateway` 校验权威 `active_fencing_token`（旧租约 `409`、失联 `503 fail-closed`，`INV-3`）；`AWAITING_DECISION` 同事务先写 `cursors` 再写 `state_handles` 后销毁沙箱进 **0-Pod** 休眠，与会诊席位等点名的 `PARKED` 严格区分（`INV-5`）。
- **暂存双指针与 TTL**：`shadow_tree_sha` 还原代码树，`artifact://` 指向按角色鉴权的日志、报告与魔数校验 `MediaRef`（`kind='media'`，`0440` 封存）。活跃期全程锁存；终态后中间对象本地保留 **7 天**、云端保留 **14 天**，孤儿对象 **24 小时**清扫，显式晋升证据转入 `durable/` 永久保留。

[打开 26 节点多机拓扑图与三模模拟器](https://leo-good-staff.github.io/o-harness/?lang=zh#runtime)

## 03 · 核心工程机制深潜

- **三档协同与 `DRAINING_GEAR` 切档**：`Board` 并行排队、`Lead` 协调共享文件、`Swarm` 只读白板会诊并让空闲席位 `PARKED` 零词元等待。仅人类或 `Lead` 可在 `Mandate.allowed_gears` 内发起切档：排空当前步并 `SIGKILL` 排空 `PolicyProcesses`、封存 `shadow_tree_sha` → 精简 `GearSwitchReceipt` 写入 `Z4` → 同步递增 `gear_epoch` 与 `active_fencing_token` → 替换工具铁笼。
- **8 事件钩子总线与三道机械防线**：`session_start` → `turn_start` → `pre_tool_use` → `post_tool_use` → `pre_compact` → `subagent_stop` → `stop` → `session_end`。权威栅栏与流前预扣在 `turn_start` 之外 fail-closed 强制执行；CI（`dependency-cruiser` / `depguard`）、退出码 2 `PreToolUse`（解析异常同样拒放行）与 V1 机械复查构成三道代码防线。
- **双轨受控 `CodeMode` 与四关穿透（`v1.4`）**：外部 CLI 仅暴露两元命令（`oh cap search` / `oh cap call`），云端无头循环锁死 `<=6` 原语（增 `cap.search` 与 `code.batch`）。三档执行槽隔离纯计算（`monty`）、本地 OS 沙箱脚本（`clean_proc` 清敏感 env 并物理禁读 `~/.oh`/`~/.ssh`）与云端 `oh-sidecar`（双向 `RunCodeBatch` + 4B 大端 `JsonChannel` + `PolicyProcesses`）。每次 `oh.call` 串行穿透 `Exposure+Mandate` → 退出码 2 `PreToolUse` → 权威栅栏+流前预扣 → `40/4/8` 熔断（记 `parent_call_id`）。
- **定界短回执、`StateHandle` 与三类 `Dual Rewind` 屏障（`v1.4`）**：`BoundedReceipt` `<=4096 B` 且严禁带 `wall_s`（下沉 `host_trace`）；`oh artifact read` 扩充 `--tail` 与 `--grep`。`state_handles` 在同事务晚于 `cursors` 写入（四态鲜度，旧 `rev` 写返 `409 PRECONDITION_HANDLE_STALE`，分叉物化继承快照）。单写事务加锁读快照（PG `FOR UPDATE` / SQLite `BEGIN IMMEDIATE`）交 `L0 planDualRewind` 全序裁定：含任一已发（`SENT`）Class C 或任意类别 `IN_FLIGHT`/`INDETERMINATE` 立即 `ROLLBACK`（零写入、不耗 `nonce`）返 `409 REWIND_BARRIER_CROSSED`；即使持有效 `confirm_forward_replan`，只要 `IN_FLIGHT>0` 仍整笔回滚拒 `409`。所有获准路径（含已发 C 与待发 C 混合且 `IN_FLIGHT==0` 时的向前重规划分叉）均须核对取消集合与 `expectedPendingIds` 完全相等（缺项整笔回滚重判），仅无硬屏障下已确认 `SENT` 的 Class B 倒序入队幂等补偿。
- **`MediaRef`、独占 `EffectorPort` 与两阶段带外 `E-Stop`（`v1.4`）**：严禁原始媒体/Base64 进 `events` 或 JSONL；魔数验 MIME 封存，`Z4` 活动窗内联 `<=4` 张变体（滑出降级 URI + `summary_alt`），支持 `media.crop`，遥测离散分桶进 `Z4`。`EffectorPort` 100% 封闭互斥标 `OBSERVE`/`ACTUATE`（默认 `actuate_enabled: false`，未探测标 `UNVERIFIED` 锁 `423`），绑定 `effectorFencingToken` + `runFencingToken`，条件释放同时匹配 `(effector_id, holder_run_id, fencing_token)` 三条件并将 `expires_at_ms=0` 与 `actuate_enabled=false`（SQLite `0`）一并清零且绝不删行。`/estop` 与 `oh estop` 绕过 LLM 与全部插件：阶段 1 落 `ESTOP_TOMBSTONE`、同步递增双栅栏并清零有效期与致动开关、立置 `ESTOP_INTERRUPTED`；阶段 2 可重入直调 `emergencyStop`，仅 `stop_confirmed===true` 报 `200`（否则 `504 ESTOP_UNCONFIRMED`）。
- **双模带校验和前向迁移与 `PluginStatePort`（`v1.4`）**：`schema_migrations` 分域跟踪 `'core'` 与大小写敏感 `'plugin:<id>'`（绑 `oh-plugins.lock`）；启动重算 `checksum_sha256`，失配绝不覆写已 `APPLIED` 原行（报 `500 MIGRATION_CHECKSUM_MISMATCH`）；本地非软链 `flock` + `BEGIN IMMEDIATE`，云端独立池 `pg_advisory_lock(hashtext('oh_migrate:' || scope))` 并遵循 Expand-and-Contract。`plugin_state_records` 仅存跨任务插件配置与可重建缓存；`core` 拒启 `/readyz=503`，单插件隔离为 `DEGRADED_MIGRATION_FAILED`。
- **上下文、记忆结晶与洁净室**：`Z1`/`Z2` 无时间戳冻结（`INV-6`），超 4 KB 输出卸载至 `artifact://`；重复返工按「笔记 → 技能 → `:ro` `locked_grader.py` 零词元门禁」结晶（`INV-7`）；V1–V3 物理隔离写手与裁判（`INV-4`）。

[查看钩子总线、四大 v1.4 机制与三道防线](https://leo-good-staff.github.io/o-harness/?lang=zh#capabilities)

## 04 · 数据模型、状态机与开放契约

- **16 张同构表**（SQLite WAL 与 PostgreSQL 16 共享，单列主键显式 `NOT NULL`）：`tasks`、`mandates`、`edge_nodes`、`runs`、`events`（含 `parent_call_id`）、`outbox_effects`（含 `reversibility_class`、`compensate_op_json`）、`leases`、`budget_ledger`、`cursors`、`artifacts`（`kind='media'`、`media_type`、`summary_alt`）、`memory_anchors`、`dissent_records`、**`state_handles`**（外键至 `cursors`）、**`effector_leases`**、**`schema_migrations`**（`substr(scope,1,7)='plugin:' AND length(scope)>7`）与 **`plugin_state_records`**。
- **状态机对齐**：`CREATED → LEASED → RUNNING → VERIFYING → COMPLETED`。`AWAITING_DECISION` 有效批准后恢复 `RUNNING`，超时进 `CANCELLED`（无 `AWAITING_DECISION → COMPLETED` 直达边）。任一非终态可经 `planDualRewind` 进 `REWINDING`；阶段 1 带外 `E-Stop` 直接将运行锁入急停终态 **`ESTOP_INTERRUPTED`**。
- **两套内部开放契约**（均由 `o-harness` 内部定义，非外部行业标准）：**OH Surface API v1**（**7 端点**，含 `POST /v1/surface/effectors/{effector_id}/estop`）搭配 `oh cap/estop/migrate` 命令行，以及 **OH Quota Bridge API v1**（`selectSlot`、`reportOutcome`、`getPoolSnapshot`）。
- **7 × 8 可见性墙**（`V2 SpecTester` 读取 `impl_private` 补丁/日志、`impl_private` 域下的 `media` 与 `state_handles`，以及 `swarm_board` 返回 `403`）、**17 项确定性错误码**（`401`–`504`）及 **12 条交互链路**（覆盖任务准入、`CodeMode` 子调用穿透、带外 `E-Stop` / 三类屏障与双模前向迁移）。

[浏览状态机、16 表 SQL、接口、可见性矩阵与 12 条链路](https://leo-good-staff.github.io/o-harness/?lang=zh#contracts)

## 05 · 分期路线、横向对比与工程代价

1. **一期 — 单机 16 表内核与回退屏障**：建仓首日落地 `schema_migrations` + `PluginStatePort`、16 表 `SqliteWalStore`、`BoundedReceipt` + `StateHandle` + 三类 `Dual Rewind` 屏障、两元 `oh cap` 四关穿透、`DRAINING_GEAR` 与 `NoopEffectorAdapter`。
2. **二期 — 洁净室、`MediaRef` 与血缘锚点**：补齐盲写 V2、跨家族 V3 `Reviewer`、魔数 `MediaRef`（活动窗 `<=4` 张、`media.crop`）、7×8 可见性墙与 AST 归一化 `AnchorProvenance` 标旧实测。
3. **三期 — 云端零密钥沙箱与真实效应器**：交付 `oh-sandbox-plane`（4B `JsonChannel`、`PolicyProcesses`、可选 `monty`、`oh-egress-proxy`）、PG 咨询锁 `InitContainer`、真实 `EffectorPort` 适配与手机单卡带外 `E-Stop`。

| 方案 | 控制与交接 | 防线与隔离 | 上下文与记忆 | 适用场景与代价 |
| --- | --- | --- | --- | --- |
| 单 CLI 包装壳 | 本机会话持有文件与对话，换棒靠手工快照 | 提示词约束与本机权限 | 单一长对话，压缩易丢精确报错 | 上手最快，不耐受并发与不可信代码 |
| 图编排 SDK | 应用进程内手写 DAG 与状态图 | 防线自写，默认共享密钥与库连接 | 提示词与缓存前缀自行维护 | 适合定制流程，租约/洁净室/双撤回需自建 |
| 云端单体 Agent | 托管服务捆绑队列、会话与容器 | 密钥与判分常共处同一仓库或信任域 | 向量记忆通常缺 `base_sha` 复核 | 开箱即用，难保源码留本地与底座替换 |
| **`o-harness` v1.4** | 五层、7 端口、16 表绑定授权令、租约、双栅栏、游标与句柄 | CI 红线 + 退出码 2 铁笼 + `CodeMode` 四关 + 三类回退屏障 + V1–V3 + `:ro` 判分 + DMZ 代理 + 带外 `E-Stop` | `Z1`/`Z2` 稳前缀、零 `wall_s` 回执、`MediaRef`、`AnchorProvenance` | 可审计多智能体工程；代价是额外验收调用、失联硬停与两版本迁移清理 |

**诚实工程代价**：全档位运行 V1–V3 预计增加约 1.3–1.5 倍词元开销（微改按风险分级跳过 V2）；账本失联时主动阻断云端出向与子调用（`503`）换取不脑裂不透支；`code_stay_local` 下节点离线须等重连；未显式声明类别的外部副作用默认 Fail-Closed 按 Class C 拦截；发送急停指令不等同物理卸力（须等 `stop_confirmed===true`）；Expand-and-Contract 需额外保留旧列一个版本周期。所有延迟与成本指标仍属待实测设计目标。

[查看完整对比表与可检索词典](https://leo-good-staff.github.io/o-harness/?lang=zh#roadmap) · [MIT 许可证](LICENSE)
