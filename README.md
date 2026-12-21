# 隐文匣 PrivaVault

在 Windows x64 上批量处理 Word、Excel、PowerPoint 和 PDF。支持本机 OCR、原文对照、手工补遮与同格式副本导出。

**[下载最新版本](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/latest)**

| 文件 | 适用场景 |
| --- | --- |
| [Windows 安装版 · 1.0.0](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/download/v1.0.0/PrivaVault-1.0.0-win-x64.msi) | 双击安装到当前用户目录，创建桌面与开始菜单快捷方式 |
| [免安装版 · 1.0.0](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/download/v1.0.0/PrivaVault-1.0.0-win-x64.zip) | 完整解压到可写目录，运行 PrivaVault.exe |
| [SHA-256 校验文件](https://github.com/zhaijianxiao-hue/PrivaVault-Releases/releases/download/v1.0.0/SHA256SUMS.txt) | 校验下载的 MSI 或 ZIP 是否完整 |

本仓库只提供发行文件和下载说明。GitHub 自动生成的 Source code 压缩包只包含本仓库的说明文件。请使用上表提供的安装版或免安装版。

## 开始使用

1. 需要 Microsoft Edge WebView2 运行时。程序已包含 .NET 8 和离线 OCR 模型。安装包未做代码签名。
2. 首次使用请点击“载入示例”或“扫描件示例”，先试用虚构文档。
3. 拖入文件夹，勾选所需规则，识别后核对预览并另存副本。

## 注意事项

- 发布包不含 API Key。本地功能无需密钥。可选的集团模型功能需要另行授权和配置，使用前请逐项核对待发送内容。
- 复杂 PDF 会生成图片型副本。请检查漏识、跨行文字、印章与图案。机器识别结果不能代替人工复核。
- 1.0.0 版本不自动检查更新。请通过本页的最新版本链接获取后续版本。
