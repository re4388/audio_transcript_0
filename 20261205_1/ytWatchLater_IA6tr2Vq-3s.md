# 7 agent orchestration patterns backed by research

多 agent 協作不是越多越好：照「協調稅」與各別研究挑對模式，比堆 agent 數量有效。

## 核心論點
- 很多人的 agent 團隊是靠「感覺」組的：主管 agent 配幾個下屬、分角色。講者要問的是「這樣真的有效嗎」，答案是：解更難的問題，不代表要開更多 agent。
- 概念叫 coordination tax（協調稅）。經典笑話：「一個開發者一個月做完的事，兩個開發者要兩個月。」中間管理層越多，損耗越大。
- 模式一 Builder + Verifier：同一個 agent 檢查自己的產出，表現不如開一個 fresh context 的獨立 verifier 去查。就像人類互相 code review。
- 模式二 拆 lane：工作能乾淨切開（frontend、backend、docs）時，分開給不同 agent 會提升生產力；但若是強序列的工作（打地基→柱子→屋頂），多 agent 反而扣分。
- 模式三 Best of N：多個 agent 平行跑不同解法，用 deterministic tests／evals 選出贏家。有自動測試時特別有效（像西洋棋能自動判斷強弱）；沒有自動檢查時仍有用，但效果打折。
- 模式四 Council of Models：不同模型家族各自提案，再互評投票，評分時不告訴評審哪個點子來自哪個模型。不同公司的模型能互補盲點，適合設計、架構這種沒有自動正解的工作。
- 模式五 Team of Reviewers：每位 reviewer 專攻一個面向（UX、程式簡潔、教學性、安全性）。這個做法同時有一九九五年的老研究與較新的 AI judge 研究支持：專精比泛泛而談更容易抓出問題。
- 額外一條：用一個 coordinator 管多個 thread 會遇到「中間人失真」。解法很土但有效——把你的原始指令逐字轉貼給 worker，不要讓它改寫成摘要。

## 關鍵洞察
- 這些模式是「指引」不是「規則」，可自由混搭。講者自己也說：每個零件都有研究支持，但整套組合沒有；只是實務證據夠強，值得當預設。
- 決策的關鍵不是 agent 數量，而是「工作能不能並行」與「有沒有自動判準」。這兩題決定你該用拆 lane、Best of N，還是單線做完。
- 他實際跑過的組合是：Council of Models 做設計與架構 → Builder + Verifier 寫程式 → Team of Reviewers 收尾，有問題再跑一兩輪。這對應到「設計階段沒有自動正解、實作階段有測試」的差異。
- Demo 是一週內用純 C++、零依賴從零寫出物理與模擬函式庫（含光影、滑動、聲波），約六十億 tokens、八萬行程式。重點不是規模，而是模式對了之後，產出規模可以很大。
- 為什麼重要：多數人憑直覺把 agent 當組織圖在排，結果花在協調的成本吃掉並行的好處。先判斷任務形狀，再決定架構。

## 金句
> "If one developer is able to solve a problem or build a project in one month, two developers will be able to solve the same problem in two months."

> "These patterns are meant to be more guidelines than strict rules."

來源：https://www.youtube.com/watch?v=IA6tr2Vq-3s
