> [!CAUTION]
> **嚴正聲明：本專案不是政府官方工具。**
> 這是**私人社群分享**的開源專案，跟**勞動部勞工保險局**、**衛生福利部中央健康保險署**及任何政府機關都**沒有任何關係**，未經任何政府機關授權、委託或背書。
> 勞保、勞退相關的正式資訊、申辦與繳費，**一律以官方網站及官方公告為準**。勞保局網站：https://www.bli.gov.tw
>
> **Disclaimer: This is NOT an official government tool.** It is a private, community-shared open-source project, not affiliated with, authorized, or endorsed by the Bureau of Labor Insurance, the National Health Insurance Administration, or any government agency of Taiwan.

# 勞保局 AI 小幫手：讓 AI 幫公司查勞保欠費、補印繳款單、辦退保

一份給 AI 助理用的 **Agent Skill（SKILL.md）**。讓 Claude、Codex、Gemini 等 AI 幫公司在**勞動部勞工保險局「e 化服務系統」**處理**勞保、就保、職保、勞退**的日常事務：

- 查**還有哪些保費、勞退沒繳**，連**滯納金**一起算出總額
- **補印繳款單**，下載 PDF，並核對金額
- 查**已繳紀錄**（繳費證明）
- 查**目前在保員工名單**和每個人的保費
- 協助**員工退保**（AI 填好，你核對後自己送出）

適合**小公司老闆、人資（HR）、會計、行政**，以及幫客戶處理勞健保的記帳士和事務所。

![勞保局 e 化服務系統首頁](docs/images/bli-edesk-home.png)

---

## 為什麼需要這個

勞保局的網站功能很多，但很容易讓人搞不清楚：

- 「保險費資料查詢」只顯示**帳單開了多少錢**，不會標示這張繳了沒。
- 「繳費證明」只列出**已經繳的**，沒繳的月份就是查不到，也不會寫「未繳」。
- **勞退滯納金每天加 3%，最高加到本金的 1 倍**，晚一點發現就多繳很多。
- 補印的繳款單**只在「預計繳納日」當天有效**，晚一天就要重印。

這個 skill 把這些眉角都整理好了，AI 會直接走最快、最準的路：用官方的「應繳保費查詢」和「應繳勞退金查詢」拿到未繳清單，算好滯納金，印出繳款單，再提醒你哪一筆要先繳。

![應繳保費查詢及補發繳款單頁面](docs/images/bli-unpaid-premium-query.png)

## 怎麼用

裝好之後，直接用中文跟 AI 說：

- 「勞保局那邊還有哪些錢沒繳？幫我把繳款單印出來，我明天去繳。」
- 「公司現在還有幾個人在保勞保？」
- 「幫小王退保，他上週五離職。」
- 「1 月到 10 月的勞退有哪幾個月是逾期才繳的？」

AI 會打開勞保局網站、讀資料、填表、下載繳款單、核對金額，最後整理成一張表給你。

### 哪些步驟要你自己做

這幾個步驟 AI 不會也不應該代勞：

| 步驟 | 為什麼 |
|---|---|
| **登入**（插入憑證卡、輸入 PIN 碼） | 憑證和 PIN 碼只能本人使用 |
| **驗證碼**（查欠費的頁面） | 驗證碼是用來確認操作的是真人。AI 會先把其他欄位填好，你只要輸入驗證碼、按送出 |
| **申報送出**（退保等） | 要插入自然人憑證、輸入 PIN 碼，送出前請自己核對每個欄位 |

所以這個 skill 是「**你在電腦前，AI 幫你操作和核對**」，不能排程讓它自動跑。

## 需要的環境

