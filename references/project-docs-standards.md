# 軟體專案文件結構業界標準來源地圖（原始截錄）

> 收錄日期：2026-12-08
> 狀態：原始參考資料截錄，待後續討論與知識萃取。

---

## 二、這些「業界標準」是從哪裡來的？（給跨界新手的完整來源地圖）

你問得非常好——軟體工程界沒有一個像國家法律那樣的單一法典規定「資料夾一定要長怎樣」，而是由幾個最具影響力的平台、大公司工程團隊與開源社群規範，經過十幾二十年演變成大家公認的默契（De Facto Standards）。

下面把你專案裡每一份文件的「出處與原始規範」逐一拆給你看，你可以直接查這些關鍵字或網站：

### 1. `README.md` 放根目錄（門面入口）
- **來源**：GitHub 官方文件（GitHub Docs — About READMEs 與 Community Health Files），以及開源社群規範 Standard Readme。
- **為什麼變成標準**：因為 GitHub 預設會自動讀取根目錄的 `README.md` 並顯示在專案首頁。這也是「根目錄放入口、細部文件收進 `docs/`」這條分界線的起點。

### 2. `AGENTS.md` 放根目錄（AI 協作規則，等同 `rules.md`）
- **來源**：`agents.md` 開放規範（官網 https://agents.md），由 OpenAI（Codex）發起，並與多家 AI 開發工具與開源生態共同推動，目前為跨 AI 工具最通用的指令檔格式。
- **同類型的廠商標準**：
  - Anthropic Claude Code：`CLAUDE.md`（Anthropic 官方文件）
  - GitHub Copilot：`.github/copilot-instructions.md`（GitHub Docs）
  - Cursor：`.cursor/rules/`（Cursor 官方文件）
- **共同規則**：因為 AI 工具開局會自動掃描專案最外層，所以這類檔案一律放根目錄。

### 3. `CHANGELOG.md` 放根目錄（版本變更史）
- **來源**：Keep a Changelog（官網 https://keepachangelog.com），搭配 Semantic Versioning（語意化版本 https://semver.org，例如 `v0.4.1`）。
- **核心精神**：給「人類」看這個專案每次改版修了什麼、加了什麼，而不是叫人去翻密密麻麻的 `git log`。

### 4. `docs/DECISIONS.md` 或 `docs/adr/`（架構決策紀錄 ADR）
- **來源**：
  - Michael Nygard（2011）經典文章《Documenting Architecture Decisions》——這就是 ADR（Architecture Decision Record）這個詞的起源。
  - 開源社群規範 ADR GitHub Organization（https://adr.github.io）與 MADR（Markdown Any Decision Records）範本。
  - AWS Architecture Center、Google Cloud、Microsoft Azure 的雲端架構指南也都直接引用這套標準。
- **標準位置**：`docs/adr/0001-xxx.md`（大專案分檔）或 `docs/DECISIONS.md`（小專案合寫成單檔）。

### 5. `docs/SPEC.md`（系統規格書／設計文件）
- **來源**：
  - Google 工程文化《Design Docs at Google》與 RFC（Request for Comments）制度（最早源自 IETF 網際網路標準，後來 Rust、React、Meta、Uber 等專案都採用，寫在 `docs/` 或 `rfcs/`）。
  - Diátaxis 技術文件框架（https://diataxis.fr）：目前開源界最公認的文件分類心法，它把所有技術文件分成四象限——「新手教學（Tutorials）」、「操作步驟（How-to）」、「技術規格（Reference）」與「原理解釋（Explanation）」。我們把 `SPEC.md`（規格）和 `RUNBOOK.md`（操作步驟）分開，就是符合這個原則。

### 6. `docs/RUNBOOK.md`（維運與急救手冊）
- **來源**：Google SRE Book（《Site Reliability Engineering》，免費公開於 https://sre.google/books/）與 DevOps 事故應變實務（如 PagerDuty Incident Response Docs）。
- **核心精神**：Runbook 原意是「系統半夜紅燈時，值班工程師不用動腦猜，照著一步步執行指令就能修好的急救手冊」，在程式碼庫中習慣放 `docs/RUNBOOK.md` 或 `docs/runbooks/`。

### 7. `docs/PROGRESS.md`（進度與待辦）
- **來源**：傳統多人軟體團隊通常直接用 GitHub Issues / Projects 或 Jira 管進度，不會寫成 Markdown 檔；但近兩年「個人專案＋AI 協作（Vibe Coding / Agentic Coding）」興起後，因為 AI 讀本地 Markdown 比爬網頁看板快得多，社群才發展出用 `PROGRESS.md` / `TASKS.md`（搭配 `AGENTS.md`）讓不同 AI 接力交接的實務模式（例如 Anthropic 官方工程部落格分享的 Effective Harnesses for Long-Running Agents 就明確提到用 progress 檔案讓不同回合的 AI 接手狀態）。

---

## 給新手的濃縮建議：想建立架構感，只需要收藏這 4 個網站

你完全不用去啃厚重的教科書，只要偶爾翻翻這 4 個都很短、很白話的網頁，你對軟體專案結構的直覺就會贏過很多初學者：

- https://agents.md（1 頁看懂 AI 時代的專案規則檔怎麼寫）
- https://keepachangelog.com（1 頁看懂版本紀錄怎麼寫）
- https://adr.github.io（看懂為什麼大公司都要寫 ADR 決策紀錄）
- https://diataxis.fr（看懂技術文件為什麼要分「規格」和「操作手冊」）
