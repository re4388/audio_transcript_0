# 學 agent 還是 skill？先聽懂 Anthropic 這場演講

agent 留一個通用的就好，專業知識寫進 skill；對大多數人來說，先學寫 skill 比學做 agent 划算。

## 核心論點
- agent 比想像中通用：程式碼是操作數位世界的通用介面，Claude Code 本身就能當通用 agent。
- 通用 agent 像 IQ 三百的天才，很聰明，但缺你這一行的專業，也不會吸收你的經驗。
- 補專業不必另做 agent，給它一本手冊就行。skill 是一組有組織的檔案，核心是 SKILL.md，寫名字、描述和步驟。
- 漸進載入：agent 平常只讀每個 skill 的名字和描述，用到才載入全文，所以能裝幾百個。
- MCP 和 skill 分工：MCP 負責連上外部工具和資料，skill 負責提供專業做法。
- 架構上只有一個 agent，換領域是換 MCP 和 skill 庫，不是換 agent。
- 用電腦歷史類比：模型像處理器、執行環境像作業系統、skill 像應用程式層。為每個用途重做 agent，等於每寫一個軟體就重寫作業系統。
- 只有做 AI 產品、要把 agent 交給客戶的人才需要懂 agent 怎麼做，其餘多數人該學寫 skill。

## 關鍵事件時間軸
- 00:00:15 開場提問：該學做 agent，還是寫 skill
- 00:00:29 演講背景：去年十一月紐約 AI Engineer 大會，題目〈別做 agent，改做 skill〉
- 00:02:44 skill 的定義：就是一個資料夾，裡面一份 SKILL.md
- 00:03:25 漸進載入，一個 agent 能裝幾百個 skill
- 00:03:41 Mahesh 接手，說明 MCP 負責連外、skill 負責專業
- 00:05:45 對外標準化：格式公開為 Agent Skills，之後捐給 Linux Foundation
- 00:06:27 Anthropic 用 1,000 個 agent 合寫一份數學證明的實驗
- 00:07:12 三種做 skill 的方法：skill-creator、先做一次再轉、錄螢幕

## 關鍵洞察
- 專業的護城河在你手上，不在模型。模型會一直變強，但公司的做法和你的經驗只有你寫得出來，寫進 skill 才留得住。
- 選資料夾是刻意的。人本來就會建資料夾，能壓縮傳給同事，agent 也讀得懂，成本低又能流通。
- 標準化讓 skill 變成跨平台資產。同一份 skill 在 Claude、ChatGPT、Cursor 都能用，投資不會綁死在單一產品上。
- 錄螢幕真正珍貴的是「畫面看不到的理由」。你為什麼跳過某一步，那個判斷才是專業，所以邊做要邊說。
- 學習門檻不同。做 agent 要會寫程式，寫 skill 只要能把做法講清楚，所以財務、法務這些非工程角色也能參與。

## 金句
> MCP 負責連上外面的世界，skill 負責提供專業。
> 別為了每個用途，再重做一個 agent。agent 用現成的就好。

來源：https://www.youtube.com/watch?v=CYu_FxAv1eo
