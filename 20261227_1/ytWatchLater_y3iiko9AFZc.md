# Is Skydive Even Worth It for 5 Hours a Week?

作者實測 OpenAI 的電腦操作 agent「Skydive」，並比較兩個開源替代品 Freefall 與 Open Sky，看它們能不能追上 Skydive。

## 核心論點
- Skydive 不再每步截圖再等，而是把畫面持續串流給模型，OpenAI 說比舊版電腦操作快十倍以上。
- 但 ChatGPT Pro 的 100 美元方案每週只給約 5 小時額度；Plus 試用約每週 1 小時；英國、瑞士、EEA 的 Pro 用戶當時還用不到。
- Freefall 完全開源，支援 OpenAI、Claude、Gemini 等模型，也能接本機模型。
- Freefall 先判斷請求能不能自己處理；開檔案、切分頁、捲動這類指令不呼叫模型。實測一個模擬指令約 24 毫秒。
- Freefall 有 dry run、guide、background、drive 四種模式，預設要確認才送出訊息、刪東西、付款或輸入憑證，連按兩次 Esc 可急停。
- 可透過 MCP 把桌面控制權借給 Claude Code、Codex 等 coding agent，操作沒有好用 API 的軟體。
- Open Sky 支援 Mac、Windows、Linux，Mac 版有簽章；可完全用本機的 Qwen3-VL 看畫面，資料不離開電腦。
- 成本：Open Sky 估算每小時 30 條短語音指令，較小的 OpenAI 即時模型約 0.22 美元、較大的約 1.33 美元；租用 Skydive 攤下來每小時不到 5 美元。

## 關鍵洞察
- Skydive 的優勢不只是快，還有把螢幕理解、規劃和執行整合在一起；開源版目前是把各環節拆開，省下等待時間，不代表能穩定在真實桌面完成任務。
- Freefall 真正的設計亮點是把大規劃拆成「完成了嗎」「這步有風險嗎」這類小問題，交給更快的決策模型判斷，這是可以學的做法。
- 開源方案省的只是 app 本身；除非改用本機模型，API 費用仍要自己付，所以成本優勢取決於模型選擇。
- 這些專案都還很新：Freefall 的 Mac app 尚未簽章，Windows 與 Linux 版是預覽；安全機制再好也不能當作完全安全。
- 兩邊的「快」不能直接比：Freefall 的 24 毫秒是模擬環境下的即時指令，Skydive 則能在你還在說話時就開始動作，且持續監聽整個工作流程。
- 選型很簡單：已經付 Pro 就直接用 Skydive；想實驗與接 coding agent 選 Freefall；要跨平台與本機語音視覺選 Open Sky。

## 金句
> "The fastest AI call is the one we never actually have to make."

> "There's a difference between this fast benchmark and an agent working reliably inside our desktop."

來源：https://www.youtube.com/watch?v=y3iiko9AFZc
