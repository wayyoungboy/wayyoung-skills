# wayyoung Skills

> **加载协议（渐进式）**
> 1. 读此文件 → 获取分类概览
> 2. 读 `skills/<category>/README.md` → 获取该分类的 skill 列表
> 3. 读 `skills/<category>/<skill>/SKILL.md` + 工具文件 → 完整细节

## Skill 定义

一个 Skill = **工具（tool）** + **指导文档（SKILL.md）**，存放在 `skills/<category>/<skill>/` 目录下。
文件格式参考 [obra/superpowers](https://github.com/obra/superpowers) 规范。

## 分类索引（Categories）

| 分类 | 路径 | 说明 |
|------|------|------|
| dev-habits | [skills/dev-habits/](skills/dev-habits/README.md) | 开发习惯与工作流 |
| testing | [skills/testing/](skills/testing/README.md) | 测试工程方法论与规范 |
| agents | [skills/agents/](skills/agents/README.md) | Agent 配置与使用记录 |

## Claude Plugin 支持

Skills 同时作为 Claude Code 的自定义命令（plugins）：

| 命令 | 路径 | 说明 |
|------|------|------|
| `/skills` | [commands/skills.md](commands/skills.md) | 渐进式加载 skills 路由 |
| `/darwin` | [commands/darwin.md](commands/darwin.md) | 自主评估并优化 SKILL.md |

commands 存放在仓库根目录 `commands/`，安装插件后会被映射到项目的 `.claude/commands/`。

## 新增 Skill

参考模板：[skills/TEMPLATE.md](skills/TEMPLATE.md)

目录结构：
```
skills/<category>/<skill-name>/
├── SKILL.md     # 技能文档（superpowers 格式，含 frontmatter）
└── <tool>       # 工具文件：脚本、配置、模板等（按需）

commands/<skill-name>.md  # Claude plugin 入口（可选）
```

---

## 引用声明（References）

本仓库引用或参考了以下外部 skills / 项目：

| Skill / 项目 | 来源 | 引用位置 | 许可证 |
|-------------|------|---------|--------|
| darwin-skill | [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | [skills/agents/darwin-skill/](skills/agents/darwin-skill/SKILL.md) | MIT © 花叔 Huashu |
| awesome-design-md | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | [skills/dev-habits/frontend-design-md/](skills/dev-habits/frontend-design-md/SKILL.md) | MIT |
| 产品项目测试工作规范 | [wanfangdata/guide](https://github.com/wanfangdata/guide/blob/master/%E6%B5%8B%E8%AF%95%E8%A7%84%E8%8C%83/%E4%BA%A7%E5%93%81%E9%A1%B9%E7%9B%AE%E6%B5%8B%E8%AF%95%E5%B7%A5%E4%BD%9C%E8%A7%84%E8%8C%83.md) | [skills/testing/qa-test-workflow/](skills/testing/qa-test-workflow/SKILL.md) | — |
| superpowers（架构参考） | [obra/superpowers](https://github.com/obra/superpowers) | SKILL.md 格式规范、目录结构 | — |
