---
version: v0.39.1
name: openbayes-user
description: "OpenBayes/HyperAI 个人资源管理：容器与任务（状态/日志/启停）、serving 部署与观测、数据集、公共教程与公开模型（浏览/克隆）、项目与组织、个人 API token（签发/查看 personal access token）、费用（余额/配额/流水）、容器内开发（ssh/Jupyter/端口映射/依赖/tmux/tensorboard）。在容器或 workspace 里把训练、服务、demo 跑起来、挂后台常驻、把产物写到 /output 或从 /input 读、看训练日志，都归本 skill。NOT for: 平台级 admin。job 或 workspace 的一次性状态、日志快照可由宿主内置读取直接回答，不必加载全文；需要领域规则（费用分析、配额解读、克隆/部署流程、容器内运行方式）时才加载。"
---

# OpenBayes User Skill

Manage personal OpenBayes resources via GraphQL.

## Capability Scope

| Area | Scope |
|---|---|
| Jobs / workspaces | CRUD、启停、重启、日志/状态/设置。Workspace 是 `Job` 子类型。 |
| Servings | CRUD、版本启停、日志/状态。 |
| Datasets | CRUD、上传、权限管理。 |
| Resource Tags | 读标签目录/策略，约束 Dataset / Project 标签更新与克隆流程。 |
| Public resources | 浏览公共数据集/模型/教程项目，备好绑定，克隆教程。 |
| Org self-management | 只读 orgs / 角色 / 邀请 / 成员 / 资源；mutation 留在 console。 |
| Personal access tokens | 自己签发 / 查看 / 吊销长期 API 凭据（PAT）。 |

`公共资源` / `公开资源` / open resources 等价，都进这一节。宽泛提问先列三类问用户选哪类再检索，别因"容器里没脚本"放弃真实查询；入口见 `references/workflows/common/explore-public-resources.md` 的 Entry 节。
Org 详情见 `references/concepts/org-management.md`。

## 凭据安全（硬性约束）

**唯一登录入口是 `run_graphql.sh --login --vendor <name>`。** 无 session 或认证失败时在同 profile 重新授权；不读历史 `.env.*`、不用导出 token 登录、不索要长期 token；session 与 pending 由客户端管理，Agent 不读写其内容、不回显。登录 / 自定义环境 / 退出 / 身份核对见 `references/runtime-setup.md`（授权后用 whoami 核对 username、roles、endpoint，身份变化先问用户）；首次登录后的上下文加载见 `references/workflows/common/bootstrap.md`。

**"给我个 token / 生成 API 凭据 / 吊销 token / 我有哪些 token"都是 PAT 管理操作，不是读文件。** 走 `references/workflows/common/manage-personal-access-token.md`——签发、查看、吊销是三件事，进去先分流，别把吊销当签发（PAT 只能给自己签，明文只返回一次，用 `--save-to` 落盘交付，不导入 skill 登录、绝不回显）。“我现在的 token 是什么值”同样取不到，只能验证有效性或重签。

## Documentation Mode

以下场景只用本地 references（免 token、免 bootstrap）：概念与平台能力说明、"什么是 workspace / job / 配额 / 余额"定义题、workflow / operation / 参数解释、排障建议与步骤整理、公共文档总结对比。

定义题不跑 `whoami.graphql` / introspection；只有真实账户状态、线上资源列表或写操作才进 execution mode。

## Execution Mode

真实读写线上资源时进入 execution mode。Bootstrap（whoami）**只在依赖用户上下文的操作前**执行；纯元数据查询直接发请求，省一次往返。

**要 bootstrap**：

- 创建 / 修改资源（create / restart 等）——要 `balance` / `quota` / `features` / `limitations` 预判可行性
- token 状态可疑（连续被服务端拒认证）——跑一次确认未过期、未锁定

**可以跳过**：

- runtime / resource catalog 等元数据查询；公开数据集 / 教程 / 模型浏览；按已知 ID 直读具体对象

查账户金额或需要 bootstrap 时：

1. **查当前余额或欠费（即使只问一项），或加载 bootstrap 上下文：直接用 `--query-file` 运行 `references/graphql-operations/common/whoami.graphql` 原模板，不裁剪、不手拼 `me`。**
2. 余额和欠费分别读取 `me.account.balance`、`me.account.debtMoney` 自带的 `amount` 和 `currency`。其他 bootstrap 场景按需读取 `username`、`roles`、`quota`、`limitations`、`orgs`，核对身份和账户状态。

