# AI Agents Are Reverse-Engineering Apps. This Tool Fights Back (BLA)

AI agent 現在一分鐘就能拆開 Electron app 並算出授權金鑰；開源工具 BLA 用假程式碼與假 source map 讓分析變慢變貴，但擋不住認真的對手。

## 核心論點
- AI 逆向工程已從專家花幾天，變成 agent 幾分鐘跑完。
- BLA（blind LLM agents）是 MIT 授權的 TypeScript 工具，可當 MCP server、CLI 或 Vite、Webpack 外掛。
- 它不鎖檔案，而是針對 agent 的弱點：token 預算、追蹤深度、對證據的信任。
- 手法是 poison、exhaust、hallucinate：塞入逼真的假程式碼、誘餌邏輯與假 source map，讓 agent 走進死路。
- 代價是體積：示範 app 從幾 KB 漲到約 25 MB，授權檔從 30 行變成近 200 KB，上架前得先算過下載與更新的成本。
- 它是一層額外防護，不是完整防禦；不改變 app 行為，只增加大小。

## 關鍵事件時間軸
- 00:00 開場：app 上線一週就被 agent 拆開、找到 source map、看穿授權機制。
- 00:52 介紹背景工具 RIA，能自動拆包、追呼叫鏈。
- 01:41 說明設計思路：不阻止開檔，而是讓分析的 AI 看不清。
- 02:31 拆解三種手法與 benchmark：38 秒拉長到 17 分鐘以上。
- 03:20 未保護的 app 實測，agent 不到一分鐘交出可用 key。
- 04:17 加上 BLA 最強設定，檔案膨脹到 25 MB。
- 05:08 重測：agent 更吃力、燒更多 token，但仍拿到同一把 key。
- 05:56 成本對照：24,000 token／4 美分，變成 140,000 token／63 美分。

## 關鍵洞察
- 目標不是無法破解，而是不划算；對大量自動化掃描，成本上升就足以讓它放棄，這是和傳統防盜版思維最大的差別。
- 授權檢查必須跑出正確答案，所以邏輯不可能完全藏住，這是本質限制。
- 要攻擊 AI 的分析流程，而不是只改變數名稱；傳統 obfuscator 對 agent 幾乎無效。
- 小示範就漲了約 6 倍 token、15 倍費用，真實專案差距只會更大。
- 也提醒：Electron 的 ASAR 不是保險箱，放在裡面的秘密都算公開。

## 金句
> 與其阻止別人打開你的檔案，不如讓做分析的那個 AI agent 看不清楚。（Instead of trying to stop someone from opening your files, it tries to blind the AI agent that's doing the analysis.）

> 它讓自動化分析變慢變貴，但沒辦法讓你的 app 無法被破解。（This tool is aimed at making automated AI analysis slow and expensive, but it can't make your app impossible to crack.）

來源：https://www.youtube.com/watch?v=2dT6H0qyCk4
