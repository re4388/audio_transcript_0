# Watch me ship a 21,000-line feature with mattpocock/skills

作者用 grill with docs 把一個模糊的「縮圖裡直接畫圖」需求磨成清楚的領域語言，再靠 prototype、spec、tickets、implement spec 讓 agent 在背景獨自交出 21,000 行的 PR，最後用 retro 把人工審查的意見轉成一條條防止再犯的 lint 規則。

## 核心論點

- 先講「為什麼」再交給 agent。只給目的不給做法，agent 才有空間想出比你想像更好的方案；一開口就指定 what，通常只會拿回平庸答案。
- grill with docs 的核心是領域語言。先把 diagram、snapshot、thumbnail diagram 這些名詞定義清楚，詞彙定了，資料表、模組、API 就跟著定。
- glossary.md 描述系統現況，ADR 記錄「當初為什麼這樣設計」。兩者讓 agent 不會亂拆 Chesterton 的籬笆。
- 卡住時用「一次只問一題」收斂；覺得聊夠了就自己喊停。主導權在人手上，不是 agent 在審問你。
- 原型要一次做多個版本。做出自己不喜歡的版本，往往比做出喜歡的版本透露更多資訊。
- 原型定案後才寫 spec 與 tickets，把 agent 的決策空間壓到最小。它只剩「把這兩個東西接起來」。
- 一份 spec、幾張 ticket、一個原型，agent 就能 AFK 跑 45 分鐘到一小時，交出可合併的 PR。
- 大 PR 用 stacked diffs 拆成多個 two-way door，最後才是 one-way door；前面幾段用 feature flag 藏起來。

## 關鍵洞察

- **語言就是資料模型。** 作者花大量時間爭論 thumbnail drawing、thumbnail diagram、thumbnail scene，因為名字錯了，之後的表格關聯、UI 文案、程式碼都會跟著錯。這也是他不接受 agent 自作主張改詞的原因。
- **人的價值在兩端，不在中間。** 開頭對齊問題、結尾用技術品味審查，中間實作放手讓它跑。grill 與 retro 就是他唯二主要介入的點。
- **審查要針對「產出程式碼的系統」，不只程式碼。** 看到大段註解、`as`、magic string，他要的是 lint 規則與 ratchet 策略，不是改這一行。註解尤其被視為 workaround 的遮羞布：有註解就敢繞路。
- **retro 把 12 條 review 意見收斂成同一個根因。** 專案文件與既有程式碼教的正是他反對的寫法，所以該修的是文件與工具鏈，不是個別 PR。
- **smart zone 與 dumb zone 的意義變了。** 新一代模型不太會因為 context 長就幻覺，但 token 少一點，產出品質與成本都更好。

## 金句

> "Grilling really does feel like rubber ducking with someone with a really respected colleague."
> 審問式對談，就像跟一位你很敬重的同事做橡皮鴨除錯。

> "The more decision space you give an agent, the more likely it is to choose a bad one."
> 你給 agent 的決策空間越大，它挑到爛答案的機率就越高。

> "Do not remove a fence until you know why it was put up in the first place."
> 在搞清楚柵欄為何而立之前，別把它拆了。

來源：https://www.youtube.com/watch?v=jVBlkOF8sHk
