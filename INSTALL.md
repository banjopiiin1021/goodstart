# 安装说明

把 `good-start-skill` 文件夹放到你的 Codex skills 目录即可。

## 常见安装方式

如果你的 skills 目录是：

```bash
~/.codex/skills/
```

那么安装命令可以是：

```bash
mkdir -p ~/.codex/skills/good-start-skill
cp -R good-start-skill/* ~/.codex/skills/good-start-skill/
```

## 安装后放置结构

```text
~/.codex/skills/good-start-skill/
├── SKILL.md
├── INSTALL.md
├── evals/
├── examples/
└── references/
```

## 适用场景

安装后，这个 skill 适合在这些任务中触发：

- 创建新项目
- 用 vibe coding 启动 AI 项目
- 给项目补 `CLAUDE.md` / `AGENTS.md`
- 搭 specs / plans / ADR / workflow / tests / logs 文档骨架
- 把 Demo 链路提升到可恢复、可验证、可追踪的系统
