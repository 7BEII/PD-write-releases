# PD-write 正式版发布仓库

本仓库仅用于托管 **PD-write** 各平台正式版安装包及自动更新清单（latest.json），源码保存在私有仓库中。

## 📥 下载安装包

前往右侧 **[Releases（最新版）](https://github.com/7BEII/PD-write-releases/releases/latest)** 下载对应平台安装包：

| 平台 | 文件名 | 说明 |
| --- | --- | --- |
| **Windows 10/11 (x64)** | PD-write-Setup-vX.Y.Z.exe | 完整图形安装向导（原生 WebView2 桌面窗口 + 系统托盘 + 自动更新） |
| **Windows 热更新包** | PD-write-win-payload-vX.Y.Z.tar.xz | 供客户端「一键检查更新」后台静默下载覆盖使用（无需手动下载） |
| **Android (7.0+)** | PD-write-vX.Y.Z.apk | 已签名移动端 APK，支持直接覆盖升级 |
| **macOS (Apple Silicon)** | PD-write-vX.Y.Z-macOS-arm64.dmg | 原生 Cocoa + WKWebView 桌面应用（随 Mac 构建同步发布） |
| **自动更新清单** | latest.json | 包含最新版本号、更新日志、下载地址与 SHA-256 校验值 |

## 🔄 自动更新说明

- **Windows 桌面端**：启动时自动在后台检查 latest.json，发现新版本会弹窗提示，点击 **「立即更新」** 即可自动下载、校验 SHA-256、原地覆盖并重启；也可右键右下角托盘图标点击 **「检查更新」**。
- **数据安全**：覆盖更新只替换程序文件，笔记数据、Notion 同步配置、主题与窗口尺寸均保留在用户数据目录中不会丢失。
