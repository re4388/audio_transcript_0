# 25万分钟都不够？Spark这么大的项目也要省CI？

Spark 的 CI 額度一週 25 萬分鐘仍不夠用，作者說明原因與一連串省資源的做法，並指出 AI 大量寫程式讓 CI 成本成為新問題。

## 核心論點
- Apache 專案共用一個 GitHub Actions 池，ASF 規定每個專案每週最多 25 萬分鐘、每個 workflow 併發上限 20，超標就會持續收到警告。
- Spark 專案大、歷史久、測試貴，一次 Post Merge CI 可達 18 小時 runner time、跑九萬多個測試；加上多個 active branch、backport 與 scheduled CI，量體遠超一般專案。
- 因為資源不夠，Spark 不做完整測試矩陣，只挑代表性環境，例如 4.1 的 Python 只跑 3.11 與 3.14，ARM 與 macOS 只跑 3.12，這是明確的 trade off。
- pre merge CI 很早以前就推給貢獻者：PR 的測試跑在貢獻者自己 fork 的 repo，只有 merge 後的 CI 才用專案額度。
- 第一線最佳化：把 `time.sleep` 改成 eventually 加 timeout、把 I/O-bound 測試改成多執行緒、讓 `import pyspark` 對第三方套件 lazy import（memory profiler 只在開啟功能時才需要）。
- 全域做法：用 Grip 建 module 依賴圖做 smart test selection、共用以 compile 好的 Spark artifact、把檔案歸類到大 module 以便略過未變動的部分。
- 最後仍不夠，master 改成取樣 CI，每十個 commit 只跑一次；release branch 因為每個 commit 都重要，仍維持每個 commit 都跑。
- 額度持續吃緊的根因：功能與測試只增不減（backward compatibility 不允許刪老測試），加上 AI 讓 commit 量暴增，曾有一週被 committer 合進三百個 commit。

## 關鍵洞察
- CI 額度不是免費的抽象資源，而是 shared pool 裡的時間與機器；「public repo 無限」其實受併發數限制，換算下來一週也只有約二十萬分鐘。
- 把 pre merge 推給貢獻者是架構層級的節省，效果遠大於逐條修慢測試，因為它把成本從「每次更新 PR」移到貢獻者自己的帳號。
- 慢測試的處理順序應該是先修愚蠢的（sleep、序列化 I/O），再談選擇性略過；前者是純收益，後者要靠依賴圖且容易牽一髮動全身。
- AI 寫 code 變快後，瓶頸從「寫」移到「驗證」；測試機無法跟著免費擴張，所以「只跑有用的測試」會是新 test framework 的核心需求，而非選配。

## 金句
> 你在 AI 瘋狂的寫的時候，你的測試機也在瘋狂的轉，而這些機器都是要錢的。

> 測試是要跑在機器上面的，測試需要花時間的。

> 等少了可能沒等到，等多了純浪費時間。

來源：https://www.youtube.com/watch?v=MxxNZg-LyaI
