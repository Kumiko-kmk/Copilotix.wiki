# 配置解析、翻譯與問答服務

**適用版本：1.1.0。** Copilotix 不提供或代付第三方 API 憑據；額度、費用、模型許可權和資料處理條款以服務商當前說明為準。

## MinerU：PDF 線上解析

1. 登入 [MinerU Token 管理頁](https://mineru.net/apiManage/token)申請 Token。
2. 在「設定 → 服務連線 → MinerU」貼上 Token 本身，不加 `Bearer` 字首。
3. 點選「測試連線」，成功後點選「儲存全部更改」。
4. 確認已驗證，再建立解析任務。

解析使用 MinerU 線上 v4 API，PDF 會上傳至其提供的地址；安裝包不含本地解析模型。

![PDF 解析為 Markdown、圖片和來源定位資訊](https://raw.githubusercontent.com/Kumiko-kmk/Copilotix/master/docs/images/pdf-structure-source.png)

*處理流程示意圖：內容塊保留頁碼、座標框及來源資訊。這是概念圖，實際介面見閱讀工作台指南。*

## 翻譯來源與問答模型

| 服務 | 翻譯選擇項 | 論文問答選擇項 |
| --- | --- | --- |
| Qwen／千問 | `qwen-mt-plus` | `qwen-plus`、`qwen3.8-flash`、`qwen3.8-max` |
| DeepSeek | `deepseek-flash` | `deepseek-flash`、`deepseek-v4-pro` |
| Bing | 應用內無需 Key 的網頁翻譯 | 不支援 |
| 騰訊 TranSmart | 應用內無需 Key 的網頁翻譯 | 不支援 |

表中是 **1.1.0 內建選項**，不是對服務端可用性的保證；實際呼叫取決於帳號、地域、額度與服務商當前模型列表。當前版本不接受自定義模型名稱。舊自定義選擇回退到預設，歷史對話保留。

### Qwen

1. 在[阿里雲百鍊控制檯](https://bailian.console.aliyun.com/)開通服務並建立 API Key。
2. 當前應用地址為 `https://dashscope.aliyuncs.com/compatible-mode/v1`，對應北京地域。地域不同的 Key、域名和模型列表不能混用，見[官方 API Key 文件](https://help.aliyun.com/zh/model-studio/get-api-key)。
3. 確認業務空間和許可權支援所選翻譯／問答模型。
4. 填入 Qwen 服務卡片，測試連線後儲存。

### DeepSeek

1. 在 [DeepSeek 開放平臺](https://platform.deepseek.com/api_keys)建立 API Key。
2. 確認餘額與呼叫許可權。
3. 填入 DeepSeek 卡片，測試連線後儲存。

當前應用地址為 `https://api.deepseek.com`，服務細節見[官方文件](https://api-docs.deepseek.com/)。

### Bing／TranSmart

可用於翻譯與回退，應用內無需填寫 Key，但仍需網路，且依賴第三方網頁介面。它們不提供論文問答功能。

## 啟用、順序與共用憑據

在「設定 → 模型設定」啟用需要的翻譯服務，並設定順序。預設 **Qwen → DeepSeek → Bing → TranSmart**，跳過未啟用或沒有有效憑據的 Qwen／DeepSeek；失敗可能回退到後續已啟用來源。只希望向指定來源傳送文字時，請關閉其他來源並儲存。

問答共用相應服務在「服務連線」中儲存的 API 憑據，預設沿用翻譯服務商，面板可選擇已啟用的 Qwen／DeepSeek 與獨立問答模型。切換問答模型不修改翻譯模型。服務未啟用、憑據無效或未儲存時，問答會提示前往設定。

## 驗證與儲存

「測試連線」成功不等於已儲存，仍需點選「儲存全部更改」。單個欄位失敗時按提示修正。憑據儲存在 Windows 系統憑據儲存中，不寫入論文 `chat/`，也不包含在文庫備份裡。

問答首次傳送還需確認接收服務與資料範圍；更換接收服務可能需要再次確認。操作見[論文 AI 問答](https://github.com/Kumiko-kmk/Copilotix/wiki/Paper-AI-Chat)。公開反饋和截圖只保留掩碼及脫敏錯誤。
