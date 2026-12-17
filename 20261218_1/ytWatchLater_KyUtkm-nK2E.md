# xAI工程師Lauren：軟體工廠是話術！揭寫Skills白燒Token 【原聲選讀】

xAI 工程師 Laurentine 批「軟體工廠」是模糊行話，指出 skills 與規則每次對話都在燒 token，能機械檢查的規範應移進程式碼與 CI，而人類品味才是最後護城河。

## 核心論點
- 「軟體工廠」定義太廣，什麼都能套，因而製造神秘感；她收回「weasel word」一半，認為這詞稍嫌嚴厲。這個詞吸引人，因為工廠象徵自動化，讓人以為設計一次就能放手。
- 把軟體工廠當銀彈是誤會，不等於不必再 prompt agent；只叫 agent 產出，結果難好用。
- 品味無法外包：軟體給人用，需人理解他人想法、帶著信念與願景判斷好壞；品味是入行原因，也只屬於人。
- 建 skills、evals、rules 很貴；AGENTS.md 與所有 skill 描述在對話開始被 harness 注入 system prompt，開場就耗掉約一成上下文。
- 浪費不只自己，同一個 codebase 的協作者都要付這筆 token 稅。
- 解法是把內容往可機械檢查的層級移：規則放進 codebase、static analysis、CI，不花 token。
- 常重複的指示可改寫成 tool、script、template 或 generator，agent 不必每次重新跑大量 tool call 產出檔案。
- 品味與成果間的落差是常態，只能靠大量實作與回饋迴圈走過。

## 關鍵洞察
- 「工廠」是概念包裝，不是現成架構：模糊反而讓人以為得向人買，其實可自己組，重點是自動化與人類設計的分工。
- Token 是被動稅：skill 描述全數注入，不管用不用得到都先收費，刪掉沒用到的規則最直接。
- 結構化比文字更省：能放進 lint、CI、script 的規範別寫成 prose，既省 token 又可重複驗證。
- 品味是自動化的瓶頸：AI 放大產出，但「做什麼、好不好」仍由人決定；花時間累積審美與判斷，比堆更多提示詞更能決定作品上限。

## 金句
> 「The word "software factory" I think is very ambiguous... it's like so broad that you can really contort it to mean anything.」
> 「Ultimately, humans are the ones who have taste.」

來源：https://www.youtube.com/watch?v=KyUtkm-nK2E