| 項目 | 說明 |
|---|---|
| AI 工具 | 支援 Agent Skills（`SKILL.md`）格式，例如 Claude Code、Claude.ai、Codex CLI、Gemini CLI |
| 瀏覽器自動化 | **必須能操作你本人的 Chrome**，例如 Claude in Chrome。勞保局登入要靠你電腦上的 BLIePKI 元件和讀卡機，另外開一個乾淨的瀏覽器會登不進去 |
| 不適用的工具 | computer use（桌面控制）對瀏覽器通常只能看、不能點或打字，不適合這個 skill |
| 讀檔 | 能讀 PDF 和本機檔案，用來核對繳款單、整理檔案 |
| 你的電腦 | 裝好勞保局 [BLIePKI 元件](https://edesk.bli.gov.tw/me/#/qa/unitdownload)，接上讀卡機，備有投保單位憑證（工商憑證）和經辦人的自然人憑證，並已申請成為勞保局「網路申辦單位」 |

沒有瀏覽器自動化工具的話，AI 還是可以照這份 skill 一步一步教你操作，只是要由你自己點。

## 安裝

1. 下載這個 repo，用 `git clone` 或 GitHub 上的「Code → Download ZIP」都可以。
2. 把 **`bli-labor-insurance`** 資料夾複製到你的 AI 工具的 skills 資料夾：

| 工具 | 放在哪裡 |
|---|---|
| Claude Code | `~/.claude/skills/`（Windows：`C:\Users\<你的帳號>\.claude\skills\`） |
| Claude.ai | 把 `bli-labor-insurance` 資料夾壓縮成 zip，到 Claude.ai 的 skills 設定上傳 |
| Codex CLI、Gemini CLI 等 | 各工具的 skills 資料夾，例如 `~/.codex/skills/`、`~/.gemini/skills/`。路徑可能隨版本改變，請以各工具的官方文件為準 |

3. **設定公司資料**：把 `references/company.example.md` 複製一份，改名為 `company.md`，填入自己公司的資料。也可以不填，第一次使用時 AI 會問你，再幫你建立。

> 🔒 **`company.md` 裡有公司的保險證號等資料，只能留在你自己的電腦。** 這個 repo 的 `.gitignore` 已經設定不上傳它。如果你 fork 這個 repo，請保留這個設定。

## 檔案結構

```
bli-labor-insurance/
├── SKILL.md                      # 主要流程：環境需求、操作要點、四個工作流程
└── references/
    ├── rules.md                  # 費率、帳單時程、滯納金、退保追溯規定、健保署入口
    ├── company.example.md        # 公司資料範本（複製成 company.md 再填）
    └── company.md                # 你自己的公司資料（不會上傳，需自行建立）
```

## 常見問題

**Q：這個 skill 會把我的資料傳到別的地方嗎？**
skill 本身只是一份說明文件，沒有程式，也不會連到勞保局以外的網站。不過你使用的 AI 工具會讀到網頁內容，請依你公司的規定選擇 AI 工具。

**Q：可以查健保費嗎？**
健保費是健保署管的，是另一套系統。`rules.md` 裡有健保署的查詢入口和電話，但這個 skill 主要處理勞保局的部分。

**Q：員工很久以前就離職了，忘了退保怎麼辦？**
線上退保只能選當天，或預約 10 天以內的日期。要追溯到離職日，通常要用書面申請並附上離職證明，詳見 `rules.md`〈退保與追溯〉。

**Q：勞保局網站改版了，步驟不一樣怎麼辦？**
歡迎開 Issue 或送 Pull Request 更新。

## 免責聲明

- 本專案跟勞動部勞工保險局、衛生福利部中央健康保險署**沒有任何關係**，不是官方工具，也不代表官方立場。
- 費率、期限、滯納金和法規可能變動。`rules.md` 是整理時查到的資料，**請以官方最新公告為準**。本專案內容不構成法律、會計或稅務建議。
- AI 可能會出錯。**繳費前請自己核對繳款單金額，申報前請自己核對每個欄位。** 使用本專案造成的任何損失，作者不負責任。
- README 中的畫面截圖取自勞保局網站的公開頁面，僅用於說明操作流程。

## 授權

[MIT](LICENSE)

---

## English

**Taiwan Labor Insurance Agent Skill.** An [Agent Skill](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) (`SKILL.md`) that lets AI assistants such as Claude, Codex, and Gemini help employers in Taiwan with the Bureau of Labor Insurance (BLI, 勞保局) e-service portal. It checks unpaid labor insurance and labor pension contributions with late fees, reprints payment bills, looks up payment records and the insured-employee roster, and helps file employee withdrawals. The user does the login, the captchas, and the final submission. The skill itself is written in Traditional Chinese. MIT licensed.

---

> [!CAUTION]
> **再次嚴正聲明：本專案不是政府官方工具。**
> 這是**私人社群分享**的開源專案，跟**勞動部勞工保險局**、**衛生福利部中央健康保險署**及任何政府機關都**沒有任何關係**，未經任何政府機關授權、委託或背書。內容僅供參考，不構成法律、會計或稅務建議。
> 所有正式資訊、申辦與繳費，**一律以官方網站及官方公告為準**。使用本專案造成的任何損失，作者與貢獻者不負任何責任。
>
> **Disclaimer: This is NOT an official government tool.** It is a private, community-shared open-source project, not affiliated with, authorized, or endorsed by the Bureau of Labor Insurance, the National Health Insurance Administration, or any government agency of Taiwan. Always rely on official sources. Use at your own risk.
