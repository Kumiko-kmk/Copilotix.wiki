# 配置解析与翻译服务

Copilotix 不提供或代付第三方 API 凭据。服务的额度、费用、地区限制及数据处理方式以服务商当前说明为准。

## MinerU：PDF 解析（必需）

1. 在 [MinerU Token 管理页](https://mineru.net/apiManage/token) 注册或登录并申请 Token。
2. 打开 Copilotix「设置 → 服务连接 → MinerU」，只粘贴 Token 本身，不要加 `Bearer` 或其他前缀。
3. 点击「测试连接」，成功后点击「保存全部更改」。
4. 确认凭据状态为已验证后，再创建解析任务。

Copilotix 使用 MinerU 在线 v4 API 解析 PDF；不包含本地解析模型。解析时 PDF 会上传至 MinerU 提供的地址。

## 中文翻译服务

翻译服务可按需配置。启用的服务会按设置顺序尝试；失败时可能回退到下一个已启用来源。只希望向特定服务发送文本时，请关闭其他翻译来源并保存设置。

| 服务 | 用途 | 凭据与接入 |
| --- | --- | --- |
| Qwen / 千问 | 中文翻译 | 阿里云百炼 API Key；当前模型 `qwen-mt-plus` |
| DeepSeek | 中文翻译 | DeepSeek API Key；当前模型 `deepseek-flash` |
| Bing | 翻译及回退 | 应用内无需填写 Key，依赖第三方网页接口 |
| 腾讯 TranSmart | 翻译及回退 | 应用内无需填写 Key，依赖第三方网页接口 |

Bing 与 TranSmart 的可用性受第三方网页接口影响；更可控的体验可配置 Qwen 或 DeepSeek。翻译请求会将相关文本发送给实际调用的服务。

### Qwen

1. 登录[阿里云百炼控制台](https://bailian.console.aliyun.com/)并开通相应服务。
2. 在 API Key 管理中创建凭据，并确认其适用于北京地域及当前 DashScope 地址。
3. 确认业务空间和权限允许调用 `qwen-mt-plus`。
4. 在 Copilotix 的 Qwen 卡片填入 Key，测试连接后保存。

当前接入地址为 `https://dashscope.aliyuncs.com/compatible-mode/v1`。不同地域的 Key 与接入域名可能不兼容；请以[百炼 API Key 文档](https://help.aliyun.com/zh/model-studio/get-api-key)为准。

### DeepSeek

1. 在 [DeepSeek 开放平台](https://platform.deepseek.com/)注册或登录。
2. 在 [API Keys 页面](https://platform.deepseek.com/api_keys)创建 Key。
3. 检查账号余额与模型调用权限。
4. 在 Copilotix 的 DeepSeek 卡片填入 Key，测试连接后保存。

当前接入使用 `https://api.deepseek.com` 和 `deepseek-flash`；详见[官方文档](https://api-docs.deepseek.com/zh-cn/)。

## 验证、保存与凭据安全

「测试连接」成功后仍需选择「保存全部更改」。Copilotix 会验证候选凭据，将有效凭据保存在 Windows 凭据存储中；界面只显示掩码和验证状态。单个字段失败时，按字段提示修正，不要把真实 Token 或 Key 发到 Issue、截图或聊天中。

服务地址及模型由当前版本固定。不要将一家服务的 Key 填入另一家的设置项。文库备份不包含系统凭据；重新安装或在另一台电脑恢复文库后，需要重新配置服务凭据。
