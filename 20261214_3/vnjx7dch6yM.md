# AI 寫了兩萬行，他到底在哪些地方親自出手？ | Matt Pocock

**一句話總結**：一個大功能交出兩萬一千行 AI 程式碼，但人只在兩頭出手——開工前把需求問清楚（grilling），收工後把重複的錯變成規則（retro），中間全交給 agent 跑。

- 頻道／講者：Matt Pocock（TypeScript 教學者）
- 案例：自家開源工具 Course Video Manager 新增「縮圖加上圖解」功能，約 21,000 行程式碼
- 影片長度：9 分 26 秒

## 核心論點

AI 寫得多不等於人沒事做，而是把人的力氣集中到少數幾個「決定方向」與「決定標準」的節點。

他把工作切成兩類：
- **橘色（他親自出手）**：需求對齊、拍板用語、挑原型、審高風險改動、寫規則。
- **藍色（交給 agent）**：讀檔案、拆工單、並行施工、開 PR、產出留言草稿。

他最常被問到的誤解是「看到別人一長串 skills 清單，就每個小功能都照表全跑一輪」。他的做法是先看改動大小：
> if that diff is really small, then you can probably just one-shot the thing… But in this case, I know that the thing we're creating is pretty big, and so I'm gonna go with grill with docs.

## 完整流程（七步）

1. **`/grill-with-docs` 起題**：agent 先讀完整個專案，再反覆追問需求，把模糊想法逼成可用方案。
2. **在對話裡拍板用語**：這一步人一定要在場（見下方「命名」）。
3. **`/prototype` 做 2–3 個可操作原型**：他一次要三個，親手點過再選。
4. **`/to-spec` 寫成 GitHub issue**：約 47 條 user stories、實作決策、明確列出 out of scope，並連到本機原型分支。
5. **`/to-tickets` 拆成 9 張可並行的任務單**。
6. **`/implement-spec` 放它跑**：他估計 45 分鐘到 1 小時，回來已有整包 PR。
7. **`/retro-agent` 事後覆盤**：撈出這輪 30 多個工作階段與 12 條審查留言，追根因、開 issue、補檔案與 lint 規則。

> This is the point here where I would step away, where I would trust it to run AFK.

## 他親手出手的三個瞬間

### 1. 開題要給「Why」不是「What」

> If I give it the why, then the agent feels a lot more empowered to go away and actually produce a solution itself… Whereas if you come to it with a what, saying "I want to do xyz," then it will often not necessarily come up with that creative answer.

追問過程中最有價值的，是他自己答不出來的那一刻。他在第 14 題左右卡住，乾脆把腦中零碎想法全倒出來，反而讓 AI 給出他原本沒想到的方向（從空白畫布開始，再搜尋既有圖表貼上去）。

### 2. 命名：語言先定，資料模型才定得下來

> The reason we're so obsessed with language at this point is because the language is going to form the data model that everything else fits on top of.

AI 自作主張叫它 `thumbnail drawing`，他立刻喊停，因為 drawing 與 diagram 語意衝突；改成 `thumbnail diagram` 之後，資料表名稱也跟著定案。

### 3. 選原型：不順手的地方，只有手知道

三個版本親手試：
- **B 版**（把臉塞進畫布）太擠，出局。
- **C 版**（左右分割）最慘：左手看、右手調，還看不到自己的手指。
- **A 版**勝出，因為一個小細節：指標進入畫面時，手會變成 ghost 半透明。

> if it builds something that you don't like, that often tells you more than what you might get from something you do like.

## 審 PR：先分「能不能反悔」

兩萬一千行不可能逐行讀，他先叫 AI 拆成小包，再按「單向門／雙向門」分類。

> a two-way door… you can merge it and then revert it any time… whereas a one-way door is a PR that is merged and then is very difficult to unmerge. In other words, it might mess with some data.

十幾個 PR 裡只有一個被標為必須人工審查：additive migration（會動到資料庫結構）。其他快速掃過，留 12 條留言。

而且他看程式碼的目的不是這幾行對不對：

> I'm not just interested in what the code does. I'm also interested in the system that produced this code.

看到不喜歡的模式，就變成一條 lint 規則，讓它不再發生。

## Retro：一次修這輪，一次修「下次」

12 條留言追下去只有一個根因——專案的書面標準沒涵蓋這些點，舊程式碼甚至做了相反的事。於是 retro 直接開單：把禁令做成 lint 規則、修舊檔上千處違規、順手更新自己的 skills。

> this is often how my skills get improved: I raise issues about my own skills based on what I find in these retros.

## 關鍵洞察

- **人的價值在兩端，不在中間**：開始時對齊、結束時定標準；中間的產能交給 agent。
- **減少 agent 的決策空間**：`As soon as you ask an agent to make a decision, it might make a bad decision.` 決策越多，選錯的機率越高。
- **不要盲目照抄別人的 skills 流程**：小改動 one-shot 就好，大功能才值得整套 grilling。
- **覆盤的產物要變成結構**：留言不是修完就算，要變成 lint 規則、文件與 skill 更新，否則下次再犯。
- **單向門／雙向門是審查預算的分配器**：不是所有 PR 都值得同等注意力。

## 金句摘錄

- 「The more decisions you give it, the more decision space it has, the more likely it is to choose a bad one.」
- 「The split view is garbage.」
- 「thousands of instances, blimey. Okay, so I am trying to turn an oil tanker around.」
- 「grilling and retro are really the two main points at which I interact with the system.」

## 留給觀眾的問題

做大功能時，你最常跳過的是**開工前的設計對齊**，還是**做完後替下次補規則**？
