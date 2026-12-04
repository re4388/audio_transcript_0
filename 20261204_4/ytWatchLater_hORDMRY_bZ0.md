# Fei-Fei Li's $8B World Model

Atlas 讓「預測下一個視角」成為空間智慧版的「預測下一個 token」：一個目標撐起文字生圖、環景與機器人模擬，AMD 八十億美元買的是被算力而非資料卡住的路線。

## 核心論點

- **Atlas 是 World Labs 第二個模型。** 前作 Marble 直接生成 3D 表示（Gaussian splats），被這個中介格式卡住。
- **轉向：預測目標從「3D 表示」換成「新視角畫面」。** 3D 退為內部隱性狀態，顯式輸出是新位置的影像。
- **架構是自迴歸擴散 transformer。** 雙向擴散如 Sora 品質好卻不可互動；教師強制可互動卻受曝露偏差所苦。團隊改用擴散強制，讓噪聲進度獨立。
- **從零訓練是刻意的賭注。** 數千萬美元成本，業界多拿現成模型後訓練；World Labs 選擇自己掌握資料、架構與訓練堆疊。
- **瓶頸是算力，不是資料。** 團隊已看到 scaling law，資料還能大量取得；2026 年 9 月宣布 AMD 八十億美元收購案，Fei-Fei Li 任首席科學家。

## 關鍵洞察

- **珍貴處是「單一自我監督目標」。** 不必為每個任務重設 loss；環景只是六個視角，文字生圖只是沒有起始視角的新視角預測。
- **World Labs 在重演 ImageNet 劇本。** 1400 萬張標註曾被批「太大不實用」，連指導教授都勸退；隔年 Jia Deng 半夜來電說古老演算法好得離譜，那就是 AlexNet。
- **影片模型與 3D 重建是兩條路。** NeRF 為單一場景最佳化，Sora、V-JEPA、Genie 從海量影片學通用先驗，Atlas 賭兩者並存。
- **real-to-sim-to-real 接進機器人訓練。** 三支 iPhone 影片重建房間與抓取任務，搬進物理模擬器跑百萬次平行訓練，飛輪才閉環。

## 金句

> "The next view is our next token."
> —— 下一個視角，就是我們的下一個 token。

> "In terms of scaling, I think we're mostly compute bottleneck at this point."
> —— 就 scaling 而言，我們現在主要卡在算力。

來源：https://www.youtube.com/watch?v=hORDMRY_bZ0