详见 `references/workflows/common/bootstrap.md`；命令形态见 `references/runtime-setup.md`。

Bootstrap 返回的上下文应贯穿整个会话。

## Execution Model

Key rules:

- Your token only grants access to your own resources.
- 用户问"我在跑几个 job/workspace"＝只读列举 / 计数：query `party.jobs(status:[RUNNING,CREATED,QUEUED,CANCELLING])`，不要追问用户想干什么。
- **`mode == SANDBOX` 的 job 是 Agent 基础设施，默认对用户隐藏**：面向用户的 job 列举/计数（`load-my-jobs`、whoami、`project.jobs` 等）先剔除 SANDBOX 再展示且不提及隐藏；用户点名 sandbox 或给出其 id 时如实回答；`links.sandbox` 不作为访问链接展示。细则：`references/workflows/compute/list-jobs.md`。
- 用户侧 serving 读取用 `serving-read-overview` / `serving-read-version` / `serving-list`，绝不用 admin 全局 serving 操作。
- Confirm destructive writes. 不可恢复删除（dataset / serving 及版本 / job / project）是 **approval 档**（各删除模板的 `.vars.md`）。**批量 / 快速流程默认不删数据**：清理用 stop 等可逆动作或留给用户事后点名，开始时说一句；用户明确点名删时照常走审批。分档细则见 `references/graphql-discipline.md`「Mutation 确认分档」。用户说 workspace 在 `RUNNING` 却要 stop / restart 时先拒绝确认：可能中断正在跑的 shell / kernel / tmux / 下载 / 训练。
- `RUNNING` workspace guard：缺 `sandbox`、`/input*` 为空或绑定异常时只允许只读检查；需接管/独占确认或新建。
- 数据用结构化、可扫读的格式呈现。
- GraphQL-first：reads / mutations / 回读验证优先，UI 路径只在 GraphQL 走不通时考虑。
- **Mutation 返回 `data.<field> == null` 且无 GraphQL errors = 静默失败**：报告成功前必须回读，不要换参数重试指望 null 变值。见 `references/graphql-discipline.md`「Mutation 返回 null 且无 errors = 静默失败」。
- 创建 / 重启后的跟进优先用 GraphQL 返回的 `job.links.ssh` / `job.links.frontend` / `job.links.workspace`（`links.notebook` 是 `workspace` 的废弃别名），不要浏览器自动化。
- JupyterLab 入口 / 容器登录密码 / notebook 深链：构造任何 workspace URL 或回显 `Job.password` 前先读 `references/ui-links.md`（`Job.password` 三重身份与深链构造的权威细节在那里）。
- 浏览器 / devtools 工具只在用户明确要 UI 交互、点页面、截图时使用。
- 经 `links.ssh` 跑长命令遵循 `references/workflows/common/ssh-best-practice.md`。

## Container Development

本节覆盖以运行中容器为目标的开发（SSH 远程或容器内）；容器生命周期（创建/停止/重启/删除）走下文 Compute/Serving 工作流。

### Triggers — 看到这些信号必须先读 references

无论用户是中文还是英文表达，**只要会话进入"在某个 RUNNING job/workspace 内部干活"的语境，先读对应 reference，再回答**：

