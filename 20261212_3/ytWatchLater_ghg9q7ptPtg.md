# Claude Code Review, explained

Anthropic 的 code review 團隊分享：當 agent 寫的 code 遠超過人能逐行讀的量，唯一可行的方法是讓 agent 自己 review，但前提是先解決「什麼才算好的 review」與「能不能信任它抓的東西」這兩個難題。

## 核心論點
- 規模問題已經壓垮人工審查：Anthropic monorepo 每日變更從五月約 2,500 件衝到九月高峰超過 30,000 件，人工一天頂多處理十幾到上百個 PR。
- 各團隊自建 review bot 造成碎片化，一個 PR 可能同時被六到十個 bot 從不同角度看，彼此衝突、互相蓋台。
- 好的 review 不是抓得多，而是抓得準：只標出會壞掉既有功能、開安全漏洞、沒做到 PR 該做的事，或違反團隊規範的問題。
- 團隊用三個指標調校：從曾造成 incident 的 bug 建 eval 看召回率、追蹤工程師對每個 finding 的實際處置、統計一個 PR 要幾輪才過關。
- 只看 incident 是因為那才真正改變行為；只求「找到所有東西」會讓真 bug 淹在噪音裡。
- 原本 65% 的內部 PR 一輪就通過，調整後升到 78%。
- 準確度靠兩段式架構：finder agents 從不同視角找問題，verifier agents 再判斷這個 finding 是否成立、是否屬於真正重要的類別、是否早就存在。
- 只有足夠多 reviewer 同意，finding 才會被保留；到三月為止，工程師標記為錯誤的比例不到 1%。

## 關鍵洞察
- 拿 incident 當 eval 基準，是因為它代表「真的會改變你行為」的 bug；用「抓到多少」當指標會激勵系統亂槍打鳥。
- 當 PR 作者也是 agent 時，review-fix 迴圈會失控：曾出現幾十輪、甚至五十輪的來回，original intent 被磨到面目全非。這是 human-in-the-loop 假設失效後才浮現的新失敗模式。
- 解法是把 review 範圍限制在「這次改了什麼」，並在找到一個 bug 後橫向掃描同類問題，讓作者一次修完。
- 團隊刻意避免 overfit 到自家 codebase：把 Anthropic 特有的規範放進各 repo 的 review.md，而不是塞進通用產品，這樣模型才不會把內部慣例強加給所有使用者。
- 可遷移的方法是先建指標再改系統：一次只改一個變數，只保留讓數字變好的改動。

## 金句
> "A reviewer can score well on that eval simply by flagging everything. But then the real bugs get lost in the noise."
>
> "We saw some really crazy intent drift there, where the original intent of the PR was so different from the code that actually came to the other end."

來源：https://www.youtube.com/watch?v=ghg9q7ptPtg
