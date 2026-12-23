# Rex: The First Non-Terminal Blocks

Rex 展示 non-terminal blocks：沒有 PTY 或 shell，畫面像終端機。

## 核心論點
- 實驗功能，僅 preview channel 可試，尚未穩定。
- Block 可宣告多種 UI paradigm；先出 terminal UI paradigm，日後再支援圖形介面。
- File system browser 是外部 plugin，走未來公開的 SDK，前後端未寫死它。
- Block 可註冊支援的檔案類型，由 Rex server 配對 opener，像 macOS 檔案關聯。
- 通用 viewer 能開 15 萬列 CSV、上色 JSON、轉正照片、不解壓開 zip，並擋 zip bomb。
- Block 公開 method 與 event：Claude 透過 selected file 取得中繼資料，經 Rex server 讀檔。

## 關鍵洞察
- 沒有 PTY 和 shell 卻畫在等寬網格上，所以能開圖形視窗、tab 和跨機拖放。
- 能力宣告取代螢幕 scraping：method 和 event 給 AI 結構化資料，像 MCP 或 skill。
- Opener 讓 block 解耦：browser 不必知道 viewer 存在，第三方 block 都能掛上。

## 金句
> "There's no actual terminal. There's no Pty. There's no shell."
> "This is not reading the screen. This is not sending keystrokes."

來源：https://www.youtube.com/watch?v=0alUVbKHQbw
