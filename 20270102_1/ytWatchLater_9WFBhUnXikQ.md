# They Wouldn't Give Me an API, So I Took It Instead

作者用開源工具 Reverse API Engineer，從沒有公開 API 的網站逆向出可重複執行的 Python 腳本，並實測驗證資料可信度。

## 核心論點
- 只要給網址與一句白話問題，工具約五分鐘就會產出一個約 200 行的 Python 腳本。
- 腳本執行時不需要瀏覽器、也不是 AI agent，而是固定的 deterministic 程式，可以重複跑。
- 現代網站的頁面多半只是外殼，背後有 private API 提供門市、菜單與價格等資料；工具就是找出這條路。
- 搜尋順序由易到難：頁面本身、RSS 等對外格式，最後才是開真實瀏覽器觀察網路請求。
- 工具的驗證循環會開瀏覽器模擬顧客走到結帳頁，比對頁面價格與 API 回傳是否一致。
- 作者再用 USA Spending 這個有公開 API 的網站交叉驗證，20 筆政府合約金額與官方完全相符。
- 成本主要是一次性的 token 費，約 60 美分，之後執行腳本幾乎免費。

## 關鍵洞察
- 網站會改版，private API 沒有承諾通知你，因此腳本隨時可能失效。
- 新加的 check 指令只記住上次回應的「形狀」，不記實際數值，所以抓得到欄位消失，抓不到數字出錯。
- 遇到 captcha 或未提供的登入，工具被指示要停手，但它是開源專案，可以 fork 改掉這條限制。
- 已在登入狀態的網站要小心：工具會遮蔽辨識出的密碼與 token，但模型仍看得到頁面內容，且它會未經詢問就在你的機器上執行程式。
- 適合兩種人：常爬固定幾個網站卻不想付昂貴工具費的人，以及需要為沒有 API 的網站自建介面的人。

## 金句
> A site may send altered prices to a client that it doesn't trust.
>
> It can't tell you that a number is actually wrong because it only remembers the shape of the last answer.

來源：https://www.youtube.com/watch?v=9WFBhUnXikQ
