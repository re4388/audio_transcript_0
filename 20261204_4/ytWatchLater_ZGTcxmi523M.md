# 【公開課】Google 的機器天天壞，為什麼結果還是對的？｜MIT 分散式系統｜上集

一次把 MIT 分散式系統課（6.824，現 6.5840）前七堂上完：不追求機器不壞，而是假設隨時有東西在壞，照樣算出對的答案。

## 核心論點

- **故障是日常。** 一臺機器一年壞一次很可靠，湊到一千臺卻平均每天壞三次。加上網路線、交換器、風扇，壞掉是常態。設計前提因此是「一定有東西在壞」，不是「想辦法不讓它壞」。
- **MapReduce 用「重做」解掉計算故障。** 大工作切成互相獨立的 Map 與 Reduce 小塊，Master 記著每塊交給誰；機器沒回應就改派別臺。因為 map/reduce 只能看自己手上的資料，同一塊做幾次結果都一樣，重做才安全。
- **慢的機器比壞的更難處理。** 硬碟快壞、機器被別的工作擠滿，都會拖住整個工作。MapReduce 在收尾時把剩下的工作多派一份給閒置機器，誰先完成用誰的。從 Master 眼中，很慢和死掉長得一樣。
- **AI 訓練踢到鐵板。** Meta 訓練 Llama 3 的論文記錄：54 天內中斷 419 次，平均約三小時一次。萬張顯示卡同步走，壞一張就得整個重啟，所以改用 checkpoint：定期存檔，出事從上次存檔重來。
- **GFS 存三份，但接受不一致。** 大檔案切成 chunk，每塊三份，Master 只記位置表、不經手資料。寫入時 primary 決定位置、secondary 照做；訊息一掉、客戶端一重送，副本就出現重複或空洞。GFS 只保證「至少寫一次」，其餘交給應用程式用編號、檢查碼擋掉。
- **要完全一致，就得等。** VMware FT 複製整臺虛擬機，主要機收到的每個中斷、封包都送給備援機照抄。備援機若沒收到請求而主要機已回覆，客戶重送就扣兩次錢。解法是 output rule：回覆送出前先等備援機確認，代價是每趟多一個來回。
- **你分不出「壞了」和「斷線」。** 兩臺都活著、只是網路斷了，兩邊都以為對方死掉、各自上線改資料，就是 split brain。所以 GFS 用租約、VMware FT 用外部裁判，每個系統最後都靠一臺不能壞的機器做決定。
- **Raft 用多數決拿掉那臺裁判。** 伺服器改單數，任何決定要過半同意；三臺斷開一定是一邊兩臺、一邊一臺，少數那側永遠湊不到票。任期、心跳、隨機選舉逾時避免同時參選；記錄過半寫好才算 committed。新領導者看最後一筆的任期誰新，不看誰的記錄最長。

## 關鍵洞察

- **重做很廉價，前提是操作確定性、輸入還在。** 計算可以重做，資料不能重來。所以 MapReduce 之後必須馬上問「資料怎麼存」，才有 GFS。今天寫 retry 也該先問同一件事。
- **一致性是被定價的。** 為了快而分散，分散就一直壞，為了耐壞就複製，複製就會不一致，要一致就得等。GFS 對搜尋結果寬容、對廣告計費嚴格，是產品判斷而非技術潔癖。
- **冪等與「記得自己做過什麼」是一體兩面。** at most once 靠請求編號擋重複，但對方重開若忘了編號，重複就溜回來；Raft 要求把 log、term、votedFor 寫進硬碟，理由完全一樣。
- **隨機是協調工具。** 三臺計時器同時響會一直分票卡死，Raft 不設計更聰明的協調，而是讓每臺抽不同的等待時間。與其讓大家講好，不如讓大家錯開。
- **好想法要等十五年。** Paxos 與 View Stamped Replication 在一九九〇年前後就有，卻到 2006 年 Chubby、再到 etcd／Kubernetes 才普及。技術正確與被採用是兩回事。

## 金句

> If you're building systems out of thousands of computers, then even if each computer can be expected to stay up for a year, with a thousand computers, that means you're going to have like about three computer failures per day.

> You cannot tell whether another computer is dead or not. All you know is that you stopped receiving packets from it.

> Any two majorities overlap in at least one server. And it's really that property, more than anything else, that Raft is relying on to avoid split brain.

來源：https://www.youtube.com/watch?v=ZGTcxmi523M
