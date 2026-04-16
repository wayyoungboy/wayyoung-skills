---
description: 列出或加载 wayyoung skills 仓库中的 skills
---

# Skills Router

当用户执行 `/skills` 时，按以下步骤渐进式加载：

1. 读取 @SKILLS.md 获取分类概览
2. 如果用户指定了分类（如 `/skills dev-habits`），读取 `@skills/<category>/README.md`
3. 如果用户指定了具体 skill（如 `/skills dev-habits commit`），读取 `@skills/<category>/<skill>/SKILL.md`

## 用法

- `/skills` — 显示所有分类
- `/skills <category>` — 显示该分类下的 skills
- `/skills <category> <skill>` — 加载并执行指定 skill

根据参数 `$ARGUMENTS` 决定加载层级。
