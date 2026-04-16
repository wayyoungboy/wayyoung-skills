---
name: darwin-skill
description: Use when you want to autonomously evaluate, improve, test, and optimize a SKILL.md file using a ratchet mechanism that only keeps measurable improvements.
---

# 达尔文.skill — 自主优化循环框架

这是一个借鉴 Karpathy autoresearch 思想的 SKILL.md 优化器，核心理念是**评估 → 改进 → 实测验证 → 人类确认 → 保留或回滚**。

## 核心设计哲学

五大原则：
1. **单一可编辑资产** — 每次只改一个文件
2. **双重评估** — 结构评分（静态）+ 效果验证（实测）
3. **棘轮机制** — 只保留改进，自动回滚退步
4. **独立评分** — 子agent评分，避免自评偏差
5. **人在回路** — 每个skill优化后需用户确认

## 8维度评估体系（总分100）

**结构维度（60分）：**
| 维度 | 权重 |
|------|------|
| Frontmatter质量 | 8 |
| 工作流清晰度 | 15 |
| 边界条件覆盖 | 10 |
| 检查点设计 | 7 |
| 指令具体性 | 15 |
| 资源整合度 | 5 |

**效果维度（40分）：**
| 维度 | 权重 |
|------|------|
| 整体架构 | 15 |
| 实测表现 | 25 |

总分计算：`Σ(维度分 × 权重) / 10`，**严格高于**前分才保留。

## 优化流程（5个Phase）

- **Phase 0**：创建git分支 `auto-optimize/YYYYMMDD-HHMM`，初始化记录
- **Phase 0.5**：为每个skill设计2-3个测试prompt，用户确认后再评估
- **Phase 1**：基线评估，展示评分卡后**暂停等用户确认**
- **Phase 2**：hill-climbing优化循环（默认最多3轮），每轮只改一个维度
- **Phase 2.5**（可选）：若连续2个skill涨不动，提议探索性重写（须用户同意）
- **Phase 3**：汇总报告，展示分数变化对比

## 关键机制

**回滚方式**：使用 `git revert HEAD`（创建新commit），而非 `reset --hard`，保证可追溯。

**评估模式**：
- `full_test` — 跑子agent实测
- `dry_run` — 无法实测时模拟推演，同样记录

**记录格式**（`.claude/skills/auto-optimize-results.tsv`）：
```
timestamp | commit | skill | old_score | new_score | status | dimension | note | eval_mode
```

## 优化策略优先级

- **P0**：实测发现的效果问题（最高优先）
- **P1**：结构性问题（缺触发词、缺检查点等）
- **P2**：具体性问题（步骤模糊、缺异常处理）
- **P3**：可读性问题（段落过长、重复描述）

## 约束规则摘要

- 不改变skill核心功能，只优化"怎么写"
- 不引入新依赖
- 文件大小不超过原始的150%
- 效果评分必须独立，"不能在同一上下文里改完直接评"

## 设计灵感

来自 Karpathy 的表述："let an agent generate and test code deltas indefinitely; keep only what measurably improves the objective." 本框架的区别在于增加了**人在回路**和**双重评估**，因为skill质量比单一loss数值更难量化。

---

**原始来源**：[alchaincyf/darwin-skill](https://github.com/alchaincyf/darwin-skill) — MIT License © 花叔 Huashu
