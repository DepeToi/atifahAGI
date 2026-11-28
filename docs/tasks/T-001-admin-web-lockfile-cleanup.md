---
id: T-001
title: 管理后台 根目录空壳锁文件清理
status: done
implementer: codebuddy
created: 2026-11-29
updated: 2026-11-29
status_reason: PR #7 已合并、CI 全绿、验收标准满足；维护者授权批量收口（明确豁免 Codex 评审）
contract_baseline: arch-baseline-v0.1
related_adr: []
---

# T-001 管理后台 根目录空壳锁文件清理

## 1. 目标与非目标

- 一句话目标：删除 `atifah-admin-web/package-lock.json`（95 字节空壳，`packages` 为空对象）。
- 业务背景：治理审计发现该文件疑似误在模块根目录执行 `npm install` 的产物，与 `frontend/package-lock.json` 重名，会误导在模块根安装依赖得到空依赖树。
- 关联需求 / Issue：无（来自全面检查报告 P2 清单）。
- 关联 ADR：无（无架构取舍）。
- 明确不做：不改动 `frontend/package-lock.json`（真实锁文件）；不改任何构建脚本与 CI 配置。

## 2. 上下文与必读（只列路径）

- 规则：`AGENTS.md`、`docs/rules/git-workflow.md`、`atifah-admin-web/frontend/AGENTS.md`
- 契约：无（纯仓库卫生，无接口/DDL/事件变更）
- 现有实现 / 测试：`.github/workflows/ci.yml` 中 `cache-dependency-path: atifah-admin-web/frontend/package-lock.json`（确认根壳文件无消费方）

## 3. 变更范围

### 允许修改

```text
atifah-admin-web/package-lock.json
docs/tasks/T-001-admin-web-lockfile-cleanup.md
```

> 任务包自身仅 front matter；锁文件为整文件删除。

### 禁止修改

```text
docs/contracts/**
docs/rules/**
docs/adr/**
atifah-admin-web/frontend/**
根 pom.xml
atifah-common/**
其他服务/**
```

## 4. 实现要点

- 入口 / 分层：不涉及（无代码变更）。
- 关键流程：`git rm atifah-admin-web/package-lock.json`，与状态流转同一提交。
- 错误处理：不涉及。
- 幂等 / 并发：不涉及。
- 缓存 / 消息（如涉及）：不涉及。

## 5. 验收标准（可验证）

- [ ] `atifah-admin-web/package-lock.json` 在仓库中不存在（`git ls-files` 零命中）。
- [ ] `atifah-admin-web/frontend/package-lock.json` 保持不变。
- [ ] CI frontend job 通过（`npm ci` + `npm run build`，证明真实锁文件链路完好）。

## 6. 测试与自检

- 验证级别：C（定义见 `docs/review/standards.md` §4；纯文件删除，风险极低）
- [ ] 单元测试覆盖：不涉及。
- [ ] 成功 / 失败 / 边界用例：不涉及。
- [ ] 如涉及 MQ / 缓存：不涉及。
- [ ] 如涉及前端：`npm run type-check`、`npm run build`（CI frontend job 覆盖）。
- 自检命令：

```bash
git ls-files 'atifah-admin-web/package-lock.json'   # 应零输出
cd atifah-admin-web/frontend && npm run type-check   # 应通过（本地抽查）
```

## 7. 风险与回滚

- 风险：无——文件无任何脚本、CI 或文档消费方（`frontend/package-lock.json` 才是真实锁文件）。
- 回滚方式：revert 本 PR 恢复文件即可。
- 数据迁移影响：无。
