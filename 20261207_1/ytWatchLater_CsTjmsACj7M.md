# Rust Can Speed Up Any App (Without a Full Rewrite)

不用整個重寫，只把真正慢的那 5% 搬到 Rust，就能讓 Python 腳本快上百倍；這支影片示範開源工具 Fast Anything 如何自動做到這件事。

## 核心論點
- 社群有個玩笑：任何專案用 Rust 重寫就會快一千倍。影片說這只對一半，因為你根本不必全重寫，只要換掉真正慢的那幾個函式。
- Fast Anything 是開源工具，上架十天就在 GitHub 拿到五千顆星。它內建一個 Python 範例：造七百個客戶姓名、其中約三分之一有錯字，兩兩比對找出只差一到兩個字元的組合，共約 24 萬次比較。
- 原生 Python 版跑約 5 秒；只把一個函式換成 Rust 後變成 42 毫秒，快 116 倍。
- 它的挑選邏輯來自 Donald Knuth 1974 年的說法：先量測再優化，別憑直覺猜。工具用各語言自己的 profiler 排出每個函式的耗時占比，跳過低於 2% 的，再判斷該函式能不能搬去 Rust。
- 搬的是「最外層的迴圈」而不是最核心的數學函式。因為 Python 呼叫 Rust 要轉換進出參數，若只搬小函式就得跨界 24 萬次，成本會吃掉一切；搬外層迴圈則只跨界一次。
- 正確性靠錄製真實呼叫來驗證：改動前先跑一遍，存下每次的輸入與輸出；Rust 版建好後重送同樣輸入，答案必須全部一致。工具還保留每五次呼叫中的一次不給 agent 看，避免它照抄答案，並補上空 list、infinity、非英文姓名等刁鑽輸入。全部相符才啟用，若 Rust 版反而更慢就維持關閉。
- 這條路只適合有明顯重運算的程式，例如解析、比對、大量數學。若時間都花在等資料庫或 API，profiler 找不到單一慢函式，就沒東西可搬。

## 關鍵洞察
- 116 倍不是全靠 Rust。一部分是 Rust 跑同一個迴圈本來就快，另一部分是移植版把工作拆到所有 CPU 執行緒平行跑，所以加速幅度會隨核心數變動。這句話很重要，因為它提醒你「Rust 很快」這種說法常把平行化算進去。
- Knuth 的原話常被斷章取義成「不要優化」。影片特別指出同一段其實說了：別放過那關鍵的 3%，但要先量測出它在哪。工具就是這句話的機械化版本。
- 錄製輸入輸出、留一手不給 agent 看，本質上是在逼你的專案先有可信的單元測試。反過來說，工具只能覆蓋它跑過的真實呼叫，沒走到的分支等於沒驗證。
- 代價是維運：你的 repo 裡會出現一段沒人寫過、沒人懂的 Rust，只能用一個環境變數關掉，但它仍然是你的責任。
- 全量重寫的歷史成本很真實：fish shell 從 C++ 改寫成 Rust，原本估半年、實際花近兩年。所以先跑 profiler 看清獲益，比重寫的浪漫更實際。

## 金句
> "Premature optimization is the root of all evil." 同一段還補了一句：forget about the small speed ups about ninety-seven percent of the time, but not to pass up the critical three percent.

來源：https://www.youtube.com/watch?v=CsTjmsACj7M
