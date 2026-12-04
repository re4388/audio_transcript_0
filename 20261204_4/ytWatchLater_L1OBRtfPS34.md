# Stanford CS146S: How always-on agents work

把「模型在 loop 裡呼叫 tool」這個簡單 harness 搬到雲端、給它自己的電腦與記憶、讓它被事件喚醒而不是被 prompt 喚醒，就得到一個能連續工作數週的 persistent agent。

## 核心論點

- 開發者與 AI 協作已經歷四個時期：複製貼上 ChatGPT 的程式碼、terminal 裡的 coding agent、專屬 app 平行跑多個 agent、到現在的 always-on agent。每次演進都是把「人在迴圈裡」的位置往後推一格。
- always-on agent 的三個關鍵差異：跑在 server／雲端而非你的筆電、有自己的 Linux 機器（檔案、瀏覽器、桌面）、像同事一樣知道何時該安靜、只在有重要進度時才回報。
- 喚醒它的來源不只是打字：Slack 訊息、email、會議、cron 形式的 routine 都可以觸發，中間經過一層 router 去重並判斷「這件事值不值得打擾使用者」。
- 架構是 thin client / thick server。client 與 server 之間只有一個 tool：send to user，其餘重工具（跑 shell、讀檔、叫 cloud agent、錄螢幕）都放在 server，因此手機、桌面、Slack、email 各種 client 都能共用同一套後端。
- 用 durable workflow（Temporal）而不是單純的 job queue：失敗重試時從中斷的那一步接續，而不是把前三步全部重跑。
- harness 加了 subagent 這層：主 agent 只當 orchestrator，把昂貴的 tool call 丟給有獨立 context 的 helper，只收回結論，於是產品「感覺」有無限 context。
- context engineering 的核心是省 token：tool 定義與 system prompt 在呼叫之間保持靜態以命中 prompt cache、tool 只放名字讓模型自己搜尋、長輸出寫進檔案、必要時趁 cache 還熱時先做 compaction。
- 系統會自我演化：內圈是每天找 bug、改 harness／prompt、用 eval 驗證；外圈是每隔幾個月用這些失敗案例訓練新模型，再灌回產品。

## 關鍵洞察

- 「無限 context」其實是工程騙術，不是模型能力。真正發生的是主 agent 的 context 被刻意保持稀疏，昂貴工作外包給 subagent，歷史壓縮成摘要，其餘靠檔案系統現查。這解釋了為什麼檔案與 shell 指令這麼重要：模型不需要記得，只要能查。
- prompt cache 命中率是這類產品的成本結構本身，不是小優化。agent 每次呼叫幾乎都重送整段對話，只有尾端新增的訊息是未快取 token；一次 cache miss 就等於整個系統的 bug，所以改 prompt、加 tool、跑 A/B test 都要設計成不破壞快取順序。
- 能力階梯的順序是便宜的先用：先看對話裡已知的、再查 plugin／MCP、再上網搜尋、再開瀏覽器、最後才用整個桌面，全部失敗才問使用者。這條階梯同時是成本策略與「像同事」的體驗設計。
- 安全上，auto review（另一個模型審查每個 shell command）在盲測中常勝過人類逐條批准，因為人會疲乏。真正還沒解決的是 prompt injection：email、webhook 這類 untrusted input 不能當成使用者指令。
- 「刪掉產品」這個原則的推論是：今天的模型永遠是最差的一版，六個月後 UI 可能要整個重寫。所以該做的是最小介面加上對下一代模型的押注，而不是把現在的形狀固化。

## 金句

> "You close your laptop and the process stops."

（你把筆電蓋上，process 就停了。）—— 這正是 always-on agent 要解決的起點。

> "Assume that the models today are the worst they'll ever be."

（假設今天的模型是它們未來最差的一版。）—— 所以產品要設計成可以被下一代模型刪掉重寫。

> "If there's a cache miss, it's kind of like a bug in the system really."

（出現 cache miss，基本上就等於系統有 bug。）—— 說明 prompt cache 在長時運行 agent 裡的地位。

來源：https://www.youtube.com/watch?v=L1OBRtfPS34
