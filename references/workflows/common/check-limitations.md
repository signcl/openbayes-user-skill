# Check Limitations

Shared preflight for resource and entity limits. Run before any create or restart operation.

## Data Source

Query `party(id)` via `references/graphql-operations/common/load-party-context.graphql`.

`Party` is the unified identity type. Both `User` and `Org` are subtypes of `Party` and share the same `limitations` structure. When you already have a `username`, use `load-user-context.graphql`; when you have an `orgId`, use `load-org-context.graphql`. All three return the same `limitations` shape.

## Limitations Structure

```
party.limitations {
  quota { uploadSizeLimit }
  jobs { cacheCount }
  dataset { publicItem { current, limit }, privateItem { current, limit } }
  project { publicItem { current, limit }, privateItem { current, limit } }
  resources [{ key, value { current, limit, freeCount } }]
  gpus [{ key, value { current, limit } }]
  unfinishedSnapshots { current, limit }
}
```

## Resource Parallel Limit (compute + serving)

Applies to: `create-job`, `restart-job`, `create-serving`, `create-serving-version`

Check `limitations.resources` for the selected resource name:

- Find the entry where `key` matches the selected resource (e.g., `rtx-4090`).
- If `freeCount == 0` (or `current >= limit`) -> blocked.
- User-facing message: "资源 X 超出个人限制".

Distinguish this from the **cluster** limit error "资源 [X] 超出集群限制" (en:
"Resource [X] exceeds cluster limit"): that one means the cluster itself has no
free slots for the resource — capacity is consumed across all tenants, not by
this user alone. It is not fixable from the user's side: explain that the
cluster is currently full and the only options are waiting and retrying later,
or choosing a different resource type. Do not tell the user to raise their
quota — quota is not the blocker there.

Also check `limitations.gpus` for the corresponding GPU type:

- Find the entry where `key` matches the GPU type.
- If `current >= limit` -> blocked.

## Funding gate (metered resources)

Applies to any metered (GPU) create/restart on compute and serving:
`create-job`, `restart-job`, `create-serving`, `create-serving-version`,
`restart-serving`, `update-serving-version`. The server validates funding
against the **job/serving owner's** account: org-owned operations check the
org's account, not your whoami wallet — don't apply the personal gate there.

**Four funding paths, any one suffices**:

1. an active container subscription for that job — a stopped workspace
   keeps its subscription until the time window ends, so it reopens fine;
2. subscription minutes for the resource (`quota.computationQuota`,
   e.g. "10 h of rtx-5090");
3. shared quota covering the resource;
4. `account.balance > 0`.

When all four are empty the operation is rejected with 「资源 [X] 无算力
额度」. Gate on your side: **check paths 1–3 before declaring a blocked
user** — debt (`debtMoney.amount > 0`) only kills path 4, so an indebted
user can still restart a workspace with an active subscription or start a
job funded by quota minutes or shared quota. Wallet-funded and in debt →
report the amount and stop; do not retry with different parameters; only
the user can fix it (充值 or switch account).

The catalog flag (`affordable`, create-job Gate 1) covers paths 2–4 only —
it has no job id, so path 1 is invisible to it. Quota minutes therefore
show `affordable: true` even in debt, but a stopped workspace funded by an
active subscription can still show `affordable: false`: for restarts a
false flag is not a block, check path 1 before answering.

Measured anchor (2026-11-04): a debt account with no quota minutes showed
`affordable: false` across the whole GPU catalog.

## Workspace Hours (removed)

`limitations.jobs.workspaceAvailableHours` was removed from the server
schema and from every shipped operation in this repo. It was never a gate —
do not consult it in feasibility judgments, and do not expect it in
responses (older snapshots may still contain a stale value).

## Dataset Count Limit (dataset)

Applies to: `create-dataset`

Check `limitations.dataset`:

- For public datasets: if `publicItem.current >= publicItem.limit` -> blocked.
- For private datasets: if `privateItem.current >= privateItem.limit` -> blocked.

## Project Count Limit (compute)

Applies to: `create-project`

Check `limitations.project`:

- For public projects: if `publicItem.current >= publicItem.limit` -> blocked.
- For private projects: if `privateItem.current >= privateItem.limit` -> blocked.

## Failure Translation

Translate limit violations into product language:

- Resource parallel limit: "资源 X 超出个人限制" (resource X exceeds personal limit)
- GPU parallel limit: "GPU 类型 X 超出个人限制"
- Dataset count: "数据集数量已达上限"
- Project count: "项目数量已达上限"

One related message is **not** derivable from `limitations` and only appears as a
server-side error on create/restart: "资源 [X] 超出集群限制" (Resource [X] exceeds
cluster limit). Translate it as cluster-wide capacity exhaustion — see the
distinction in "Resource Parallel Limit" above: advise waiting and retrying or
switching resource type, and do not suggest raising quota.

Two more server-side error strings are not covered by the table above:

- 「资源 [X] 无算力额度」 — the wording suggests a quota figure, but it means **no
  funding path**: none of the four — active subscription for that job,
  subscription minutes for the resource, shared quota, positive balance
  (checked against the job owner's account, org included). Diagnose those
  four in order before declaring the user blocked (see "Funding gate" above).
- 「plan 类别不匹配」 — the `planId` sent is not a container time-boxed plan for
  that resource: only `CONTAINER_TIME_BOXED_COMPUTATION` plans whose own
  resource matches the target resource are accepted; a unit-computation plan
  (自动扣费) always fails here. A normal-balance user needs no `planId` at all
  (see `compute/restart-job.md` → Payload Shape).

Always present the specific limit values (`current`/`limit`) so the user can understand the gap.

## 裁剪示例：只问"我还剩多少 GPU 分钟 / 存储"

完整 `whoami`（`references/graphql-operations/common/whoami.graphql`）一次拉账号上下文 20+ 字段（昵称、组织、订阅、limitations、quota、运行中 job 列表等），inline 返回约 3 KB，常被下游 `head -c` / `jq` 截断造成解析失败。只问配额剩余时用裁剪版：

```bash
bash <skill-dir>/scripts/run_graphql.sh --vendor openbayes \
  --query 'query{ me{ quota{ storageQuota{ remainMegaBytes totalMegaBytes } computationQuota{ key value{ availableMinutes } } } } }'
```

返回 < 200 字节，直接 inline 即可，不需要 `--save-to-default`。裁剪通用约定见 `references/graphql-discipline.md`。
