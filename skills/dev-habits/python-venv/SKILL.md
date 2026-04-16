---
name: python-venv
description: Use when starting a Python project, setting up a development environment, running tests, or installing dependencies — to ensure isolation via virtual environments.
---

# Python 虚拟环境开发规范

> 推荐性规范：通过虚拟环境隔离每个 Python 项目的依赖，避免全局污染和版本冲突。

## 核心原则

- **每个项目一个虚拟环境**，不在全局 Python 环境中安装业务依赖
- 虚拟环境目录（`.venv/`）不提交到 Git
- 依赖通过 `requirements.txt` 或 `pyproject.toml` 锁定版本

## 初始化项目

```bash
# 在项目根目录创建虚拟环境
python3 -m venv .venv

# 激活（macOS / Linux）
source .venv/bin/activate

# 激活（Windows）
.venv\Scripts\activate
```

激活后终端提示符会显示 `(.venv)`，此后 `pip` / `python` 均作用于该环境。

## 依赖管理

```bash
# 安装依赖
pip install <package>

# 导出当前环境依赖（锁定版本）
pip freeze > requirements.txt

# 新成员 / CI 环境还原依赖
pip install -r requirements.txt
```

推荐在 `requirements.txt` 中区分运行依赖与开发依赖：

```
# requirements.txt      — 运行时依赖
requests==2.31.0

# requirements-dev.txt  — 开发 / 测试依赖
pytest==8.1.0
black==24.3.0
```

## 运行测试

```bash
# 确保在激活的虚拟环境中运行
source .venv/bin/activate
pytest
```

或直接使用虚拟环境的 Python 解释器（无需手动激活）：

```bash
.venv/bin/pytest
.venv/bin/python -m pytest
```

## .gitignore 配置

确保 `.gitignore` 中包含：

```
.venv/
__pycache__/
*.pyc
*.egg-info/
dist/
```

## 退出虚拟环境

```bash
deactivate
```

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| `pip install` 装到了全局 | 未激活虚拟环境 | `source .venv/bin/activate` |
| `python` 版本不对 | 系统有多个 Python | 用 `python3.11 -m venv .venv` 指定版本 |
| CI 中依赖缺失 | `requirements.txt` 未及时更新 | 每次新增依赖后运行 `pip freeze > requirements.txt` |
