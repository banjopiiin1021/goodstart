# 启动门模板

这些模板不是让 agent 机械填空。

它们的作用是：

- 固定最小必要骨架
- 防止漏项
- 防止每次启动项目时字段和判断顺序漂移

使用方式：

1. 复制或实例化对应模板到目标路径
2. 按当前项目改写内容
3. 删除不适用的说明文字和占位符
4. 保留核心判断结构，不要随意删掉启动门

如果现有仓库已经有更强的约定，优先扩展现有格式，而不是强行叠第二套模板。

## 模板清单

启动门：

- `specs-000-requirement-clarification.template.md`
- `specs-001-death-check.template.md`
- `specs-002-machine-goal.template.md`
- `specs-003-acceptance.template.md`
- `plans-000-mvp-scope.template.md`
- `adr-0000-first-path-decision.template.md`
- `workflows-000-sop-breakdown.template.md`

系统能力迭代：

- `contracts-system-current.template.yaml`
- `patterns-producer-capability-readme.template.md`

后两份用于 AI workflow、内容生产、报告生成、策略判断、推荐、检索规划等项目，防止后续需求修正退化成 validator / repair / fallback / UI / meta 补丁。
