# SysGuard（系统管家）

SysGuard 是面向 Linux 桌面的系统管理与优化工具。v1.2.1 Beta 提供 18 个功能页面，按 7 个类别分组，涵盖系统概览、进程与服务、磁盘检修、磁盘空间、USB、网络、清理、软件修复、内存交换、系统优化、启动分析、定时任务、电源、资源告警、日志诊断、软件源、安全和中文环境。

> [!WARNING]
> **测试版（Beta）**：目前版本尚未经过完整测试，可能存在缺陷或兼容性问题。请只在测试环境中使用，不要用于生产环境。涉及磁盘、文件、网络或系统配置的操作可能造成数据丢失或系统异常；操作前请确认目标并备份重要数据。

## 快速导航

- [[安装指南|Installation]]：下载与安装 deb、rpm、源码脚本或 Arch 包
- [[快速入门|Quick-Start]]：启动、授权与首次使用
- [[功能说明|Features]]：各功能页说明与已知限制
- [[权限模型与安全注意事项|Permissions-and-Safety]]：pkexec 权限、磁盘规则与风险操作
- [[常见问题|FAQ]]：常见故障与排查办法

## 下载

前往 [v1.2.1 Beta Release](https://github.com/BuLuoChuan/sysguard/releases/tag/v1.2.1-beta.1) 下载 deb / rpm、源码归档及安装脚本，并在安装前阅读发布说明和校验文件 `SHA256SUMS`。

## 环境与运行

SysGuard 使用 Python 标准库和 Tkinter 构建 GUI。安装包会声明系统依赖；源码运行前请确认已安装 Python 3、Tkinter 以及所需系统工具。GUI 应以普通用户身份运行；需要管理员权限的动作会通过 polkit 请求授权。

安装后可从应用菜单启动，或在终端运行：

```bash
sysguard
```

## 反馈

- [提交功能建议](https://github.com/BuLuoChuan/sysguard/issues/new?template=feature_request.yml)
- [查看现有功能建议](https://github.com/BuLuoChuan/sysguard/issues?q=is%3Aissue+is%3Aopen+label%3Aenhancement)
- 报告问题时请附 Linux 发行版/版本、桌面环境、复现步骤及相关错误信息；请移除用户名、主机名、磁盘序列号等个人或敏感信息。

更多项目介绍和完整用户手册见仓库中的 [README](https://github.com/BuLuoChuan/sysguard/blob/main/README.md) 与 [MANUAL](https://github.com/BuLuoChuan/sysguard/blob/main/MANUAL.md)。