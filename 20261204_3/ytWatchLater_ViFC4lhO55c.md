# Give Me 54 Minutes, I'll Give You 200+ Hours of System Design Knowledge

作者把 200 小時的 system design 學習濃縮成四個章節：資料怎麼流、資料庫怎麼選、資料庫底層怎麼運作、資料怎麼跨系統傳輸。

## 核心論點

- System design 本質只有三件事：資料的產生與流動、系統的圖形結構（user → API → app server → database），以及失敗時怎麼辦。三者講清楚，面試就講完九成。
- 所有題目（Facebook、Uber、銀行、LeetCode）第一層長得一樣。先畫出最基本的 request flow，再一層層加 load balancer、database sharding、read replica、cache、message queue。
- 系統要可靠、可擴展、可維護。面試問「為什麼要處理 failure」，答案就在這三個字。
- 失敗來自三處：硬體（磁碟、斷網，甚至鯊魚咬海底電纜）、軟體（bug、null pointer、無窮迴圈）、人為（打錯 config）。對策是測試、staging、漸進式 rollout、快速 rollback、可觀測性。
- 垂直擴展有天花板，只能買更大的機器；水平擴展可以近乎無限，代價是要處理多台機器之間的協調與單點故障。
- SQL 與 NoSQL 的選擇看三點：join 的數量與資料複雜度、需不需要強一致性。銀行、訂票、庫存這類要 ACID 的場景用 SQL；其餘用 NoSQL，schema 乾淨、擴展性好。
- 資料庫底層只有兩條主路線。LSM tree（Cassandra）：memtable 加 write-ahead log，滿了 flush 成 SSTable，背景 compaction 合併，寫快讀慢。B-tree（Postgres、SQLite）：頁面式樹狀結構，讀快，但會寫 WAL、頁面分裂造成空間浪費。
- 資料傳輸的格式是取捨。JSON 可讀但體積大、大數字會掉精度、不能放 binary；protobuf／Avro 約只要一半大小；gRPC 走純 binary，適合內部服務與高頻交易。message queue 則把生產者和消費者解耦，順便當緩衝。

## 關鍵洞察

- **先畫圖，再談優化**。多數人卡住是因為想一次講完所有元件；其實面試官要的是你能從最簡單的圖開始，被追問時才往上加。這讓準備成本大幅下降。
- **讀寫比例決定資料庫選型**。LSM tree 寫快、B-tree 讀快，這不是學術細節，而是「這個系統是 read-heavy 還是 write-heavy」這個問題的答案。知道原理，選型才有依據，也才不會被 AI 給的預設答案牽著走。
- **編碼與相容性是分散式系統的隱形稅**。新舊版本一定同時在跑，backward compatibility 沒做好，改個欄位就讓舊 client 全部掛掉。
- **失敗是常態，不是例外**。規模一大，故障天天發生；能講出 staging、canary、rollback、observability 這套流程，比背出名詞更能說服面試官你待過生產環境。
- **特殊資料庫只在對的 domain 才有分數**。time series DB（InfluxDB、Druid）和 columnar database 在監控、衛星、自駕車這類場景是關鍵，但一般面試不必硬塞。

## 金句

> "System design is at a high level pretty simple."
> （system design 在高層次上其實很簡單。）

> "That is like ninety percent of the interview is what I've described."
> （我剛講的東西大概就是面試的九成。）

> "Software doesn't just magically work."
> （軟體不會自己神奇地運作。）

來源：https://www.youtube.com/watch?v=ViFC4lhO55c
