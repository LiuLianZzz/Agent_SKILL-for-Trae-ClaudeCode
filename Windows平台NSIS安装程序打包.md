---
name: "Windows平台NSIS安装程序打包"
description: "在Windows环境下，使用NSIS（Nullsoft Scriptable Install System）工具创建专业的Windows安装程序。当用户需要制作Windows安装包时调用。"
---

# Windows平台NSIS安装程序打包技能说明

## 目录
- [目标](#目标)
- [前提条件](#前提条件)
- [详细步骤](#详细步骤)
- [验证方法](#验证方法)
- [常见故障排查](#常见故障排查)

## 目标
在 Windows 环境下使用 NSIS 编写脚本并生成可分发的安装程序，支持安装、卸载与基础界面配置。

## 前提条件
- 支持系统：Windows 10/11（32/64 位）
- 工具：NSIS 官方安装包（包含 makensis 编译器）[来源](https://nsis.sourceforge.io/Simple_tutorials)
- 权限：管理员权限（写入 Program Files、注册表时需要）

> **注意**：请统一打包目录结构与安装路径策略，避免升级版本时覆盖错误目录。

## 详细步骤

### 1) 安装 NSIS
1. 从官方站点下载安装包并完成安装 [来源](https://nsis.sourceforge.io/Simple_tutorials)
2. 记录编译器路径：`C:\Program Files (x86)\NSIS\makensis.exe`

### 2) 编写最小安装脚本

创建 `installer.nsi`：

```nsis
Name "MyApp"
OutFile "MyApp-Setup.exe"
InstallDir "$PROGRAMFILES\MyApp"
Page directory
Page instfiles

Section "Main"
  SetOutPath "$INSTDIR"
  File /r "dist\*"
SectionEnd
```

基础脚本与语法说明：[来源](https://nsis.sourceforge.io/Docs/Chapter2.html)

### 3) 命令行编译

```powershell
"C:\Program Files (x86)\NSIS\makensis.exe" installer.nsi
```

预期输出（示例）：

```
Processing script file: "installer.nsi"
Output: "MyApp-Setup.exe"
```

命令行编译方式与参数说明：[来源](https://nsis.sourceforge.io/Docs/Chapter3.html)

### 4) 添加卸载逻辑

在脚本中补充卸载段：

```nsis
Section "Uninstall"
  Delete "$INSTDIR\*.*"
  RMDir /r "$INSTDIR"
SectionEnd
```

### 5) 增加注册表与文件关联（可选）

```nsis
WriteRegStr HKLM "Software\MyApp" "InstallDir" "$INSTDIR"
WriteRegStr HKCR ".myext" "" "MyApp.File"
WriteRegStr HKCR "MyApp.File\shell\open\command" "" '"$INSTDIR\MyApp.exe" "%1"'
```

## 验证方法

1. 运行生成的安装包 `MyApp-Setup.exe`
2. 安装完成后检查文件是否存在：

```powershell
Test-Path "$Env:ProgramFiles\MyApp\MyApp.exe"
```

预期输出：

```
True
```

3. 验证卸载：

```powershell
Start-Process "$Env:ProgramFiles\MyApp\uninstall.exe"
```

## 常见故障排查

1. 编译失败提示找不到文件
   - 检查 `File /r "dist\*"` 路径是否存在

2. 运行安装包无权限写入
   - 以管理员身份运行安装包

3. 注册表写入失败
   - 检查目标根键是否需要管理员权限（HKLM 通常需要）

4. 安装目录未生效
   - 确认 `InstallDir` 设置与 `SetOutPath` 一致
