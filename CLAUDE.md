# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库性质

纯文档型 skills 仓库，无构建、测试、lint 命令。所有内容均为 Markdown 文件。

## 架构

### 渐进式加载层级

```
SKILLS.md                              ← Level 1：分类概览，Claude 入口
skills/<category>/README.md            ← Level 2：分类内 skill 列表
skills/<category>/<skill>/SKILL.md     ← Level 3：完整 skill 内容 + 工具文件
```

读取顺序：先读 `SKILLS.md` 了解全局，按需下钻到具体 skill。

### 目录职责

| 目录 | 说明 |
|------|------|
| `skills/` | 所有 skill 内容，按分类组织 |
| `commands/` | Claude Code 自定义命令，安装插件后映射到项目 `.claude/commands/` |
| `.claude-plugin/` | 插件元数据（plugin.json、marketplace.json） |

### Skill 分类

- `skills/dev-habits/` — 开发习惯与工作流（推荐性 / 强制性规范）
- `skills/testing/` — 测试工程方法论
- `skills/agents/` — Agent 元技能

## SKILL.md 格式规范

每个 skill 必须包含 frontmatter，格式参考 [obra/superpowers](https://github.com/obra/superpowers)：

```markdown
---
name: skill-name-with-hyphens
description: Use when [触发条件，第三人称，不超过 1024 字符]
---
```

- `name`：字母、数字、连字符，仓库内唯一
- `description`：以 `Use when...` 开头，只描述**触发条件**，不描述执行过程

## 新增 Skill

1. 在 `skills/<category>/<skill-name>/` 下创建 `SKILL.md`，格式参考 `skills/TEMPLATE.md`
2. 更新对应 `skills/<category>/README.md` 的 Skills 列表
3. 如需注册为 Claude 命令，在 `commands/<skill-name>.md` 中创建入口，正文用 `@` 引用 SKILL.md
4. 在 `SKILLS.md` 和 `README.md` 的引用声明表格中登记来源（若引用了外部内容）

## 引用外部内容的规则

凡引用或参考外部 skill / 规范，必须在以下两处声明来源：
- `SKILLS.md` 底部的「引用声明」表格
- `README.md` 底部的 References 表格
