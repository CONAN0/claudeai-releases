# claudeai

claudeai 是基于 [Claude-Cage](https://github.com/Lee-xeo/Claude-Cage) 维护的独立桌面发行版。

本仓库提供安装包、SHA-256 校验文件及所含第三方组件的许可与对应源码附件。[查看已发布版本](https://github.com/CONAN0/claudeai-releases/releases)

## 使用原作者签名和更新的桌面入口

想要桌面显示 **claudeai** 名称和星芒图标、由原作者提供应用更新，可以使用这个快捷方式包。

1. 安装 [Claude-Cage 上游正式版](https://github.com/Lee-xeo/Claude-Cage/releases/latest)。已安装原版完整桌面客户端可直接进行下一步。
2. [下载桌面快捷方式 ZIP](https://raw.githubusercontent.com/CONAN0/claudeai-releases/main/shortcuts/claudeai-desktop-shortcuts.zip)，完整解压，打开“安装说明.html”。Windows 双击 `Windows/Create shortcut.cmd`，macOS 双击 `macOS/Create claudeai Shortcut.command`，Debian / Ubuntu 运行 `sh Linux/create-shortcut.sh`。
3. 双击 **claudeai** 即可打开原版 Cage。窗口与“关于”显示上游名称和图标。Windows 和 macOS 完整版在应用内接收上游更新，按提示保存工作并重启。Linux 使用上游 Debian 包更新。

原作者的签名覆盖其原版安装包和程序。快捷方式由 CONAN0 单独提供。此前安装过下方独立预览版的用户，需要另行安装原版，原版使用独立的数据目录。

## 下载 0.2.5-preview.1 测试版

| 平台 | 下载 |
| --- | --- |
| Windows x64 | [下载安装器](https://github.com/CONAN0/claudeai-releases/releases/download/v0.2.5-preview.1/Cage-0.2.5-preview.1-windows-amd64-setup-unsigned.exe) |
| macOS Apple Silicon，macOS 14 及以上 | [下载 DMG](https://github.com/CONAN0/claudeai-releases/releases/download/v0.2.5-preview.1/claudeai-0.2.5-preview.1-macos-arm64-preview.dmg) |
| macOS Intel，macOS 14 及以上 | [下载 DMG](https://github.com/CONAN0/claudeai-releases/releases/download/v0.2.5-preview.1/claudeai-0.2.5-preview.1-macos-amd64-preview.dmg) |
| Linux x64 | [下载 DEB](https://github.com/CONAN0/claudeai-releases/releases/download/v0.2.5-preview.1/Cage-0.2.5-preview.1-linux-amd64.deb) |

[版本说明、校验文件与第三方源码](https://github.com/CONAN0/claudeai-releases/releases/tag/v0.2.5-preview.1)

测试版提供手动下载安装。Windows 和 macOS 测试包尚无发行签名，系统可能显示发布者提示。正式签名版将使用本仓库作为更新源，安装前提示保存工作。

## 署名与许可

原项目由 Claude Cage contributors 与 Sylvain Zimmer 等贡献者维护，主项目使用 MIT 许可。保留的许可说明见 LICENSE、NOTICE 和 THIRD_PARTY_LICENSES。安装包所含第三方组件按各自许可分发。

Claude 名称与 Logo 归 Anthropic 所有。此发行版由独立维护者提供，与 Anthropic 无隶属或背书关系。
