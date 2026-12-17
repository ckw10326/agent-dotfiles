# references 索引（原料區）

這裡是工具箱的原料區：公開業界標準與文章的原始截錄。平常開新專案不用讀這裡——先看根目錄 `README.md` 的情境表拿工具；查出處、或要萃取新工具時，才來翻原料。

每篇標一個狀態：

- **已萃取**：已變成工具箱裡的工具，原文留作出處。
- **候選工具**：預計萃取，但等真實專案需要、用過再做，不先寫。
- **背景原則**：先當知識背景，專案大到需要時再評估萃取。

| 檔案 | 內容 | 狀態 | 對應工具／預計萃取 |
|---|---|---|---|
| `agents-md.md` | AGENTS.md 開放規範 | 已萃取 | `templates/project-agents-md/`、`skills/create-project-manual/` |
| `project-docs-standards.md` | 軟體專案文件結構業界標準來源地圖 | 背景原則 | 總地圖，查文件出處時看這篇 |
| `readme-standards.md` | GitHub Docs（About READMEs）與 Standard Readme 規格 | 候選工具 | README 範本 |
| `adr-standards.md` | ADR（架構決策紀錄）標準 | 候選工具 | 決策紀錄範本 |
| `anthropic-long-running-agents.md` | Anthropic《Effective harnesses for long-running agents》 | 候選工具 | AI 接力進度／交接範本 |
| `keep-a-changelog.md` | Keep a Changelog 1.1.0 | 候選工具 | 變更紀錄範本（與 semver 搭配，只適用軟體專案） |
| `semver.md` | Semantic Versioning 2.0.0 | 候選工具 | 版本號規則（與 keep-a-changelog 搭配） |
| `diataxis.md` | Diátaxis 技術文件框架四象限 | 背景原則 | 文件分類原則 |
| `design-docs-at-google.md` | Design Docs at Google | 背景原則 | 設計文件範本（大專案再說） |
| `google-sre-playbooks.md` | Google SRE Book Playbook / Runbook 原則 | 背景原則 | 維運手冊範本（有維運需求再說） |

新增 reference 時：在本表登記一行，狀態先標「候選工具」或「背景原則」；萃取成工具後改標「已萃取」並填對應工具路徑。
