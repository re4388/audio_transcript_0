# These Popular Claude Tricks Waste Your Money

Anthropic 指出，許多寫在 CLAUDE.md 的舊規則已變成反模式，會讓 Claude Code 任務做更差、花更多錢。

## 核心論點
- 舊規則原本在補舊模型的弱點；模型變強後規則沒拿掉，就像幫職業保齡球手裝防洗溝護欄。
- 第一類是補不存在的弱點。「double check your work」會讓 Opus 5 重複驗證；應改成真檢查，例如必須通過的測試指令，或對清楚目標驗收一次。
- 第二類是教 Claude 怎麼做事。強制委派給 sub-agents 會讓同一份查詢做兩次，成本升 55%；只有可拆成獨立子任務的大工作才值得委派。
- 精簡 system prompt 與工具數量也有效。Opus 5 的 system prompt 砍掉 80% 後，coding 評測沒有明顯損失；微軟測試中，只用 bash 的 harness 在 Opus 5.5 上贏 Claude Code 7 分。
- 第三類是 Claude 看得見的限制。給 6000 tokens 的假預算處理 12 張工單，它會提早停手寫交接筆記，只解掉 41%；改成 40000 就能全解，因為它分不出預算真假。
- 加「be extra careful」這類 booster 會多出退款歷史檢查，成本升 11% 卻沒有好處；要它更努力，應該用 effort 參數。
- 修法很短：給目標與理由、對清楚終點驗收、用 effort 參數、講明限制。
- 作者用 Claude 做實驗：大型 repo 的舊式規則已不多，但仍有約五分之一用全大寫喊 Claude。

## 關鍵洞察
- 規則比模型活得久：每條規則原是為了某個失敗而寫，模型升級後，要先問那個失敗是否還會發生。
- 到處都是 CRITICAL 與 always，標籤就失去意義；現在模型照字面執行，喊越大聲反而越容易過度套用。
- 真正該留的是硬護欄：破壞性指令的明確步驟、權限、測試、不可逆動作先問、不洩露密鑰。
- Claude 會把舊技能、舊指令、互相矛盾的事實留在檔案裡，所以換新模型時應重跑 prompt audit，再修一遍。
- 小工作測不出垃圾規則的壞處，只看得見它多花約 13%；真正的成本藏在大型、長時間的任務裡。

## 金句
> Old models had specific weaknesses, so people wrote rules to cover them. But when the models got better, the rule stayed the same.
> Give Claude the goal and the reason. Check its finished work against a clear finish line.

來源：https://www.youtube.com/watch?v=YafF4wKPeJ0