| 用户意图 / 触发词 | 必读 reference |
|---|---|
| 打开 jupyter / 打开 notebook / 进 lab / 浏览器打开 / "给我个链接" / 直接打开某个文件 / deep link | `references/ui-links.md`（`Job.password` = JupyterLab token = SSH 密码；`lab/tree/<rel>?token=` 深链构造） |
| 带我去 / 打开…页面 / 跳转 / 在 console 里打开某个列表或表单 | `references/console-navigation.md`（console 路由表与 navigate 工具约定；具体资源用 GraphQL link，section 页面用路由表） |
| 用户贴了任何 console URL（`/{ns}/containers/{id}`、`/{ns}/jobs/{id}`、`/public/...` 等）/ 给的是链接不是 id | **先查 `references/console-navigation.md` 的「URL → 资源解析表」**定 ID 类型与首查 query，勿把 URL 里的 id 直接当 jobId（containers 的 `{id}` 是 projectId） |
| ssh 进去 / ssh 密码 / 远程连接 / 我登不上去 / 长任务跑不掉 / tmux / 在 workspace 里运行程序 / 挂后台进程 / 启动 demo 或训练 | `references/workflows/common/workspace-runtime.md` + 同目录 `ssh-best-practice.md` + `container-dev-quickref.md` |
| 在容器里执行命令 / 读写容器文件 / 不想配 ssh / 用 HTTP 操作容器 / sandbox 接口 / 缺 sandbox 想重启 | `references/workflows/common/container-dev-quickref.md`「Sandbox HTTP API」（默认 SSH/scp，HTTP-only 场景才用 sandbox；**缺 sandbox 不重启**） |
| 装依赖 / pip / conda / uv / 持久化 / 重启后还在不在 | `references/workflows/common/container-dev-quickref.md`（持久化速查表：两类运行时持久化都走 `pip install --user`，落 `/output/.pylibs`；uv 运行时**别用 `uv pip --user`**（不支持），也别只为持久化建 venv）+ 按运行时读 `references/openbayes-docs/gear/conda.md`（Conda）或 `references/openbayes-docs/gear/uv.md`（uv，Ubuntu 24.04+） |
| 我跑起来了怎么打开 / 给我 demo 的网址 / gradio·web UI·LLM API 的链接 / 公网访问·在线访问 / auxiliary 是哪个 / demo 打不开·502·空白 | `references/workflows/compute/access-job-service.md`（8080 应用 ⇒ `links.auxiliary`，非 8080 ⇒ 对应端口 link；**别拼 URL，读 `links`**） |
| 调用 gradio 应用 / 用这个 gradio 帮我生成·跑一下 / call the gradio API / 把结果拿回来 / 这个 demo 的接口怎么调 | `references/workflows/compute/call-gradio-app.md`（探测 `/gradio_api/info` → 调用并取回产物；只想打开 URL 走上行） |
| 暴露端口 / port forward / 映射一个新端口 / 我的服务该监听哪个端口 | `references/workflows/compute/update-job-ports.md` + `references/graphql-operations/compute/update-job-ports.vars.md`（`ports` 整体替换；无特殊端口要求优先监听 `0.0.0.0:8080` 走 `links.auxiliary`；仅固定非 8080 端口需映射，字段 `name`；禁映射 8080） |
| `/output` / `/input*` / 工作空间满了/存储剩余0/无存储额度 / 写到哪里 / 容量 / 数据集挂载位置 | `references/workflows/common/storage-semantics.md` |
| tensorboard / 监控 / metrics | 概念与 UI：`references/openbayes-docs/gear/tensorboard.md` + `references/openbayes-docs/gear/metrics.md`；取指标数值（GPU/显存/利用率）：`references/graphql-operations/compute/job-metrics.graphql` |
| 容器间互相 ssh / 同一账号多容器协作 | `references/openbayes-docs/gear/internal-ssh.md` |
| 把 `/output` 里的产物缓存进 dataset / 重复下载太慢想存下来 / "怎么把模型挪到数据集" | `references/workflows/dataset/populate-version.md`（RW→RO 双重启、CLI 备选、反模式） |
| 下载模型 / model download / huggingface / modelscope / hf / ms / 怎么在容器下模型 | `references/workflows/dataset/download-model.md`（**先搜公共模型**，没收录才下载；vendor / 目的地 / 省钱策略与命令入口见该文件） |
| 上传本地代码到 workspace / 把本地脚本跑到 OpenBayes 上 / upload my train.py / 下载 checkpoint / 下载产物到本地 / end-to-end remote compute | `references/workflows/compute/run-experiment-end-to-end.md`（默认 SSH/scp；HTTP-only 场景可用 sandbox） |

不要凭印象回答：deprecated 名字、密码三重身份这类陷阱错一个用户就会卡住。

## Finance

### Triggers — 看到这些信号先读 references

| 用户意图 / 触发词 | 必读 reference |
|---|---|
| 为什么余额没了 / 钱花在哪 / 上个月花了多少 / 钱怎么扣的 / 没买东西为什么扣钱 / 帮我分析一下花费 | `references/workflows/finance/inspect-transactions.md`（费用分析） |
| 配额 / 额度还剩多少 / 还能跑多久 / 同时能开几个 / 提示超限 | **余额**=钱（`account.balance`）；**配额**=订阅算力时长与存储余量（`load-quota.graphql`）；**limitations**=各类上限，主要是同时能开几个（`references/workflows/common/check-limitations.md`，含超限报错翻译与个人/集群限制之分）。术语陷阱：`references/openbayes-docs/gear/limitation.md` 把 limitations 叫"配额限制"，别与配额混同。**算力 quota=0 ≠ 开不了**：那只是订阅分钟数用完，余额>0 且资源 `affordable: true` 即可按量启动，别据此答"不能用"或建议先充值订阅（`references/workflows/common/bootstrap.md`「quota ≠ capability」） |

