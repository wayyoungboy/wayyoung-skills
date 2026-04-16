---
name: frontend-design-md
description: Use when starting a new frontend project, adding UI to an existing project, or when no DESIGN.md is present in the project root — to select and install a design system reference from awesome-design-md so all UI work follows a consistent visual language.
---

# 前端设计规范：DESIGN.md 工作流

> 强制性规范：**新前端项目必须在项目根目录放置 `DESIGN.md`**，所有 UI 开发以此为设计系统依据。  
> 来源：[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)（MIT，~49k stars）

## 核心理念

`DESIGN.md` = AI 的设计系统输入。它定义视觉主题、色彩、排版、组件样式、布局原则等，让 AI 代理生成风格一致的 UI，而不是每次随机发挥。

## 触发条件

以下情况必须执行本流程：
- 新建前端项目（无 `DESIGN.md`）
- 项目根目录不存在 `DESIGN.md` 时开始 UI 开发
- 用户要求"重新设计 UI 风格"

---

## 执行流程

### Step 1 — 检查是否已有 DESIGN.md

```bash
ls DESIGN.md 2>/dev/null && echo "已存在" || echo "需要创建"
```

已存在则直接跳到 Step 4；否则继续。

### Step 2 — 选择设计风格

向用户展示可用风格，按场景分类推荐：

**推荐参考（按项目类型）：**

| 项目类型 | 推荐风格 | 特点 |
|----------|----------|------|
| AI / 工具类 | `claude`、`cursor`、`linear.app` | 简洁、专业、现代 |
| SaaS / 后台 | `notion`、`vercel`、`supabase` | 高信息密度、清晰层级 |
| 开发者工具 | `warp`、`raycast`、`mintlify` | 深色系、代码美学 |
| 金融 / 支付 | `stripe`、`revolut`、`wise` | 可信、精准、极简 |
| 设计工具 | `figma`、`framer`、`miro` | 创意、流畅、色彩丰富 |
| 消费产品 | `spotify`、`airbnb`、`apple` | 品牌感强、情感化 |
| 汽车 / 高端 | `tesla`、`ferrari`、`bmw` | 高级感、暗色系 |

全部 59 个风格：airbnb, airtable, apple, bmw, cal, claude, clay, clickhouse, cohere, coinbase, composio, cursor, elevenlabs, expo, ferrari, figma, framer, hashicorp, ibm, intercom, kraken, lamborghini, linear.app, lovable, minimax, mintlify, miro, mistral.ai, mongodb, notion, nvidia, ollama, opencode.ai, pinterest, posthog, raycast, renault, replicate, resend, revolut, runwayml, sanity, semrush, sentry, spacex, spotify, stripe, supabase, superhuman, tesla, together.ai, uber, vercel, voltagent, warp, webflow, wise, x.ai, zapier

### Step 3 — 获取并安装 DESIGN.md

用户确认风格后，从 GitHub 获取对应文件：

```bash
# 将 <style> 替换为选定风格名，如 linear.app、cursor 等
curl -o DESIGN.md \
  "https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<style>/DESIGN.md"
```

可选：同时获取预览文件（供视觉确认）：

```bash
curl -o design-preview.html \
  "https://raw.githubusercontent.com/VoltAgent/awesome-design-md/main/design-md/<style>/preview.html"
```

### Step 4 — 在 UI 开发中引用

所有 UI 相关任务开始前，Claude 读取 `@DESIGN.md`，严格遵循其中：
- 色彩体系（主色、背景色、文字色、语义色）
- 排版规则（字体族、字号阶梯、行高）
- 组件样式（圆角、边框、阴影层级）
- 布局原则（间距系统、网格、响应式断点）
- AI 提示指南（文件末尾通常有专项说明）

### Step 5 — 将 DESIGN.md 纳入项目

```bash
# 加入 Git 追踪（设计风格是项目资产）
git add DESIGN.md
git commit -m "chore: add DESIGN.md (<style> style)"
```

---

## DESIGN.md 的结构（每个文件包含 9 个章节）

1. 视觉主题与氛围
2. 色彩体系
3. 排版规则
4. 组件样式
5. 布局原则
6. 阴影层级
7. 设计规范
8. 响应式行为
9. AI 提示指南

---

## 禁止行为

- ❌ 新前端项目不得在无 `DESIGN.md` 的情况下直接开始写 UI 组件
- ❌ 不得忽略 `DESIGN.md` 中的色彩和排版规则，使用"默认蓝"或随意颜色
- ❌ 不得自行编造设计规范替代 `DESIGN.md`

---

**来源**：[VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) — MIT License
