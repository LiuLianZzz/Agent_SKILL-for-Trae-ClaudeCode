---
name: "Python环境配置"
description: "在Windows和Linux操作系统环境下，完成Python解释器的下载、安装、环境变量配置、版本管理及常见依赖库的部署工作。当用户需要配置Python开发环境时调用。"
---

# Python环境配置技能说明

## 目录
- [目标](#目标)
- [前提条件](#前提条件)
- [详细步骤](#详细步骤)
- [验证方法](#验证方法)
- [常见故障排查](#常见故障排查)

## 目标
在 Windows 与 Linux 上完成 Python 安装、pip 配置、虚拟环境搭建与依赖安装，确保环境可复现、可隔离、可验证。

## 前提条件
- 支持系统：Windows 10/11，Linux（Ubuntu 20.04+/Debian 11+/CentOS 7+）
- 推荐版本：Python 3.10+（最低 3.8+）
- pip：Python 自带或通过 ensurepip 引导安装 [来源](https://docs.python.org/3/library/ensurepip.html)
- venv：Python 标准库虚拟环境模块 [来源](https://docs.python.org/3/library/venv.html)

> **注意**：Linux 环境建议优先使用 `python3` 与 `python3 -m pip`，避免与系统 Python 版本冲突。[来源](https://packaging.python.org/tutorials/installing-packages/)

## 详细步骤

### 1) 安装 Python

Windows：从 python.org 下载 Windows installer 并安装。

Linux：

Ubuntu/Debian：

```bash
sudo apt update
sudo apt install -y python3 python3-venv python3-pip
```

CentOS/RHEL：

```bash
sudo yum install -y python3 python3-virtualenv
```

### 2) 校验 Python 与 pip

Windows：

```powershell
python --version
python -m pip --version
```

Linux：

```bash
python3 --version
python3 -m pip --version
```

预期输出（示例）：

```
Python 3.10.x
pip 24.x from ...
```

pip 安装与版本说明：[来源](https://pip.pypa.io/en/stable/installation/)

### 3) 创建虚拟环境

Windows：

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Linux/macOS：

```bash
python3 -m venv .venv
source .venv/bin/activate
```

虚拟环境说明：[来源](https://docs.python.org/3/library/venv.html)

### 4) 升级 pip 并安装依赖

```bash
python -m pip install --upgrade pip
python -m pip install requests
```

预期输出（示例）：

```
Successfully installed requests-2.xx.x
```

### 5) 退出虚拟环境

```bash
deactivate
```

## 验证方法

1. 运行一段简单代码：

```bash
python -c "import requests; print(requests.__version__)"
```

预期输出（示例）：

```
2.xx.x
```

2. 确认虚拟环境已隔离：

```bash
python -m pip list
```

预期输出（示例）：

```
Package    Version
pip        24.x
requests   2.xx.x
```

## 常见故障排查

1. python 命令不存在
   - Windows：确认安装时勾选“Add Python to PATH”
   - Linux：使用 `python3` 代替 `python`

2. pip 无法使用
   - 使用 `python -m ensurepip --upgrade` 引导安装 pip [来源](https://docs.python.org/3/library/ensurepip.html)

3. venv 无法创建
   - Linux：确认 `python3-venv` 包已安装

4. 依赖安装报权限错误
   - 使用虚拟环境或添加 `--user` 参数安装 [来源](https://packaging.python.org/tutorials/installing-packages/)
