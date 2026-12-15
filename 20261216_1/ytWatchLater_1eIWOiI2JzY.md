# 先別蓋工廠：AI agent 研發團隊該懂的 Software Factory｜Lauren Tan × Matt Palmer

Software Factory 不是先買或先蓋的自動產線，而是「觸發器加一個可信的回圈」；先把回圈修好、做出有人用的產品，再談自動化。

## 核心論點
- Lauren Tan 稱 Software Factory 是 weasel word，定義太模糊，予人一種要先買或先蓋工廠的錯覺。
- 工程師的槓桿移向框架、函式庫、語言層，產品工程師和有品味的一般使用者正在合流。她的團隊自建框架 Dune，把工程品味寫進去，讓少寫程式的設計師、PM 也能安心交付上線功能。
- 工廠只有兩部分：可信回圈加自動觸發。低信任回圈是 agent 寫得差、人來驗證；跳過這步直接自動，只會產出上千個待審 PR 並燒掉 token。
- 讓回圈可信靠一座倒金字塔，越往下越貴：程式碼本身、靜態分析、驗證、給 agent 的文字規則、人工審查。原則是每次人工糾正，都想辦法往上推成自動檢查。
- 文字規則（skills、AGENTS.md）不便宜：每次對話都佔 context，上千則 skill 一開場就吃掉可觀 token，還要跑 eval，換模型要重驗。
- 給 agent 跟人一樣的工具（如 log）以縮短 feedback loop。品味靠做一千次累積；品味和詞彙限制你寫得出什麼 prompt。
- 新手陷阱是先蓋工廠，像買頂級裝備卻不練球技。Matt 說軟體工廠是改進產品順帶長出來的，等回饋忙不過來再自動化。

## 關鍵洞察
- 自動化會放大既有品質。低品質 T 恤的量產速度沒有意義，先修品質再談吞吐量，否則人類變成審查瓶頸。
- 檢查往下推有實際複利。CI 就算沒載入對的 skill 也能擋下問題，不必靠人審，成本從人力換成程式。
- 瓶頸從寫程式移到判斷品質。知識取得幾乎免費後，品味和詞彙成為差異化來源。
- 導入前該問的不是怎麼蓋，而是現在的回圈信得過嗎。

## 金句
> If my factory is producing really low quality t-shirts, I do not want to figure out throughput. Figure out quality first.
> A factory is a trigger in a loop.
> Given enough tokens, all bugs are shallow.

來源：https://www.youtube.com/watch?v=1eIWOiI2JzY
