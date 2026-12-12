# NeoClash 下载

基于 sing-box 的原生代理客户端。本仓库提供 Windows 和 macOS 安装包、版本说明与 SHA256 校验文件。

## Windows · x64 / ARM64 1.3.58

| 电脑 | 安装包 | 完整目录 ZIP |
| --- | --- | --- |
| Windows 10/11 · Intel / AMD 64 位 · 1.3.58（.NET Framework 4.8+） | [下载 x64 Setup.exe](https://github.com/niujt/NeoClash-Releases/releases/download/windows-native-v1.3.58/NeoClash-1.3.58-Windows-Native-x64-Setup.exe) | [x64 ZIP](https://github.com/niujt/NeoClash-Releases/releases/download/windows-native-v1.3.58/NeoClash-1.3.58-Windows-Native-x64.zip) |
| Windows 11 ARM64 · 1.3.58（.NET Framework 4.8.1+） | [下载 ARM64 Setup.exe](https://github.com/niujt/NeoClash-Releases/releases/download/windows-native-v1.3.58/NeoClash-1.3.58-Windows-Native-arm64-Setup.exe) | [ARM64 ZIP](https://github.com/niujt/NeoClash-Releases/releases/download/windows-native-v1.3.58/NeoClash-1.3.58-Windows-Native-arm64.zip) |

正常退出托盘中的旧版，运行对应架构 Setup，覆盖安装到原目录后打开 NeoClash。订阅和设置会保留。也可以通过应用内「更新」下载安装。从 1.3.46 发起更新时，按提示手动打开新版。从 1.3.47 或更高版本发起的更新会在自检通过后自动重开。Electron 用户使用 Setup 迁移。

1.3.58 合并启动和刷新后的自动测速，每次最多同时测试 4 个节点。断线后先试当前节点和本地备用节点，仍未恢复时才请求订阅。整次自动恢复的订阅请求共用 10 秒。

订阅和连接体检现在会区分 DNS 解析、代理隧道、测试站点、订阅响应和网络不可达等错误。

保留可选 TUN 与企业 VPN 会话隔离。Windows EXE / Setup 未做 Authenticode 签名。TUN 和企业引擎的既有管理员授权要求不变；真实企业登录与业务访问仍需在目标电脑确认。

## macOS 1.2.81 · build 114 · Apple Silicon

需要 macOS 14 或更新版本，目前正式版支持系统代理，TUN 暂不支持。

[下载 NeoClash-1.2.81.dmg](https://github.com/niujt/NeoClash-Releases/releases/download/macos-v1.2.81/NeoClash-1.2.81.dmg)

内置 Sparkle 的版本可从「NeoClash → 检查更新…」安装 1.2.81。应用确认系统代理已恢复后才准备安装，完成后会重启。手动安装请先正常退出旧版，再打开 DMG，将 NeoClash.app 拖到「应用程序」并选择替换。

1.2.81 减少批量测速、筛选与排序时的重复计算，改善部分 AnyTLS 订阅节点的连接兼容性。安装包使用 Apple Development 开发签名，未完成 Developer ID 签名与 Apple 公证。

当前公开的 macOS 安装包适用于 Apple Silicon。

## 更新说明与校验

[macOS 1.2.81 发布说明](https://github.com/niujt/NeoClash-Releases/releases/tag/macos-v1.2.81) · [macOS 对应 SHA256SUMS.txt](https://github.com/niujt/NeoClash-Releases/releases/download/macos-v1.2.81/SHA256SUMS.txt) · [所有版本](https://github.com/niujt/NeoClash-Releases/releases) · [客户端源码](https://github.com/niujt/NeoClash)

[Windows 1.3.58 发布说明](https://github.com/niujt/NeoClash-Releases/releases/tag/windows-native-v1.3.58) · [Windows SHA256SUMS.txt](https://github.com/niujt/NeoClash-Releases/releases/download/windows-native-v1.3.58/SHA256SUMS.txt)

Windows 双架构 CI 验证了 WPF 界面、真实内核、系统代理恢复和安装升级卸载。

## 保留版本

- macOS 上一版 [1.2.80（Apple Silicon）](https://github.com/niujt/NeoClash-Releases/releases/tag/macos-v1.2.80)
- Windows 原生上一版 [1.3.57（x64 / ARM64）](https://github.com/niujt/NeoClash-Releases/releases/tag/windows-native-v1.3.57)
- Electron [1.2.0 Windows 安装包与源码](https://github.com/niujt/NeoClash-Releases/releases/tag/windows-v1.2.0)和[完整源码归档](https://github.com/niujt/NeoClash-Releases/releases/tag/windows-electron-archive-v1.2.0)

## 第三方组件

安装包内含 [sing-box](https://github.com/SagerNet/sing-box)，使用 GPL-3.0-or-later 许可证。Windows 内核为稳定版 1.14.3 的证书指纹修复版 `1.14.3-neoclash.1`，仅回移上游整张证书 SHA256 校验；许可证、补丁、构建信息与修改后的对应源码归档随包提供。macOS 同样使用证书指纹修复版内核。
