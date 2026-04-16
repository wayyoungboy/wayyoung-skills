# wayyoung Skills

wayyoung 的个人 skills 仓库。

每个 Skill = **工具（tool）** + **指导文档（SKILL.md）**，既可作为开发规范参考，也可作为 Claude Code 的 plugin 直接调用。

## 安装

### 方式一：Claude Code Plugin（推荐）

```bash
/plugin install wayyoungboy/wayyoung-skills
```

安装后，`commands/` 下的命令会自动映射到当前项目的 `.claude/commands/`，可直接使用：

```
/skills          # 渐进式浏览所有 skills
/darwin          # 启动 darwin-skill 优化循环
```

### 方式二：手动引用

克隆仓库后，在 Claude Code 中通过 `@` 引用任意 skill：

```
@path/to/wayyoung-skills/skills/dev-habits/independent-review/SKILL.md
```

### 方式三：复制单个 Skill

将任意 `SKILL.md` 复制到项目根目录或 `.claude/` 目录下即可生效。

---

## Skills 总览

### dev-habits — 开发习惯

| Skill | 性质 | 说明 |
|-------|------|------|
| [python-venv](skills/dev-habits/python-venv/SKILL.md) | 推荐 | Python 项目通过虚拟环境隔离依赖 |
| [frontend-test-with-chrome](skills/dev-habits/frontend-test-with-chrome/SKILL.md) | 强制 | 前后端项目必须用 Chrome DevTools 实操测试 + 截图 + 报告 |
| [frontend-design-md](skills/dev-habits/frontend-design-md/SKILL.md) | 强制 | 新前端项目必须安装 DESIGN.md 设计系统参考 |
| [independent-review](skills/dev-habits/independent-review/SKILL.md) | 强制 | 评审必须在隔离上下文中执行，避免惯性偏差 |

### testing — 测试工程

| Skill | 性质 | 说明 |
|-------|------|------|
| [qa-test-workflow](skills/testing/qa-test-workflow/SKILL.md) | 参考 | 产品项目完整测试规范：用例设计→执行→缺陷管理→报告 |

### agents — Agent 技能

| Skill | 性质 | Claude 命令 | 说明 |
|-------|------|------------|------|
| [darwin-skill](skills/agents/darwin-skill/SKILL.md) | 推荐 | `/darwin` | 自主评估并优化 SKILL.md 的棘轮框架 |

---

## 新增 Skill

```
skills/<category>/<skill-name>/
├── SKILL.md     # 必须，格式参考 skills/TEMPLATE.md
└── <tool>       # 按需，工具文件

commands/<skill-name>.md  # 可选，注册为 Claude 命令
```

详见 [skills/TEMPLATE.md](skills/TEMPLATE.md)。

## 架构

文件格式参考 [obra/superpowers](https://github.com/obra/superpowers)，渐进式加载入口见 [SKILLS.md](SKILLS.md)。

## References

| 来源 | 引用位置 | 许可证 |
|------|---------|--------|
| [alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) | skills/agents/darwin-skill/ | MIT © 花叔 Huashu |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | skills/dev-habits/frontend-design-md/ | MIT |
| [wanfangdata/guide](https://github.com/wanfangdata/guide/blob/master/%E6%B5%8B%E8%AF%95%E8%A7%84%E8%8C%83/%E4%BA%A7%E5%93%81%E9%A1%B9%E7%9B%AE%E6%B5%8B%E8%AF%95%E5%B7%A5%E4%BD%9C%E8%A7%84%E8%8C%83.md) | skills/testing/qa-test-workflow/ | — |
| [obra/superpowers](https://github.com/obra/superpowers) | 架构参考 | — |
