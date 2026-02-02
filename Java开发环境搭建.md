---
name: "Java开发环境搭建"
description: "在Windows和Linux操作系统环境下，完成JDK/JRE的下载、安装、环境变量配置、版本切换及相关开发工具集成。当用户需要搭建Java开发环境时调用。"
---

# Java开发环境搭建技能说明

## 目录
- [目标](#目标)
- [前提条件](#前提条件)
- [详细步骤](#详细步骤)
- [验证方法](#验证方法)
- [常见故障排查](#常见故障排查)

## 目标
在 Windows 与 Linux 上完成 JDK 安装、环境变量配置、Maven/Gradle 集成与版本验证，确保项目可编译、可构建、可运行。

## 前提条件
- 支持系统：Windows 10/11，Linux（Ubuntu 20.04+/Debian 11+/CentOS 7+）
- 推荐 JDK：LTS 版本（17 或 21）
- Maven：3.9+ [来源](https://maven.apache.org/install.html)
- Gradle：当前版本（需 JDK 17+）[来源](https://docs.gradle.org/current/userguide/installation.html)
- 下载来源：Eclipse Temurin（提供官方安装包与发行版）[来源](https://adoptium.net/installation)

> **注意**：企业场景优先使用 LTS JDK，避免短周期版本带来的兼容风险。

## 详细步骤

### 1) 安装 JDK

Windows（推荐 Eclipse Temurin 安装包）：
1. 从 Adoptium 下载与系统匹配的 JDK 安装包并完成安装。[来源](https://adoptium.net/installation)
2. 记录安装路径，例如：`C:\Program Files\Eclipse Adoptium\jdk-17.x.x`

Linux（发行版包管理器）：

Ubuntu/Debian：

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk
```

CentOS/RHEL：

```bash
sudo yum install -y java-17-openjdk-devel
```

### 2) 配置环境变量

Windows PowerShell（系统变量）：

```powershell
[Environment]::SetEnvironmentVariable("JAVA_HOME", "C:\Program Files\Eclipse Adoptium\jdk-17.x.x", "Machine")
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";%JAVA_HOME%\bin", "Machine")
```

Linux/macOS：

```bash
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### 3) 安装 Maven

1. 下载 Maven 二进制发行包并解压。[来源](https://maven.apache.org/install.html)
2. 将 `apache-maven-3.9.x/bin` 添加到 PATH

Windows：

```powershell
[Environment]::SetEnvironmentVariable("MAVEN_HOME", "C:\Tools\apache-maven-3.9.x", "Machine")
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";%MAVEN_HOME%\bin", "Machine")
```

Linux/macOS：

```bash
echo 'export MAVEN_HOME=/opt/apache-maven-3.9.x' >> ~/.bashrc
echo 'export PATH=$MAVEN_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### 4) 安装 Gradle

1. 下载 Gradle 发行包并解压。[来源](https://docs.gradle.org/current/userguide/installation.html)
2. 将 `gradle-<version>/bin` 添加到 PATH

Windows：

```powershell
[Environment]::SetEnvironmentVariable("GRADLE_HOME", "C:\Tools\gradle-9.x", "Machine")
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";%GRADLE_HOME%\bin", "Machine")
```

Linux/macOS：

```bash
echo 'export GRADLE_HOME=/opt/gradle-9.x' >> ~/.bashrc
echo 'export PATH=$GRADLE_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

## 验证方法

1. 验证 JDK：

```bash
java -version
javac -version
```

预期输出（示例）：

```
openjdk version "17.0.x" 2024-xx-xx
javac 17.0.x
```

2. 验证 Maven：

```bash
mvn -v
```

预期输出（示例）：

```
Apache Maven 3.9.x
Java version: 17.0.x
```

3. 验证 Gradle：

```bash
gradle -v
```

预期输出（示例）：

```
Gradle 9.x
JVM: 17.0.x
```

## 常见故障排查

1. java 命令不存在
   - Windows：确认 `JAVA_HOME` 与 `Path` 已生效，重开终端
   - Linux：确认 `~/.bashrc` 已 `source`

2. mvn 或 gradle 找不到
   - 检查 `MAVEN_HOME` 或 `GRADLE_HOME` 是否正确
   - 确保 `bin` 路径已加入 PATH

3. 构建工具提示 JDK 版本过低
   - Maven 支持 JDK 8+，Gradle 需要 JDK 17+（以官方要求为准）[来源](https://docs.gradle.org/current/userguide/installation.html)
