# Node.js Release Working Group Monthly Meeting 2026-12-10

Release Working Group 討論 PQC 簽章提案、Node 27 的 module version 政策與釋出排程，尚無硬性決議，但確立「雙簽章過渡」方向。

## 核心論點
- 目前已有兩個 release 釋出，會中提到的版號在逐字稿中不清楚，與會者說會後再確認。
- James 提出在 Node.js release 加入 post-quantum（PQC）簽章：保留現有 GPG 簽章，額外發佈一份 PQC 簽章檔。與會者認為整體骨架合理，細節再議。
- 不採硬切換。若要換，必須先經歷「兩種簽章同時發佈」的過渡期，因為社群目前仍靠舊簽章驗證。
- 簽章工具傾向用 Sequoia（多數 Linux 發行版採用、相對成熟）。GNU PGP 的 PQC 實作與 OpenPGP 不相容，是障礙之一。
- 金鑰管理要新增獨立的 PQC keyring，不能把 v6 金鑰塞進現有 GPG keyring；現有 keyring 保持不動以免影響既有流程。有人願意在年底前對 release-keys 開 PR。
- 刻意維持演算法多樣性：現有金鑰混用 RSA 與橢圓曲線，避免全部押在同一演算法，一旦某演算法被攻破不會一次癱掉所有 release。
- Node module version bump：在 alpha 與 current 都可能更頻繁發生。建議在 API registry 保留原條目、另加 27 的新條目，而不是覆蓋。
- 標籤問題未定：不宜標成 semver-major，因為政策上並未把它當 semver-major；需要回頭確認 release 指南是否寫過對應說明。
- Node 27 尚無 release schedule issue，排程產生器疑似無法處理新版號字串；main 上積了約五十個 major 變更，傾向明年一月安排一次 major alpha。
- alpha 文件在官網不易被找到，但這偏向 website 團隊的問題；社群已大致共識 `latest` 不指向 alpha。
- 有人請求離線可下載的文件包。目前只發佈個別 HTML/JSON 與 all-in-one HTML，沒有 tarball；若要打包，主要由 Makefile 控制，屬 expected assets 變更，需先跨團隊討論。

## 關鍵洞察
- PQC 的瓶頸不在「能不能簽」，而在「別人能不能驗」。金鑰伺服器還不支援 v6 金鑰、工具鏈成熟度不一，先雙簽是唯一低風險路徑。
- 演算法多樣性是 release 韌性設計，不是技術債。全部統一反而製造單點失效。
- 政策已允許 bump module version，歷史上少用是因為會痛到生態；一旦 27 放寬 ABI 變動，文件與標籤流程就必須補齊，否則自動化會靜默出錯。
- major 變更積在 main 越久，最後一次爆量的風險越高，這正是 alpha 階段要分批釋出的原因。
- `latest` 這種 symlink 對自動化腳本很危險，因為它會在某天悄悄換掉 major 版本。

## 金句
> "We're not going to stop publishing the existing signatures on one day and the PQC signatures the next. There would have to be a transition where we publish both together."

> "I would rather people were not relying on those in automation scripts because it pulls the rug out from underneath you."

來源：https://www.youtube.com/watch?v=5_2WdIEiGuo
