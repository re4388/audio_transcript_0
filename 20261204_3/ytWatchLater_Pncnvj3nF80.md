# 这个Skill让AI化身成你的学习导师！

用 Matt Pollock 開發的 Teach skill，讓 AI 把一個知識領域拆成一節節輕巧的課，學完再出下一課。

## 核心論點
- Teach 是一個能讓 AI 扮演學習導師的 skill，作者是 Matt Pollock，可從他的 GitHub 取得安裝指令。
- 安裝時可選 agent 與安裝範圍；作者實測在 Claude Code 裝進 project 後找不到，要把隱藏的 `agents` 目錄改成 `.claude` 才生效。
- skill 會自動建立一套檔案結構：`mission` 放學習目標、`resources` 放參考資源路徑、`reference` 放既有教材、`lessons` 放課程、`learning records` 放學習紀錄。
- 用法很簡單，在指令後面加一句提示詞（例如「教我 TypeScript」），agent 就照 SKILL.md 的規範建課。
- 一節課刻意做得很短，只講少量知識點，附一個小測驗，並告訴你下一步學什麼；說「下一課」就生成下一節。

## 關鍵洞察
- 課程規範全寫在 SKILL.md 裡，動手前先讀它，就能看懂作者的設計思路，也知道 AI 為什麼這樣安排檔案。
- 沒有提供 `reference` 教材也能直接開課，這個結構是為了之後逐步補充資料而留的位置。
- 每課輕巧是刻意的：少量知識點加小測驗，讓人一點一點累積，而不是一次被灌大量內容。
- 用本地模型跑出來的課程頁面樣式較簡陋，但流程（講解 → 測驗 → 下一步）仍完整可用。

## 金句
> 它每一節課都設計得非常輕巧，並不是反饋給我們很多的知識點。這樣也能幫助我們一點點的去積累，去學習一個新的知識。

來源：https://www.youtube.com/watch?v=Pncnvj3nF80
