# Python正式决定将JIT移出主分支

Python 的 JIT 正式 PEP 未在期限內被接受，主分支 JIT 程式碼將被移除，六年加速計畫終止。

## 核心論點
- Steering Council 6 月公告：JIT 開發暫停，PEP 若未在期限內被接受，就移除主分支全部 JIT 程式碼。PEP 836 在 10 月撤回，JIT 正式終止。
- 起點是 2020 年 Mark Shannon 的提案：兩百萬美元換五倍速。微軟贊助 Faster CPython Team，Brandt Bucher 帶頭做 JIT。
- JIT 在 3.13 以實驗功能登場，初期比 interpreter 慢；兩年幾乎沒提升，3.15 才穩定提升不到 10%。
- 代價是 bytecode 執行層更複雜、可讀性下降，這是喊停主因。
- 人力不足：JIT 曾只有 Brandt 一人全職；微軟裁撤團隊後，全職人力歸零。
- 技術阻力：要支援全部 C API、extension、debugger 與 trace/profile；Python 又太動態，例如回收物件會觸發 `__del__`。
- Meta 的 CinderX 以 extension 提供 JIT，降低 Python 自建 JIT 的價值。

## 關鍵洞察
- 這不是官僚：大社群需要先確認可維護性、相容性與時間表。
- JIT 在主分支直接開發多年才補 PEP，風險和審查成本都高。
- 大公司資源決定成敗：V8 有 Google，free threading 有 Meta；JIT 裁員後失去全職支持。
- 人力與技術限制同時出現，失敗不是單一原因。

## 金句
> 「給我兩百萬，還你一個五倍速的 CPython。」

來源：https://www.youtube.com/watch?v=zmSosroAvpY
