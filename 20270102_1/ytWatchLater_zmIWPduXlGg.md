# Claude Code 背後在跑什麼迴圈？SWE-agent、SWE-bench 作者親自講｜Stanford 史丹佛 CS329Z 第十五堂精華

史丹佛 CS329Z 第 15 堂，SWE-bench 與 SWE-agent 作者 John Yang 講 coding agent 的定義、評估演變、harness 設計與新一代 benchmark：模型修 bug 的能力，很大一部分取決於它看到的介面。

## 核心論點
- coding agent 是放進終端機的 ReAct：下指令、看輸出、再決定下一步
- 評估從比對文字變成跑測試，互動從一次生成變成迴圈修正，題目從 LeetCode 變成真實 repo
- harness 是補模型弱點的第一道防線，包含工具、輸出呈現與 context 管理
- 模型後訓練過後會把 harness 的設計吃進去，Claude Code 的核心迴圈可以很簡單
- 2025 年中幾乎所有 AI coding 系統都是 agent 架構，前沿實驗室反而把 harness 練得簡單
- 2,000+ 條軌跡顯示 agent 不是亂試，第一步幾乎都是搜尋或重現 bug
- SWE-bench 已接近被解完，新評估轉向終端機任務、AI 研究、從零寫 codebase 與資安

## 關鍵事件時間軸
- 00:00:34 空白輸出讓模型以為使用者生氣，同一檔案刪了 10 次
- 00:09:58 SWE-agent 提出 ACI，改檔先過 linter、檔案一次看 100 行
- 00:12:31 harness 設計讓 SWE-bench 解題率從 1.31% 升到 12.47%
- 00:16:05 mini-SWE-agent 只有約 100 行；live-SWE-agent 讓模型自己寫工具
- 00:19:19 新評估：Terminal-Bench、MLE-bench、ProgramBench、CyBench

## 關鍵洞察
- 開場的刪檔事故說明：模型能力沒問題，問題出在它看到的介面；空白輸出要明講才安全。
- harness 的取捨都藏在細節裡，例如犯錯再修好的那段要不要留在 context；看分數也要看軌跡。
- 評估與模型形成循環：找出 agent 做不好的真實任務、大量造題後訓練、舊題失去鑑別度再找下一個缺口。
- 驗證不能只信 subagent 自報的數字，主對話要自己跑 build 與測試、故意弄壞程式確認測試會失敗，驗不到就標「做完、還沒驗證」。

## 金句
> 模型的能力沒有問題，問題出在它看到的東西。

> 最大的損失從來不是程式寫錯，而是改對了東西，卻驗錯了東西。

來源：https://www.youtube.com/watch?v=zmIWPduXlGg
