# 0002. 契约首次冻结 arch-baseline-v0.1

- 状态：已采纳
- 日期：2026-11-29
- 决策人：人类维护者

## 背景

`docs/contracts/` 下已存在一批成形契约（接口总纲 `api-conventions.md`、auth-service 的 `openapi/auth-service.yaml` 与 `db/auth-service.sql`），内容已通过 `docs/contracts/README.md` §4 冻结检查清单（请求/响应示例、错误码与鉴权要求、`Idempotency-Key` 声明、DDL 主键/唯一索引/审计字段/字符集/加密脱敏标注均齐备），并与已实现的 auth-service 代码一致。

但仓库尚无任何 `arch-baseline-*` 标签（首次提交一次性导入，未走冻结流程），按 DOC-01 首次冻结必须先有 ADR，导致：

- 契约按口径只能视为"未冻结草案"，`docs/contracts/README.md` §3 与 `AGENTS.md` §5 的冻结描述被误读为既有事实；
- Feature 任务包的 DoR（`contract_baseline` 必须指向存在且为 `main` 祖先的标签，`docs/tasks/README.md` §4）不可满足，CI task 门禁会拒绝任何 Feature PR，Feature 流程无法点火。

约束：本次冻结必须不夹带任何契约内容变更（纯状态决策）；ADR-0001 上线残留项（打标 → 分支保护 → `status-batch` 标签）尚未执行，本 ADR 是其打标步骤的 DOC-01 前置依据。

## 决策

- 将下列现存契约冻结为基线 `arch-baseline-v0.1`：
  - `docs/contracts/api-conventions.md`（接口总纲：响应、错误码、鉴权、分页、幂等、脱敏）；
  - `docs/contracts/openapi/auth-service.yaml`（注册 / 登录 / 刷新 / 登出四接口）；
  - `docs/contracts/db/auth-service.sql`（`t_auth_account`、`t_auth_refresh_token` 逻辑 Schema）。
- `_template.yaml` / `_template.sql` / `_template.md` 以 `_` 开头，按 `docs/contracts/README.md` §1 不视为已冻结契约，不在冻结范围。
- 骨架服务（user/mood/analysis/community/content/message/growth/stats/admin）暂无契约文件，不冻结；各自契约随对应 Feature 的架构阶段另行产出并按 DOC-01 分级评审。
- 执行顺序：本 ADR 与 `docs/contracts/README.md` 的冻结记录表合并入 `main` 后，由维护者在 `main` 打 `arch-baseline-v0.1` 标签并推送，随后继续 ADR-0001 遗留清单（分支保护、`gh label create status-batch`）。
- 明确不做：不借本次冻结修改任何契约内容；不一次性补全 9 个服务的契约。

## 备选方案

| 方案 | 优点 | 缺点 | 结论 |
| --- | --- | --- | --- |
| A. 不出 ADR 直接打标签 | 少一个 PR | 违反 DOC-01（首次冻结必须先有 ADR），治理流程自破 | 否决 |
| B. 先补全 9 个服务契约再统一冻结 | 一次冻结覆盖全量 | 骨架服务无实现、无消费方，契约必然空转返工；点火周期被无限拉长 | 否决 |
| C. 仅冻结现存契约，随实现逐服务冻结 | 与实现进度同步、契约真实可用；DoR 立即可满足 | 后续每个服务首次冻结各需一次契约 PR | 采纳 |

## 影响

- 正面：Feature 任务包 DoR 可满足，Feature 流程点火；契约从草案变为唯一依据（优先级高于实现代码）；CI task 门禁的基线校验开始有意义。
- 负面 / 代价：上述契约的任何变更从此必须走单独契约 PR 并按 DOC-01 分级；auth-service 契约若发现错误需走兼容/破坏性变更流程，不能再就地修改。
- 需要同步修改的文档与代码：`docs/adr/README.md` 索引新增本条；`docs/contracts/README.md` §3 末尾新增「冻结记录」对照表（基线与决策 ADR 的唯一映射，不在正文散写引用）。无代码、配置与数据影响。
- 回滚方式：无 Feature 任务包引用该标签前，删除标签即回到草案状态；本 ADR 标记已废弃。已产生依赖后回滚需评估存量任务包并出新 ADR。

## 关联

- 相关契约：`docs/contracts/README.md`、`docs/contracts/api-conventions.md`、`docs/contracts/openapi/auth-service.yaml`、`docs/contracts/db/auth-service.sql`
- 相关任务包：无（本 ADR 为基线状态决策，无 Feature 任务）
- 替代 / 被替代的 ADR：无；与 ADR-0001 R3（契约冻结机制）配套，是其"上线残留项"打标步骤的执行依据
