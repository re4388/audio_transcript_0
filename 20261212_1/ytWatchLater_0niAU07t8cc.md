# Anthropic Just Released A New Way Of Using Claude Code

Anthropic 工程師 Adi Ozmani 主張，多數人只用掉 agent 一小部分能力，原因是訓練資料裡的時程是「人類的時程」，加上我們從沒把大事交給 agent 試過；解法是四段式升級流程與兩支 prompt。

## 核心論點

- 模型的訓練資料充滿「人做人用」的計畫書，所以它吐出來的時程是人工時代的時程，不是 agent 時代的時程。
- 我們習慣只派小任務給 agent，驗證範圍就到此為止；於是誤以為那就是它的上限。
- 成長分四級：2x（用 MCP 與 skills 加快同類小功能，人負責 review）、5x（多 agent 並行，人負責 coordinating）、10x（一次交付整組功能，人負責驗證）、100x（不談怎麼做，只談該做什麼、該砍什麼）。
- 多數人卡在 2x，卻自認已在 10x。
- 要 agent 想大，就得把 prompt 推到「有點妄想」的程度，並明說可以 bold、可以 boiling the ocean。
- 第一支 prompt：假裝你是兩人新創，用最新 AI 工具搶你的客戶，問它從哪開始、不做什麼、使用者現在在忍什麼、兩週內能做出哪一個。
- 第二支 prompt：宣告建造變便宜十倍，把每個估時除以 30，再列出阻礙並分成真實限制、繼承限制、驗證缺口三類。
- 失敗任務寫進 impossible.md 並標原因（需求不清／無法驗證／模型真的做不到），新模型出來時整份重跑。

## 關鍵洞察

- 「除以 30」不是承諾，是探針：就算做不到，也讓你看見時間原本花在哪裡，並讓你更早拿到真實使用者回饋。
- 三類阻礙裡最該擔心的是驗證缺口。agent 做壞功能跟做好功能一樣快，所以動手前必須先把「done」寫成可檢查的東西。
- 沒有視覺測試就沒有品味判斷，改用 prototype skill 先做可快速改動的網頁原型，再讓 coding agent 對齊。
- Slop Meter：用 learnings.md 記錄每次你要求 undo 或修正的原因；檔案變長，就是該收緊檢查的訊號。當「做」比「規劃」便宜，就別規劃，直接讓 agent 做幾版比較。
- 最後一擊：多數「agent 做不到」其實是需求不清或無法驗證，不是模型上限；限制你的往往是自己的野心。

## 金句

> "Agents can do way more than we give them, and you just have to change how you work with them."
>
> "Your prompts should feel a little delusional."

來源：https://www.youtube.com/watch?v=0niAU07t8cc
