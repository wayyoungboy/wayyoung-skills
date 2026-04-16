---
name: frontend-test-with-chrome
description: Use when testing frontend or full-stack web projects — requires actual browser interaction via Chrome DevTools MCP, screenshots at every key step, optional visual analysis if the model supports vision, and a structured test report with embedded screenshots.
---

# 前后端项目浏览器测试规范

> 强制性规范：前后端项目的功能测试**必须**通过 Chrome DevTools MCP 工具进行实际操作，不得仅凭代码审查或推断声称测试通过。

## 核心要求

1. **实际操作**：使用 `chrome-devtools` MCP 工具驱动浏览器，执行真实交互
2. **关键步骤截图**：每个关键节点调用 `take_screenshot`，保存截图
3. **图像识别**：若模型具备视觉能力，对截图进行分析，验证页面状态
4. **测试报告**：输出包含截图的结构化报告，不得省略

---

## 测试流程

### Phase 1 — 启动与导航

```
1. 确认开发服务器已启动（或目标 URL 可访问）
2. 调用 navigate_page 打开目标页面
3. 截图：初始页面加载状态
4. 检查 list_console_messages，记录加载期间的错误/警告
```

### Phase 2 — 功能测试

对每个测试用例：

```
1. 执行操作（click / fill / press_key 等）
2. 关键步骤后立即截图，文件名格式：<test-id>_<step>_<状态>.png
   例：tc01_step2_form-submitted.png
3. 若操作触发网络请求，调用 list_network_requests 验证请求状态
4. 若页面有弹窗/对话框，调用 handle_dialog 处理后截图
```

### Phase 3 — 图像识别验证（模型支持时）

```
对每张截图：
- 读取截图文件，用视觉能力判断：
  - 页面内容是否符合预期
  - 是否存在明显错误（红色错误框、空白页、布局崩溃）
  - 关键元素（按钮、表单、数据）是否正确渲染
- 将识别结论记录到测试报告对应步骤
```

### Phase 4 — 输出测试报告

生成 `test-report.md`，格式见下方模板。

---

## 截图命名规范

```
screenshots/
└── <YYYYMMDD-HHMM>/
    ├── 00_page-load.png
    ├── tc01_step1_<描述>.png
    ├── tc01_step2_<描述>.png
    └── ...
```

---

## 测试报告模板

```markdown
# 测试报告

**项目**：<项目名>
**测试时间**：<YYYY-MM-DD HH:MM>
**测试环境**：<URL / 浏览器>
**执行人**：Claude (<model-id>)

---

## 测试概览

| 用例 | 描述 | 结果 | 截图 |
|------|------|------|------|
| TC01 | <描述> | ✅ 通过 / ❌ 失败 | [截图](screenshots/...) |
| TC02 | <描述> | ✅ 通过 / ❌ 失败 | [截图](screenshots/...) |

**总计**：X 通过 / Y 失败

---

## 详细结果

### TC01 — <用例名>

**步骤**：
1. <操作描述>
2. <操作描述>

**截图**：

![步骤1](screenshots/tc01_step1_xxx.png)
> 图像识别：<对截图的描述和验证结论，无视觉能力时填"N/A">

![步骤2](screenshots/tc01_step2_xxx.png)
> 图像识别：<...>

**结论**：✅ 通过 — <说明> / ❌ 失败 — <失败原因>

---

## 控制台错误

```
<list_console_messages 输出的 error/warn 级别日志>
```

## 网络异常

```
<失败的网络请求，状态码 4xx/5xx>
```
```

---

## 禁止行为

- ❌ 不得在未打开浏览器的情况下声称"测试通过"
- ❌ 不得跳过截图步骤
- ❌ 不得在测试报告中省略失败用例
- ❌ 不得仅凭 `take_snapshot`（无头文本树）替代截图验证视觉状态
