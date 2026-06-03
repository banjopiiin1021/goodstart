# 上下文装载与压缩

这份文档回答三个问题：

1. 为什么不能让 AI “记住全部”
2. 项目应该怎样装载最小必要上下文
3. `insert-then-compress` 子 agent 应该怎样工作

## 1. 不是记住全部，而是命中最小必要上下文

AI-native 系统的常见错误不是“上下文太少”。
更常见的是“什么都塞进去，结果注意力被冲散”。

默认原则：

- 先索引，再命中
- 先最小集，再补充
- 先当前任务必需，再参考历史

不要把全部历史、全部规则、全部日志直接塞进当前任务上下文。

## 2. 三层装载模型

推荐把项目信息分成三层：

### 索引层

只放：

- 关键规则摘要
- 当前 truth surface 的入口
- 重要文件的定位信息
- 最近有效变更的索引

这层的作用是“找到”，不是“解释全部”。

### 工作上下文层

按当前任务按需装载：

- 当前需求
- 当前涉及的合同
- 当前相关代码或 workflow
- 当前验证标准

这层必须尽量小，并且和当前任务直接相关。

### 运行证据层

只在验证、排障、复盘时读取：

- run manifests
- traces
- logs
- previous bugfix evidence

这层不应该默认常驻在实现 prompt 里。

## 3. 默认执行链

项目应收敛到这个线性主链：

1. 需求输入
2. 分析需求
3. 上下文装载
4. AI 实现
5. 自动验证
6. 部署发布
7. 文档回写

这不是“理想流程图”。
这是项目可持续进化的最小闭环。

## 4. 规则限制行动，验证决定是否交付

不要让模型凭“感觉差不多”决定是否完成。

行动边界应该来自：

- agent 合同
- current contracts
- workflow rules
- fallback boundaries
- validation contracts

交付边界应该来自：

- smoke / golden / contract tests
- runtime manifest completeness
- deployment checks
- post-run assertions

没有验证通过，不算交付完成。

## 5. Insert-Then-Compress 子 agent

当项目有 memory 或长流程上下文时，推荐使用 `insert-then-compress` 子 agent，而不是每次都重做整段压缩。

它的职责是：

1. 先插入新的事件、决策、运行结果或 bugfix 证据
2. 只对受影响的局部进行压缩和重写
3. 更新索引层，而不是重写全部记忆

### 为什么先 insert 再 compress

如果直接全量压缩：

- 容易丢掉刚发生的重要细节
- 容易把未验证信息压成“既成事实”
- 每次都会多花一次独立 reasoning 成本

先插入，再局部压缩，能保留可追溯性。

## 6. Compression 也要命中 cache

压缩本身不应该被设计成每次都开一个独立昂贵调用。

推荐约束：

- compression 是主流程的一个子阶段，不是脱离主 run 的平行黑盒
- 优先复用当前已加载上下文和已算出的中间摘要
- 只压缩脏区或新增区，不全量重算
- 压缩输入和输出要可缓存、可复现

换句话说：

- `insert-then-compress` 应该尽量 hit cache
- 不应该每次都另起一次完整 call 重新读全量历史

## 7. 何时触发压缩

适合触发压缩的时机：

- 一个需求闭环完成后
- 重要 bugfix 验证通过后
- contract/current 发生更新后
- runtime 产生新的高价值经验后

不适合触发压缩的时机：

- 运行中途尚未验证
- 信息仍然冲突
- 失败原因还不明确

## 8. 压缩输出应该落到哪里

压缩后的结果不应该只留在模型上下文里。

应写回：

- `summary/`
- `bugfix-notes/`
- memory index
- project status doc
- current contract changes if applicable

压缩的价值不在“变短”。
在“下一轮更快命中正确上下文”。
