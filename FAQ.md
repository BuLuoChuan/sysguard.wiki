# 常见问题

## 点击操作后没有授权提示

确认系统已安装并启用 polkit，以及当前桌面会话支持授权对话框。Debian / Ubuntu 的包依赖中包含 `policykit-1`。不要用 `sudo sysguard` 绕过授权流程。若仍无效，请从终端启动程序并在 Issue 中提供发行版版本与脱敏后的错误信息。

## 启动时报 Tkinter 或 `python3-tk` 缺失

安装发行版提供的 Python Tkinter 包。例如 Debian / Ubuntu：

```bash
sudo apt install python3-tk
```

其他发行版的包名可能不同，请使用该发行版的软件包管理器查询。

## SMART 信息或温度显示为空

部分磁盘不支持 SMART，或者 USB-SATA 桥接器没有透传 SMART 命令。可确认设备本身支持情况，并尝试在磁盘页面读取 SMART。信息不可用不代表 SysGuard 能够判定磁盘健康状态。

## 磁盘停转未成功

某些 USB 桥接器不支持停转命令；目标盘也必须通过机械盘、非系统盘和设备身份检查。请先卸载目标盘上的所有分区，并检查所选设备。不要试图绕过安全守卫。

即使命令返回成功，也不要把软件判据当作硬件无故障保证。

## 无法卸载正在运行的内核

系统会拒绝卸载当前正在运行的内核。仅考虑卸载非当前版本，并先确认系统至少保留一个可启动内核。

## 镜像测速显示不可达

可能是镜像暂不可用、网络受限或镜像地址不适用于当前发行版。选择其他镜像；应用前确认目标仓库和备份状态。不要在无法确认来源时覆盖软件源配置。

## RPM 系发行版没有被识别

发行版识别取决于系统信息文件和工具。可先使用发行版自身的包管理器检查配置（例如 dnf、yum 或 zypper），然后重新打开镜像源页面。不要为尝试识别而手动执行未知脚本。

## 源码安装脚本提示找不到文件

`install.sh` 依赖项目内的 `lib/`、`bin/` 和 `data/` 目录。请下载并解压完整源码归档，在包含这些目录的项目根目录运行：

```bash
sudo ./install.sh
```

## deb 安装后提示缺依赖

使用 apt 解决依赖：

```bash
sudo apt-get -f install
```

若仍失败，请记录发行版版本、完整命令和脱敏错误信息。

## 如何卸载？

按安装来源使用相应包管理器卸载，或在完整源码目录运行 `sudo ./install.sh --uninstall`。详见 [[安装指南|Installation]]。

## 如何报告 Bug 或建议功能？

- [报告问题](https://github.com/BuLuoChuan/sysguard/issues/new/choose)
- [提交功能建议](https://github.com/BuLuoChuan/sysguard/issues/new?template=feature_request.yml)

请提供 Linux 发行版和版本、桌面环境、复现步骤、预期与实际结果。提交前脱敏用户名、主机名、IP、磁盘序列号及凭据等内容。
