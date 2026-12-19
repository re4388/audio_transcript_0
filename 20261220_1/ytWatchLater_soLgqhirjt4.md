# 寫程式交給 AI 之後，工程師還剩什麼？五位重量級人物的共識與分歧

五位一路寫程式的人，對 AI 寫程式的衝擊有四點共識、三點分歧，而工程師剩下的價值是決定做什麼、驗證對不對、設計可靠的系統。

## 核心論點

- 五人的立場光譜：Boris Cherny 最積極，Simon Willison 高度認同，Satya Nadella 務實轉向，Andrej Karpathy 有條件認同，Kent Beck 明確反對「AI 寫程式已比人強」。
- 共識一：寫、測、改的內圈已交給 agent。Simon 近半年約 98% 程式由 AI 產出，Boris 自 2025 年 11 月起沒親手改過程式碼，Kent Beck 承認自己談手藝的書已過時。
- 共識二：程式碼變便宜後，瓶頸移到規格與驗證。Kent Beck 把 AI 稱為會給出「plausible」結果的神燈精靈，乾淨的程式不再等於可靠；AI 找漏洞的能力也讓資安問題像雪崩一樣出現。
- 共識三：思考可以外包，理解不行。模型能力是 jagged 的，底層記憶體行為、工程判斷和品味仍要懂，也要能判斷這個程式該不該寫。
- 共識四：工作越來越像工程主管。脈絡從工程師腦中移到 agent 那裡，能隨時中斷、切換多個專案；當過 team lead 的人適應最好。
- 分歧一：工程師會走更深專才，還是人人都是跨領域 builder。Boris 用印刷術比喻通才崛起，Simon 用水管工比喻專業仍不可取代；只會照規格寫程式的人最危險。
- 分歧二：軟體工廠能否全自動。Boris 往自動化推，Kent Beck 悲觀看待 Dark Factory，主張在功能之間停下來重構，保住未來修改的空間。
- 分歧三：更快樂還是更累。Boris 說從沒這麼享受，Simon 說從沒這麼費腦，稱為 AI mania，並提醒別量錯指標：程式碼行數和 Pull Request 數只是投入。

## 關鍵洞察

- **驗證是新的稀缺資源**：AI 讓產出變多，也讓「看起來對」變便宜；不建測試和人工審查，等於把雜訊當成果。
- **理解是下指令的前提**：Simon 能用簡短 prompt 叫 agent 做出三角定位系統，正因為他懂這件事做得到；不懂的人無法問對問題。
- **智慧與權限要分開**：Nadella 主張 agent 可以聰明，但不能直接握有權限，要當成內部風險管理，在架構上留一層可檢查的信任機制。
- **能改動的彈性就是價值**：Kent Beck 說軟體價值等於現有功能加上未來可做的選擇，重構和刪除不是浪費，是保本。

## 金句

> You can outsource your thinking, but you can't outsource your understanding.

> There's no human involved, there's no feedback, and that always goes off the rails.

> The one thing I don't think agents have is agency. That I still think is a uniquely human trait.

來源：https://www.youtube.com/watch?v=soLgqhirjt4
