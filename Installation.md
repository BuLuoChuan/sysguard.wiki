# 安装指南

> **测试版（Beta）**：当前版本尚未经过完整测试。请先备份重要数据，并仅在测试环境中安装和使用。

## 下载

从 [v1.0.0-beta.1 Release](https://github.com/BuLuoChuan/sysguard/releases/tag/v1.0.0-beta.1) 下载适合发行版的安装包。该 Release 还提供源码归档、`install.sh` 和 `SHA256SUMS`。

验证下载文件的校验和（在下载文件所在目录执行）：

```bash
sha256sum -c SHA256SUMS
```

校验失败时不要安装，请重新下载并检查文件来源。

## Debian / Ubuntu（deb）

下载 `sysguard_1.0.0_all.deb` 后执行：

```bash
sudo apt install ./sysguard_1.0.0_all.deb
```

也可以使用 `dpkg`：

```bash
sudo dpkg -i sysguard_1.0.0_all.deb
sudo apt-get -f install
```

包管理器会处理包中声明的依赖。按发行版与所用功能，可能需要 Python Tkinter、polkit、SMART/磁盘工具、systemd 工具等依赖。

## Fedora / RHEL 系（RPM）

下载 `sysguard-1.0.0-1.noarch.rpm` 后执行：

```bash
sudo dnf install ./sysguard-1.0.0-1.noarch.rpm
```

在较旧的系统上可用 `yum` 或 `rpm`，但这些命令可能不会自动解决所有依赖：

```bash
sudo rpm -ivh sysguard-1.0.0-1.noarch.rpm
```

## openSUSE

```bash
sudo zypper install ./sysguard-1.0.0-1.noarch.rpm
```

## Arch Linux / Manjaro（PKGBUILD）

从源码仓库克隆后，在项目的 `arch` 目录构建并安装：

```bash
git clone https://github.com/BuLuoChuan/sysguard.git
cd sysguard/arch
makepkg -si
```

请在构建前阅读 PKGBUILD，并确认构建脚本及其来源符合你的信任要求。

## 源码安装脚本

源码安装会将程序文件放入系统路径，需要 root 权限。下载并解压源码归档，进入解压后的 `sysguard` 项目目录：

```bash
tar -xzf sysguard-1.0.0-beta.1-source.tar.gz
cd sysguard
sudo ./install.sh
```

单独下载的 `install.sh` **不能脱离完整源码目录运行**，它需要同级的 `lib/`、`bin/` 和 `data/` 文件。

卸载源码安装：

```bash
sudo ./install.sh --uninstall
```

## 启动

安装完成后，从应用菜单启动「系统管家 / SysGuard」，或以普通用户身份运行：

```bash
sysguard
```

**不要使用 `sudo sysguard` 启动 GUI。** 需要管理员权限的操作会单独由 polkit 请求授权。

## 卸载

根据安装方式选择对应卸载命令：

```bash
# Debian / Ubuntu
sudo apt remove sysguard
# 若需同时移除包配置
sudo apt purge sysguard

# Fedora / RHEL
sudo dnf remove sysguard
# openSUSE
sudo zypper remove sysguard
# 通用 RPM
sudo rpm -e sysguard

# Arch / Manjaro
sudo pacman -R sysguard

# 源码脚本安装：进入源码目录
sudo ./install.sh --uninstall
```

卸载前请检查由你手动创建或修改的系统配置。有关功能回滚方式见 [[权限模型与安全注意事项|Permissions-and-Safety]]。
