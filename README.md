# 隐文匣 PrivaVault

Windows x64 文档脱敏工具，支持 Word、Excel、PowerPoint 和 PDF，可本机识别、预览、手工补遮和另存副本。

**[下载最新版](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/latest)**

| 1.1.0 下载 | 说明 |
| --- | --- |
| [Windows 安装版（推荐）](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/download/v1.1.0/PrivaVault-1.1.0-win-x64.msi) | 双击安装，之后从桌面或开始菜单打开 |
| [免安装版 ZIP](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/download/v1.1.0/PrivaVault-1.1.0-win-x64.zip) | 完整解压到可写目录，运行 PrivaVault.exe |
| [文件校验值](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/download/v1.1.0/SHA256SUMS.txt) | 用于检查下载完整性 |

请下载 MSI 或 ZIP。程序内置 .NET 8 和本机 OCR 模型，需要 Microsoft Edge WebView2 运行时。GitHub 自动生成的 Source code 压缩包仅包含本仓库说明文件。更新签名 `.msi.sig` 供客户端校验，用户无需单独打开。安装包未使用 Windows 代码签名证书。

## 首次使用

1. 点击“载入示例”或“扫描件示例”，体验本机处理。公开包不含 API Key，本机功能无需密钥。
2. 使用可选的集团模型功能时，先接入集团网络。点击右上角齿轮，打开配置文件，填写获得授权的 `apiKey`，保存并刷新。请勿在 GitHub、截图或工作群中分享密钥和配置文件。
3. 勾选规则，识别后检查各份副本。准备模型补查时请先核对待发送的文字和局部图。外发前务必复核，尤其注意扫描件、手写信息和跨行内容。

## 更新

- 1.0.0 安装版用户请关闭旧版并直接运行新版 MSI，**不要先卸载**。原有安装配置会保留。
- 从 1.1.0 起，程序会在启动时检查新版本，也可以点击标题栏“检查更新”。确认后才下载安装。免安装版通过应用内更新时会转为安装版并迁移配置。
- 如果正在使用 1.0.0 免安装版，请保留旧目录中的本机配置，在新版设置中进行迁移。

本仓库仅用于分发无密钥的 Windows 版本。