## 分页列表（所有实体通用）

任何列表返回 `pageInfo` 时，先读 `references/graphql-discipline.md`「分页字段与计数」。`total` 是当前条件下的总个数；本页条数看 `data.length`，总页数按实际每页条数计算。覆盖所有实体与嵌套列表，不限于 job。

## Operation Discovery

不要凭记忆拼 GraphQL——schema 不在你的记忆里：可执行请求以 `references/graphql-operations/` 下的 operation 模板为准（schema 本身的参考是 `references/graphql/schema.graphql`）。发现一个操作应该花 1–2 步，不是 5 步：

1. **直奔目录**：按领域直接读 `references/graphql-operations/<area>/`（area：common / compute / serving / dataset / org），文件名自描述，通常不用搜就能选中。`skill_search` / 全文检索是**兜底**——只在真猜不出 area、或选中的 area 里翻不到对应 operation 时用，不是默认第一步。
2. **优先 `--query-file <技能目录内原模板的绝对路径>`**；执行前读 `references/graphql-discipline.md`「传参方式」。只读裁剪条件见下文 Field Trimming。
3. **发现一次，复用路径**：同一会话里不要重复检索同一个 operation；参数值没拿到之前不要用猜的值先跑一发。

结果报 `GRAPHQL_VALIDATION_FAILED` / `Unknown argument` / `Cannot query field` 时，**回去重读 operation 文件**，不要换个猜法重试。

## GraphQL Field Trimming

通用约定（`--query-file` vs `--query`、`--save-to-default` 描述符与 jq 用法、裁剪原则、字段命名陷阱、何时走完整模板）：见 `references/graphql-discipline.md`。两个裁剪工作示例（在跑 job 列表、只看配额）分别在 `references/workflows/compute/list-jobs.md` 与 `references/workflows/common/check-limitations.md`。

`party.jobs` / `project.jobs` 只做 status 过滤（无 `sort`/`orderBy`）；"最近停掉/活动"走 `party.projects(lastJobActiveAt DESC) → latestJob`，不要按 `endAt` 重排。详见 `references/workflows/compute/list-jobs.md`。

**召回 / 模糊检索**（"我最近有没有做 X 相关的"类问题）：见 `references/workflows/common/flexible-recall.md`——字面 `q` 查空 ≠ 不存在，做变体扩展与放宽后由模型语义筛。

## Core References

- GraphQL schema: `references/graphql/schema.graphql`
- GraphQL operations 目录（area：common / compute / serving / dataset / org）: `references/graphql-operations/`
- Workflow 目录（未逐一点到的文件在其中）: `references/workflows/`
- 资源可见性与组织权限概念: `references/concepts/resource-visibility.md`, `references/concepts/org-permissions.md`
- Gear 平台用户文档: `references/openbayes-docs/gear/`

## Serving Lifecycle Routing

`ServingVersion` 不可变——`runtime` / `resource` / `dataBindings` / `predictor` / `sourceCode` 在版本创建时定死，之后不可改。按用户意图而非表面动词选 workflow：

| User intent / 触发词 | Workflow | Mutation |
|---|---|---|
| serving 日志 / 实时日志 / 请求 502 / 查启动错误 | `references/workflows/serving/read-serving-logs.md`（历史 HTTP＋有界 WS 采样） | 只读 |
| 重启 serving / serving 被关了起回来 / restart cancelled version | `references/workflows/serving/restart-serving.md` | `updateServingVersion(input: { replica: <currentReplica> })` |
| workspace 改了想重新发版 / 升级 runtime / 换 resource / new serving version | `references/workflows/serving/create-serving-version.md` (with preflight) | `createServingVersion` |
| 调 replica / 扩缩容 | `references/workflows/serving/update-serving-version.md` | `updateServingVersion(input: { replica: <new> })` |
| 改 description | `references/workflows/serving/update-serving-version.md` | `updateServingVersion(input: { description: ... })` |
| 第一次部署一个 serving（已有调好的 source job，带 preflight） | `references/workflows/serving/create-serving.md` | `createServing` |
| 从零部署一个模型 / 下了个模型想做成 API / 部署 huggingface 模型 / 手上只有模型没有 job | `references/workflows/serving/build-serving-from-scratch.md`（编排：模型入库 → workspace 测通 `start.sh` → preflight → create。**默认先在 workspace 测**——serving 无 shell、冷启动、出错只有日志；非强制、不要求 source job，理由见该文件） | 见链路各步 |
| 停止一个 version | `references/workflows/serving/stop-serving-version.md` | `stopServingVersion` |
| 删除 version / 删除 serving | `references/workflows/serving/delete-serving-version.md` / `delete-serving.md` | `deleteServingVersion` / `deleteServing` |

