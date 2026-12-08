# PHP's biggest defender just rebuilt his life's work in Rust...

Taylor Otwell 用 AI agent 在兩個月內把 Laravel 重寫成 Rust 版，效能提升 18 倍，這象徵「程式語言選擇權」已從人類開發者轉移到 AI agent 手上。

## 核心論點
- 新的 Laravel 不是 FFI 外掛，也不是加速既有 app 的 runtime，而是基於 axum／tokio 的全新框架，編譯成單一 binary。Composer 套件、Blade、Livewire 全部不能用。
- 換來的是「世界上最嚴格的 code reviewer」：型別比對錯誤就 build 失敗、表單沒宣告權限就編譯不過、看起來像字串拼接的 raw SQL 在編譯期自動變成綁定參數。
- 效能數字：同一支小型 API（200 篇文章、10 位作者），Rust 版峰值 1,774 req/s，PHP 版 97 req/s；Laravel Go 版也有 10 倍。
- 但對終端使用者差別不大：一般約 50 req/s、中位延遲 62ms 對 78ms，人眼感覺不出來。真正的影響在雲端成本——PHP 多消耗 52% CPU。
- 公平地說，PHP 這邊跑在 FrankenPHP 上（Go 寫的 application server），所以嚴格講 PHP 也是靠編譯語言在撐。
- 建置時間仍是 PHP 大勝：Rust 冷啟動建置約 3 分鐘，PHP 只要 27 秒。
- 開發者工具早就在偷偷 Rust 化：Python 生態的 uv 與 Ruff、JS 的 Vite 與 Rolldown、Next.js 的 Turbopack、Tailwind v4。Bun 花 16.5 萬美元等值 token 從 Zig 換到 Rust，只換到 2% 效能。
- 關鍵是「沒有人需要學 Rust」：napi-rs 與 PyO3 把 Rust 編成原生模組，JS 開發者裝個套件就拿到快 50–100 倍的 linter，一輩子沒碰過 borrow checker。

## 關鍵洞察
- Rust 贏的不是「開發者偏好」而是「agent 偏好」。人類寫程式在意可讀性與醞釀速度，AI agent 在意的是編譯器能不能擋錯、執行期有沒有 GC 抖動。當作者從人變成 agent，語言的評分表就跟著換了。
- 這解釋了為什麼「醜」不再是缺點。Rust 語法醜、樣板多，對人類是摩擦，對產出程式碼的 agent 只是 token 成本；成本可壓，摩擦不可壓。
- 但 Rust 不是萬靈丹。微軟把 TypeScript 編譯器移植到 Go（更像既有程式庫），Prisma 把查詢引擎從 Rust 搬回 TypeScript（跨邊界傳資料的成本超過 Rust 省下的）。curl 作者 Daniel Stenberg 看了兩個 AI 重寫版本：18.5 萬行 C 變成 34 萬行 Rust，而今年 81 個已確認的 curl 漏洞裡，只有 14 個是 Rust 能防的類型。
- 所以真正被改寫的不是「哪個語言最好」，而是決策者。工具鏈的預設值一旦被 agent 改寫，人類的偏好就只能在事後抱怨——就像 PHP 開發者現在面對的處境。
- Laravel 這個 case 還有一個訊號：連「最會捍衛舊語言」的人都親手做了替代品。這比任何 benchmark 都更能說明生態的風向。

## 金句
> "Brother, I've been using PHP, let me do it."

> "PHP is the only language where you can choose between die and exit and get the exact same result."

> "So let's toast to PHP — it's been a dying language for 20 consecutive years."

來源：https://www.youtube.com/watch?v=ICptdNWO4S0
