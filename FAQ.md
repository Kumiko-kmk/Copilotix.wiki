# 常见问题

| 问题 | 建议检查 |
| --- | --- |
| 无法开始解析 | MinerU Token 是否已验证并保存；PDF 是否超过本地大小限制；网络是否可用 |
| 测试连接失败 | 凭据是否属于正确平台、是否过期；检查网络、余额、地域和模型权限 |
| Qwen Key 正确但不可用 | 检查 Key 的地域是否匹配当前 DashScope 地址，以及是否具备模型权限 |
| 没有 Qwen 或 DeepSeek Key | 可启用 Bing 或 TranSmart；它们依赖网络和第三方网页接口，可用性可能变化 |
| 任务长时间排队或解析失败 | 查看任务错误信息，检查服务额度和网络，再重试 |
| 部分内容仍是原文 | 查看任务是否为「部分完成」；公式、代码及按规则保护的内容也不会作为普通正文翻译 |
| 更改保存位置后旧文件没有搬过去 | 新位置只影响后续任务；既有文档仍保留在原位置 |
| Markdown 图片分享后无法显示 | 确认关联图片一并保存；或改用完整结果 ZIP |
| 只下载 `setup.exe` 可以安装吗？ | 可以。独立 Setup 已内嵌完整运行时；若使用便携版，则须保留完整运行目录，不能只移动 `Copilotix.exe` |
| 只复制 `Copilotix.exe` 后程序无法运行 | 便携运行需要同目录的 DLL、PAK 和 `resources/` 等文件；请保留完整目录或使用安装包 |
| 能否直接导入 Markdown？ | 当前正式支持 PDF 导入；Markdown 是解析、翻译和导出的内容格式 |
| 卸载会删除文库或设置吗？ | 默认保留；如需清除，需在卸载精灵选择并再次确认。详见[安装指南](https://github.com/Kumiko-kmk/Copilotix/blob/master/docs/WINDOWS_INSTALLATION_ZH.md) |

提交问题时，请提供应用版本、Windows 版本、复现步骤和经过脱敏的错误信息。不要公开发布 API Key、Token、论文正文或包含个人资料的数据库。请通过 [GitHub Issues](https://github.com/Kumiko-kmk/Copilotix/issues) 反馈一般问题；安全漏洞请遵循仓库的 [Security Policy](https://github.com/Kumiko-kmk/Copilotix/blob/master/SECURITY.md)，不要发到公开 Issue。
