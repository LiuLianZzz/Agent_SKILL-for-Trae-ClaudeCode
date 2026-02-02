---
name: "项目架构重构（FastAPI+Vue.js+MySQL）"
description: "将任意现有项目重构并迁移至FastAPI（后端）+ Vue.js（前端）+ MySQL（数据库）技术栈。当用户需要重构项目架构时调用。"
---

# 项目架构重构（FastAPI+Vue.js+MySQL）技能说明

## 目录
- [目标](#目标)
- [前提条件](#前提条件)
- [详细步骤](#详细步骤)
- [验证方法](#验证方法)
- [常见故障排查](#常见故障排查)

## 目标
在不破坏核心业务逻辑的前提下，将既有项目重构为 FastAPI（后端）+ Vue.js（前端）+ MySQL（数据库）架构，并实现前后端分离、可持续演进与可复现部署。

## 前提条件
- 支持系统：Windows 10/11、macOS 12+、Linux（Ubuntu 20.04+/Debian 11+/CentOS 7+）
- Python：3.8+（建议 3.10+）
- Node.js：20.19+ 或 22.12+（Vite 要求）[来源](https://vite.dev/guide/)
- MySQL：8.0/8.4
- 必备工具：Git、终端（PowerShell/Bash）

> **注意**：请在拆分前冻结业务需求，明确“必须保留”与“允许调整”的功能清单，避免重构目标漂移。

## 详细步骤

### 1) 现有系统评估与拆分策略
1. 导出现有功能清单、页面清单、API 清单、数据模型清单
2. 标注强耦合模块与高风险业务
3. 确定拆分边界：前端路由、后端领域模块、数据库表域

### 2) 初始化仓库结构

Windows PowerShell（Windows 10/11）：

```powershell
mkdir backend
mkdir frontend
mkdir infra
```

Linux/macOS Bash：

```bash
mkdir -p backend frontend infra
```

预期输出：

```
目录创建完成
```

### 3) 后端 FastAPI 初始化

Windows PowerShell：

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install "fastapi[standard]"
```

Linux/macOS Bash：

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install "fastapi[standard]"
```

创建基础服务文件 `backend/main.py`：

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"status": "ok"}
```

启动服务：

```bash
fastapi run main.py
```

预期输出（示例）：

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

FastAPI 官方启动与文档入口说明：[来源](https://fastapi.tiangolo.com/tutorial/first-steps/)

### 4) 前端 Vue 3 初始化（Vite）

```bash
cd ../frontend
npm create vue@latest
```

按提示完成配置后：

```bash
cd <your-project-name>
npm install
npm run dev
```

预期输出（示例）：

```
VITE v5 ready in 500 ms
Local:   http://localhost:5173/
```

Vue 快速开始与 Vite 官方说明：[来源](https://vuejs.org/guide/quick-start) [来源](https://vite.dev/guide/)

### 5) MySQL 安装与初始化

Windows：使用 MySQL Installer 安装 MySQL Server 8.0/8.4，并记录 root 密码。[来源](https://dev.mysql.com/doc/mysql-installation-excerpt/8.0/en/)

Ubuntu/Debian：

```bash
sudo apt update
sudo apt install -y mysql-server
```

RHEL/CentOS：

```bash
sudo yum install -y mysql-server
```

初始化账号与数据库：

```sql
CREATE DATABASE app_db DEFAULT CHARACTER SET utf8mb4;
CREATE USER 'app_user'@'%' IDENTIFIED BY 'StrongPassword!';
GRANT ALL PRIVILEGES ON app_db.* TO 'app_user'@'%';
FLUSH PRIVILEGES;
```

MySQL 安装与初始化说明：[来源](https://dev.mysql.com/doc/refman/8.0/en/installing.html)

### 6) 数据访问层迁移
1. 将原有数据模型映射为 MySQL 表结构
2. 将旧系统数据导出为 CSV/SQL，再导入新库
3. 在 FastAPI 中配置数据库连接字符串（示例）：

```env
DATABASE_URL=mysql+pymysql://app_user:StrongPassword!@localhost:3306/app_db
```

### 7) 前后端接口联调
1. 后端开放 REST API
2. 前端使用 `fetch` 或 `axios` 调用 API
3. 在本地完成联调后再接入 CI/CD

## 验证方法

1. 后端服务：

```bash
curl http://127.0.0.1:8000/
```

预期返回：

```json
{"status":"ok"}
```

2. API 文档：访问 `http://127.0.0.1:8000/docs` 观察 Swagger UI

3. 前端服务：访问 `http://localhost:5173/`，确认页面可加载

4. 数据库连通性：

```bash
mysql -u app_user -p -e "SELECT VERSION();"
```

预期输出（示例）：

```
VERSION()
8.0.xx
```

## 常见故障排查

1. FastAPI 无法启动
   - 检查端口占用：`netstat -ano | findstr 8000`（Windows）或 `lsof -i :8000`（Linux/macOS）
   - 确认虚拟环境已激活

2. Vite 报 Node 版本不兼容
   - 确保 Node.js 版本符合 Vite 要求（20.19+ 或 22.12+）[来源](https://vite.dev/guide/)

3. MySQL 无法连接
   - 确认服务状态：`systemctl status mysql`（Linux）
   - 检查用户权限及密码

4. API 跨域问题
   - 在 FastAPI 中启用 CORS 中间件，允许前端域名访问
