# Shipping Every Day in a Highly Regulated Environment • Anders Sveen • YOW! 2025

在高監管的數位身分系統裡，速度與穩定不是取捨，只要換一套思維就能每天部署。

## 核心論點
- 作者團隊只有四、五個開發者，在 Bank ID 這種受 eIDAS 認證的環境下，每天仍能部署 2–10 次到 production。
- 關鍵心態轉變：production 裡可以有「已上線但未釋出」的程式碼。用 feature toggle、尚未接線的程式、或沒人持有的 role 把未完成的功能藏起來。
- 每次上 production 都逼你把風險評估嵌進每個 change：會不會壞？風險多高？要不要用 toggle 或 logging 再釋出。
- 開發者不要一直說「我還沒做完」卡在分支上，要往小步驟、快回饋移動。
- 認證的重點不是「零風險」，而是「管理風險」：接受、降低、轉移（例如買保險），最後由管理層簽核殘餘風險。
- Auditor 不是來刁難，是來挖出你實際有什麼、怎麼做。誠實、別硬拗，一起把東西做完才是目標。
- 團隊刻意讓幾乎所有開發者都取得 trusted role，都能部署、都能 approve 彼此的 PR，避免瓶頸。
- 把每日變動的需求放在最高安全區，用最嚴格的例行程序自動化，而不是退到 air-gapped 地下室的 USB 流程。

## 關鍵洞察
- 標準寫的是「networks or zones」，很多人讀成實體網路與防火牆數量，於是做出又脆又難維護的架構。要看穿字面，抓它真正關心的風險。
- 用 Cilium 這類 software-defined networking 做邏輯分區、預設全拒、只放行指定流量，比手動維護 IP 與 port 的防火牆更宣告式、更少設定錯誤。這對「合規一定很慢」是直接反證。
- 把 pipeline 與 GitHub repo 設定本身也納入版控、走 PR、綁定專屬 identity，讓「只有那個身分能部署到 production」，等於用工具把「沒有單一人能搞壞系統」變成結構性保證。
- 真正的缺口是「之後的狀態」：多數組織只在年度稽核前做一次大掃除。continuous compliance 應該變成 fast loop，持續偵測 drift、出 dashboard 與告警。
- 作者建議用 LLM 寫腳本抓取 Kubernetes、Azure 的網路設定並持續比對，把心力放在工具與 guardrail，而不是生成更多要維護的程式碼。

## 金句
> "If it hurts, do it more frequently."
>
> "There's a lot more wiggle room here than a lot of people know."

來源：https://www.youtube.com/watch?v=bT3uEOvakA0
