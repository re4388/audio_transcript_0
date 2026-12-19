# 我的工作已经进入了许愿式开发时代

作者以 OpenAI 新工具 Skydive 的極速體驗與自建多平台客戶端 Oclips 為例，說明軟體開發已進入「說出願望，AI 就實現」的許願時代，人的角色轉為定方向、設目標與把關。

## 核心論點

- OpenAI 的 Skydive 響應極快，有「言出法隨」的體感，說與做幾乎同步，能力貼近發佈會 demo。
- 作者以 Hermes Agent 為主力，透過 Telegram 調度，多數開發與影片工作都在手機上完成。
- 不滿 Telegram 的 session 要另開 group chat、缺少自訂 Avatar 等限制，週日下午自建 Oclips 客戶端，數小時內做出 iOS、Android、Mac 與網頁版雛形。
- 開發應從細節導向轉為目標導向：講清背景、目標與不可退讓的條件，讓 AI 自行實驗與迭代。
- Code review 主要由 agent 擔任；人類只負責方向、變更規模，以及防止未經核准的變更進 production。
- 作者坦言對工作前景的危機感加深，並憂慮當智力與體力都不再稀缺，社會對「人」的價值會如何重估。

## 關鍵事件時間軸

- 00:00 開場示範請 AI 打開 Chrome，準備新建 YouTube Channel
- 00:28 試用 OpenAI 的 Skydive，對其速度驚艷
- 02:05 說明以 Hermes Agent 搭配 Telegram 的日常工作流
- 05:49 動念自建客戶端 Oclips，數小時完成全平台開發
- 07:29 以 Opus 5.5 為例，宣告進入「許願模式」
- 08:30 介紹 AI 影片工作流，頻道營運幾乎全在手機完成
- 12:19 提出細節導向轉目標導向，以優化 latency 為例
- 18:34 談焦慮：擔心人類在頂層決策者眼中不再重要

## 關鍵洞察

- 真正的槓桿是工作流與工具打通，而非單一模型；完整的 feedback loop、evaluation 與 MCP 權限，才是敢放手許願的前提。
- 人類 review 的價值已從逐行讀程式碼，移到防止機器自行 deploy 或人類毫不知情的變更；這是治理問題，不只是技術問題。
- 事無巨細地指導 AI，等於替它戴上鐐銬；把背景與驗收標準說清楚，比規定改哪一行更有效。
- 作者焦慮的不是沒事做，而是稀缺性消失後，普通人對掌握決定權的少數人還意味著什麼。

## 金句

> 你說出你的願望，人類說出你的願望，我現在 grant your wishes。

> 你一步一步指導 model，這對 model 來說等於給他拴了一個鐐銬，讓他帶著鐐銬去跳舞。

> 你可以用 whatever way 去做這個減少，但是你不能有 quality regression。

來源：https://www.youtube.com/watch?v=1McvUtCMtoE