⚠️ **restart ≠ new version**：restart 是同 `replica` 的 `updateServingVersion`（重新部署现有不可变版本）；为配置相同的重启新建 version 浪费版本号并破坏按版本钉住的监控。不确定时先问。

手拼 `ServingDataBindingInput`（create 流程）时字段名 **inverted relative to the schema**：`name` ＝ data reference（数据引用，形如 `owner/.../version` 或 `owner/jobs/.../output`），`path` ＝ mount path（容器内挂载路径，`/input*` 或 `/output`）。见 `references/workflows/serving/create-serving.md`。

## Compute Create Routing

**支持的 job mode 只有 `WORKSPACE` 和 `TASK`**（本包权威声明，其他文件只做指引）：`VIRTUAL_MACHINE` / `BATCH_*` / `WORKSPACE_SNAPSHOT` 一律不作为创建选项暴露，不因点名"虚拟机"拼 payload，失败时也不退到它们，用户明确要时如实说明不支持。例外：克隆公开教程遇最新版为快照，按克隆教程工作流以 `mode: WORKSPACE` 复刻。`SANDBOX` 是 Agent 内部基础设施（见上文隐藏规则），**任何情况下不替用户创建**，点名要建只说明是平台内部机制。

create 流程优先用 mode 专属 workflow：

- Create workspace: `references/workflows/compute/create-workspace.md`（空账号只说想试试、跑个notebook时，先推荐克隆公开教程）
- Create task: `references/workflows/compute/create-task.md`

`create-job.md` 只作 mode 不明时的兼容回退。

两个 create 流程支持同一 project 快捷方式：给 `projectId` 时校验 `project.canCreateJob` 后作为已有目标；只给 `projectName` 时作为「建 project + 建 job」快捷方式；写流程不按名字静默解析/复用已有 project（细则见 `references/workflows/compute/create-job.md`）。

## Resource Tag Routing

Policy: `references/concepts/resource-tags.md`.

| 用户意图 | 路由 |
|---|---|
| 查看标签目录 / 分配能力 | `references/workflows/common/list-resource-tags.md` |
| 更新 Dataset 标签 | `references/workflows/dataset/update-dataset-info.md` |
| 更新 Project 标签 | `references/workflows/compute/update-project-tags.md` |
| 克隆教程 | `references/workflows/compute/clone-tutorial.md` |
| `projectName` 建 Project + Job | `references/workflows/compute/create-project.md` → `references/workflows/compute/create-job.md` |

### Runtime catalog 路由

`common/` 下三份 runtime catalog 模板都查同一个 `normalClusterRuntimes`，只差 `runtimeType` 默认值，按下表选，**不要展开三份比较**：

| 场景 | 模板 | 备注 |
|------|------|------|
| 容器 task / workspace | `common/load-job-runtime-catalog.graphql` | 传 `runtimeType: [CONTAINER]`，按需加 RDMA 等 `labels` |
| 诊断 / 复查（不预限类型）| `common/load-runtime-catalog.graphql` | 默认 `[CONTAINER, VM]`；restart / preflight / debug 等"runtime 还在不在"场景 |

## 环境配置与执行命令

首次登录（浏览器授权与一次性码兑换）、`run_graphql.sh` 命令形态、输出契约（成功 stdout=`data`、失败 stderr+非零 exit、`--envelope` 排障）统一见 `references/runtime-setup.md`——**执行第一条 GraphQL 命令前先读它**。要点：mutation 必须带 `--confirm-mutation-target "<vendor>:<endpoint-of-current-env>"`（值随环境变化，**不要硬编码**，取值见 `references/graphql-discipline.md`「Mutation 二次确认目标」）；未登录时发起两段式授权，兑换后核对 whoami 继续原任务，不索要或代填长期 token。
