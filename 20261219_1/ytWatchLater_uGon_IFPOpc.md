# This New Release Just Gave Claude Code Its Own Skydive

OpenAI 的 Skydive 只能用在 ChatGPT 裡，開源替代品 Freefall 讓 Claude Code 等 agent 也能用語音操控整台 Mac，而且聆聽時不消耗方案額度。

## 核心論點
- Skydive 讓 agent 接手你的裝置：全程看螢幕、邊聽邊做，還能在螢幕上標出位置。官方說原本 11 分鐘的電腦操作縮到約 2 分鐘。
- 速度來自它拿掉舊的 computer use。舊方法每按一次都要等一張截圖，Skydive 改成持續共享螢幕加語音輸入。
- 但 Skydive 只給 Pro 方案使用，而且聆聽和工作時都在消耗額度。
- Freefall 是 GitHub 上的開源 Mac 應用，能搭 Claude Code，也能用 API key 接其他模型。它只在做事時才用 token。
- Freefall 不全程截圖。它讀取系統提供的按鈕清單來找目標，清單不夠才截圖；模型一次規劃好幾步，產生第一步就開始執行。
- 防護有兩層：模型被要求在做風險動作前先問你；Freefall 自己也會在 send、buy、delete 前停下來。
- 安裝後要開四個權限：accessibility、screen recording、麥克風、語音辨識。
- 三個設定建議先調：暫停判定調到最大（約 1.5 秒）、模型從 Haiku 換成 Sonnet 或 Opus、每任務步數調高（預設 40，最高 200）。常用流程可寫進 Custom Instructions 當口令。

## 關鍵洞察
- 快的原因不是模型變快，而是資料來源換了：按鈕清單取代逐次截圖，延遲和 token 都下降。
- Claude Code 內建的電腦操作只能動已安裝的 App；Freefall 走你的瀏覽器，能處理會擋 agent 的網站。
- 遇到密碼、同意條款和送出前，工具會停下來交給人確認。步調可以放慢，但風險由人把關。
- 把重複工作變成一句口令，等於讓 agent 記住你的做事方式。

## 金句
> "Skydive lets your agent take over your device."
> "It wasn't because the model got fast. It was because Skydive got rid of computer use."
> "Freefall doesn't use up your plan while it's just listening because it only uses tokens when it's doing something for you."

來源：https://www.youtube.com/watch?v=uGon_IFPOpc
