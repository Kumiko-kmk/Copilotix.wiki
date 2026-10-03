# Copilotix 使用指南

Copilotix 是面向论文阅读的 Windows 桌面应用：导入 PDF，经 MinerU 在线解析并调用所选翻译服务生成简体中文文本，然后在同一窗口中对照阅读、标注和导出。

## 快速开始

1. 从 [GitHub Releases](https://github.com/Kumiko-kmk/Copilotix/releases) 下载 ZIP（推荐，含安装与校验资料）或独立 `setup.exe`。
2. ZIP 下载后完整解压，运行 `setup.exe`；安装位置可自定义，桌面图标可取消。
3. 首次启动后配置 MinerU Token 和需要的翻译服务。
4. 选择 PDF 开始解析，在任务管理中打开完成的文档。

## 指南

- [配置解析与翻译服务](Service-Setup)：API Key 申请、验证与翻译源顺序。
- [处理第一篇论文](First-Paper)：导入、任务状态、原文对照、标注与导出。
- [常见问题](FAQ)：凭据、解析失败、译文部分完成与文件位置。

## 重要说明

- 当前正式导入格式为 PDF。Markdown 是解析、翻译和导出的内容格式，不支持直接作为源文件导入。
- PDF 解析和翻译需要网络服务。上传前请查看所选服务商的条款和隐私政策；程序不会随安装包提供服务商密钥。
- 安装、升级、个人资料位置与卸载清理步骤以仓库版本化的 [Windows 安装指南](https://github.com/Kumiko-kmk/Copilotix/blob/master/docs/WINDOWS_INSTALLATION_ZH.md) 为准。
- 技术架构、隐私边界与发布规范见 [仓库 README](https://github.com/Kumiko-kmk/Copilotix/blob/master/README.md) 和 [工程文档索引](https://github.com/Kumiko-kmk/Copilotix/blob/master/docs/README.md)。
