# Skill 模板

复制以下结构来创建新的 skill，格式参考 [obra/superpowers](https://github.com/obra/superpowers)。

## 目录结构

```
skills/<category>/<skill-name>/
├── SKILL.md          # 技能文档（必须，兼容 superpowers 格式）
└── <tool-file>       # 工具文件（按需，脚本/配置/模板等）
```

对应的 Claude command（可选）：
```
commands/<skill-name>.md   # Claude Code plugin 入口
```

---

## SKILL.md 模板

```markdown
---
name: skill-name-with-hyphens
description: Use when [具体触发条件，第三人称，不超过500字符]
---

# Skill 标题

一句话说明这个 skill 解决什么问题。

## 核心流程

描述使用步骤。

## 示例

给出具体的使用示例。

## 工具说明

说明配套工具文件的作用和用法（如有）。
```

> **Frontmatter 规范**（来自 superpowers）：
> - `name`：字母、数字、连字符，唯一标识
> - `description`：以 "Use when..." 开头，描述触发条件，不超过 1024 字符

---

## commands/<skill-name>.md 模板

```markdown
---
description: 一句话说明（显示在 /help 中）
---

# <Skill Name>

<执行指令摘要>

参考完整文档：@skills/<category>/<skill-name>/SKILL.md
```
