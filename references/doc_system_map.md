# AI Native 项目文档地图

这份文档回答一个问题：
什么信息该落到哪里，才不会让项目真相散落在聊天记录、提交备注和半成品脚本里。

## 推荐目录

```text
CLAUDE.md
AGENTS.md
specs/
plans/
adr/
skills/
workflows/
tests/
guides/
logs/
runtime/
  runs/
summary/
changelog/
bugfix-notes/
changes/
memory/
```

如果仓库已有稳定约定，可以映射到现有目录，但不要新旧并行。

如果仓库尚未沉淀固定格式，优先从 `references/templates/` 实例化这些启动门文件，再按项目改写内容。

## 顶层行为合同

### `CLAUDE.md`

适合放：

- 项目级 AI 行为合同
- 语言偏好
- 权限边界
- 不可接受行为
- 验证标准
- no-silent-downgrade 规则

### `AGENTS.md`

适合放：

- 多 agent 或当前工作区的执行准则
- 工具使用偏好
- 本地仓库工作方法
- 何时必须停下
- 何时必须验证

如果宿主环境只读取一个文件，就把这两类内容合并，但要保留“行为合同”和“工作方法”的区分。

## 需求和计划

### `specs/`

放长期有效的需求真相：

- 项目目标
- 用户与操作人
- 输入输出合同
- 范围和非范围
- 成功标准
- 失败标准
- 停止条件
- 人工审核条件

建议文件：

- `specs/000-requirement-clarification.md`
- `specs/001-death-check.md`
- `specs/002-machine-goal.md`
- `specs/001-project-charter.md`
- `specs/002-runtime-contract.md`
- `specs/003-acceptance.md`

### `plans/`

放阶段性执行方案：

- 实施分期
- 当前迭代目标
- 风险和依赖
- 验证顺序
- 发布节奏

建议文件：

- `plans/000-mvp-scope.md`
- `plans/001-bootstrap-plan.md`
- `plans/002-iteration-plan.md`

## 架构决策

### `adr/`

ADR 不是“架构说明书全集”。
它只记录那些未来会被反复追问“为什么这么做”的决策。

常见主题：

- 单一入口怎么定义
- 为什么选这个技术栈
- 为什么要状态快照
- 为什么允许这个 fallback，不允许另一个
- MCP/A2A 是否纳入
- 为什么日志和 trace 这么设计

建议命名：

- `adr/0000-first-path-decision.md`
- `adr/0001-system-shape.md`
- `adr/0002-runtime-manifest.md`
- `adr/0003-observability-and-recovery.md`

## 执行编排

### `skills/`

放可复用的 agent 工作方法。
重点是“何时触发”和“怎么执行”。

### `workflows/`

放项目内部流程真相。
重点是“这个系统有哪些阶段/节点，每一步做什么，输出什么，失败怎么办”。

适合写：

- 启动门 / 死亡检查后的 SOP 拆解
- 调查流程
- 实现流程
- 验证流程
- PR / 发布流程
- 故障修复流程

## 验证、接口、指南、日志

### `tests/`

放：

- golden samples
- smoke tests
- contract tests
- interface tests
- regression tests

### `guides/`

放：

- operator SOP
- runbook
- 恢复续跑说明
- 常见故障处理

### `logs/`

放：

- 日志字段约定
- trace id 约定
- 告警规则
- 成本与耗时观测口径

### `runtime/runs/`

放每次运行的状态快照和中间产物索引。

最低建议：

- `run_id`
- `task_id`
- `status`
- `current_step`
- `total_steps`
- `step_results`
- `created_at`
- `updated_at`
- `trace_id`
- `manifest`

## 复盘沉淀

### `summary/`

放阶段总结、当前状态快照、实施纪要。

### `changelog/`

放对外或对团队重要的变化记录。

### `bugfix-notes/`

放结构化问题修复记录：

- trigger pattern
- root cause
- corrective action
- validated method

这类文件的作用不是记流水账，而是防止同类错误第二次再踩。

### `memory/`

如果项目有长期记忆层，适合放：

- memory index
- project status snapshots
- lessons learned
- compressed retrieval notes

这里的重点不是存全部历史。
而是为“最小必要上下文命中”提供索引和压缩结果。

## 变更治理

### `changes/`

适合放：

- `proposed/`
- `applied/`
- `rejected/`

如果项目存在 prompt / validator / workflow / account config 漂移风险，就不要只靠 git diff 作为真相来源。
把“当前生效规则”和“本次变更是什么”拆开。
