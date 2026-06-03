# 变更治理：只有 current 才是运行真相

AI-native 项目很容易死在规则漂移，而不是模型能力。

典型症状：

- prompt 改了，但 validator 没改
- workflow 改了，但 summary 还按旧口径写
- 新规则生效了一半，旧逻辑还在 fallback 里偷偷活着

## 核心原则

没有进入 current 的规则不存在。
已被替换或废弃的规则不得影响任何执行。

## 推荐结构

```text
contracts/
  system/current.yaml
  workflows/{id}/current.yaml
  accounts/{id}/current.yaml

changes/
  proposed/
  applied/
  rejected/
```

如果项目规模没这么大，也可以简化，但必须保留两个语义：

- 当前生效规则是什么
- 这次变更是什么

## 四种变更操作

所有调整只允许通过四种操作进入 current：

- `append`
- `replace`
- `constrain`
- `deprecate`

不要一边说“先兼容”，一边把新旧规则都留在 runtime 路径里。

## 变更记录最小格式

```yaml
change_id: 2026-05-11-xxx
target: system
operation: replace
reason: 为什么改
old_rule: 旧规则是什么
new_rule: 新规则是什么
status: proposed
```

状态流转建议：

- `proposed`
- `accepted`
- `applied`
- `rejected`

## 执行前强制检查

每次运行前至少确认：

- 只有一个 current truth surface
- 没有未处理冲突
- prompt / validator / workflow / config 一致
- 本次任务没有绕过 current

任一失败，先收敛合同，再继续执行。

## 隔离规则

把不同层面的信息放到该放的位置：

- 账号偏好，只进账号合同
- 系统能力，只定义边界，不内置账号口味
- 单次任务要求，只进本次输入，不直接写入长期合同

## 迁移窗口

如果确实需要短暂并存：

- 明确旧入口是什么
- 明确新入口是什么
- 明确截止时间
- 到期强制关闭旧入口

迁移窗口应被视为临时风险，而不是默认长期结构。
