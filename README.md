# line-bot-builder — LINE bot 建造器

> Build a LINE bot for anything — customer support, booking, reminders, coaching check-ins, internal tools, notifications. Covers credential setup, webhook signature verification, push dedup, and the one decision that matters most: whether your bot needs an LLM at all.

這是一個 Claude Code 教學型 skill:裝了之後直接跟 Claude 說你想做什麼樣的
LINE bot,它會照 SOP 一步步帶你建起來 —— **包含接上瀏覽器陪你把 channel
token 申請下來**,那是多數人卡住的地方。

開場長這樣,不會先丟一堆架構圖給你:

> 你好,我是 coolkid,接下來我會一步一步帶你做出你的第一個 LINE 機器人。
> ……我們先從最有用的一題開始:這個 bot 最先要替誰完成什麼工作?

之後每一輪只推進**一個概念、一個檢查、一個動作**,不會一次把 webhook、驗簽、
資料庫、outbox 全倒給你。

## 用途你自己決定

這份骨架不預設你要做什麼。你講得出用途就直接往下走,講不出來時它會給例子:

| 型態 | bot 做什麼 | 要不要 LLM |
|---|---|---|
| 客服 / 常見問答 | 回答問題,答不出來轉真人 | 要,但要接你自己的資料 |
| 預約 / 報名 | 引導填時段、留資料、確認 | 不用,狀態機就夠 |
| 行程 / 待辦提醒 | 建行程、到點提醒 | 不用 |
| 個人教練 / 打卡 | 收紀錄、給回饋、追進度 | 看回饋要多客製 |
| 通知推播 | 幾乎不收訊息,只負責發 | 不用 |
| 內部小工具 | 查東西、觸發流程 | 通常不用 |
| **以上都不是** | **你講,照你的做** | — |

選哪一種決定要建哪幾個元件 —— **通知推播型只要三個,客服型只要三個**,
不用照抄全套。

## 最重要的一個判斷:要不要接 LLM

skill 會先帶你做這個判斷,因為**接錯邊會浪費最多時間**:

- **指令集固定**(建行程、報名、打卡、查詢)→ keyword 比對 + 規則解析就夠。
  零 API 成本、回應即時、行為可預測、使用者輸入不出你的伺服器。
- **使用者會亂問**(客服、問答)→ 才需要 LLM,而且要先想清楚哪些內容
  會被送到第三方。
- **多數情況的正解是折衷**:主流程走規則,LLM 只當 fallback。

判斷「哪裡不用 AI」跟「哪裡用 AI」一樣重要。

## 安裝

```
/plugin marketplace add Coolkidlab-Yin/Coolkidlab
/plugin install line-bot-builder@coolkidlab
```

裝完直接說「我想做一個 LINE bot」,Claude 會先問你要做哪一種。

> **這是教學型 skill,不是現成的 bot。** repo 裡沒有可以直接跑的程式碼 ——
> 它教 Claude Code 帶著你從零寫出來,包含怎麼申請憑證。

## 開工前你要先有的東西

**channel token 不用自己研究怎麼申請。** 進 LINE Developers Console 之前,
skill 會先確認 AI 有沒有瀏覽器能力,有的話一頁一頁陪你走到拿到為止,
你只負責打帳密、按送出。

AI 沒有瀏覽器能力時**不會叫你自己想辦法**,它會依自己是哪個工具給你安裝方式:

| 你在用 | 怎麼接 |
|---|---|
| Claude Code(想沿用你已登入的 Chrome) | 裝 [Claude 瀏覽器擴充](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn),步驟見 [官方說明](https://support.claude.com/en/articles/12012173-getting-started-with-claude-for-chrome) |
| Claude Code(想另開乾淨瀏覽器) | `claude mcp add playwright npx @playwright/mcp@latest` |
| Codex CLI | `codex mcp add playwright -- npx @playwright/mcp@latest` |
| 其他支援 MCP 的工具 | 依它的設定檔加入 [Playwright MCP](https://github.com/microsoft/playwright-mcp) |

兩條路都是透過 MCP 到 AI 手上,差別在**接哪個瀏覽器**:擴充接管你現在已登入
的 Chrome(免重登,但同一個 Chrome 的其他分頁也在它視野內);Playwright MCP
另開一個乾淨的(要重登一次,但看不到你其他東西)。都不想裝就走一次一步的
口述模式,一樣做得完。

| 要準備的 | 說明 |
|---|---|
| LINE Developers 帳號 | 建 Provider 與 Messaging API channel,免費 |
| 一個公開的 HTTPS 網址 | webhook 必須是公開 HTTPS;本機開發用 ngrok 之類拿臨時網址 |
| 資料庫 | 本機先 SQLite 跑通、上線再換雲端 Postgres 是低風險路線 |

**先算一次額度**:LINE 的**主動推播訊息有月上限**,免費方案不多。
主功能是推播的型態(提醒、通知、教練打卡)最容易撞到 ——
使用者數 × 每天推播次數,先算再決定架構。

## 已含的實戰坑(原作者實測)

- **官方自動回覆沒關掉**:bot 回什麼都被罐頭訊息蓋掉,而且看不出問題在哪
- **cron 每分鐘跑,同一筆提醒重複發**:發完必須立刻標記,不然下一分鐘又撈到
- **部分失敗不要重試整筆**:重試會害已經收到的人再收一次
- **派送端點裸奔**:cron 打的端點一定要驗 secret header
- **webhook 不驗簽**:等於任何人都能冒充使用者對你的 bot 說話
- **使用者不會用 bot**:不解釋,直接示範一次讓他看

## 硬性 gate(skill 內建,語氣再親切也不會放水)

1. **第一版先接假的 LINE adapter 把整條流程跑通**,不呼叫 LINE、不建公開資源。
   沒有你的批准,只能說「完成至 dry-run」,不能講成做完了
2. 要開公開 endpoint、建 channel 或雲端資源、可能計費之前,會先把 provider、
   方案、網址、會經手哪些資料攤開給你看,再問你要不要
3. 對真實帳號的 smoke **只送一次**,而且只算你批准的那一次
4. webhook 驗簽不是選配;逐收件人的送達狀態要分開記,不會用「整批重送」
   蓋掉單一收件人失敗
5. 不從記憶編造平台 UI、SDK、訊息格式或額度 —— 不確定就當場查官方文件

## 原作者實跑過的版本

skill 裡附了一份完整的範例 recipe:作者自己家裡在用的**家族行程提醒**bot
—— 一句話建行程、cron 到點 push 提醒相關的人、刻意不接 LLM。上面所有的坑
都是從那個版本踩出來的。拿它當填法參考,不是你一定要做的東西。

完整故事與設計決策在
[家族行程提醒 LINE bot](https://www.coolkidlab.com/workflows/family-line-bot.html)。
更多 build-in-public 記錄在 [coolkidlab.com](https://www.coolkidlab.com)。

## 換平台可行

路由 + 資料庫 + 推播三段通用,LINE handler 換成 Telegram / Discord / Slack
的 API 即可。台灣使用者最常用 LINE,所以原版做 LINE。

## License

MIT
