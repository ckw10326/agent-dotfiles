# agent-dotfiles

這是一份**個人 AI 技能（Skill）與參考資料倉庫**，專門用來收藏、整理與迭代給 AI 使用的流程技能，以及相關的公開業界標準參考資料。

本倉庫是公開的，請不要放入帳號、密碼、金鑰、個人電腦路徑，或實際工作文件的內容。

使用說明寫在這份 `README.md`。給 AI 維護本倉庫用的規則，寫在根目錄唯一一份 `AGENTS.md`。

## 裡面有什麼

- `README.md`：給人看的說明（本檔）。
- `AGENTS.md`：給 AI 看的維護規則（全倉庫唯一一份規則檔）。
- `skills/`：給 AI 執行特定任務用的技能（SOP），每個技能一個資料夾，內含 `SKILL.md`。
  - `skills/document-organize/SKILL.md`：整理文件與資料用的固定步驟。
- `references/`：公開的原始參考資料與標準截錄（供後續整理與知識萃取用）。
  - `references/project-docs-standards.md`：軟體專案文件結構業界標準來源地圖總覽。
  - `references/agents-md.md`：AGENTS.md 開放規範。
  - `references/readme-standards.md`：GitHub Docs（About READMEs）與 Standard Readme 規格。
  - `references/keep-a-changelog.md`：Keep a Changelog 1.1.0。
  - `references/semver.md`：Semantic Versioning 2.0.0。
  - `references/adr-standards.md`：ADR GitHub Organization 與 Michael Nygard（2011）原文。
  - `references/diataxis.md`：Diátaxis 技術文件框架四象限。
  - `references/design-docs-at-google.md`：Design Docs at Google。
  - `references/google-sre-playbooks.md`：Google SRE Book Playbook / Runbook 維運原則。
  - `references/anthropic-long-running-agents.md`：Anthropic《Effective harnesses for long-running agents》。

## 怎麼使用

- **使用技能**：在任何專案請 AI 整理文件時，讓它依照 `skills/document-organize/SKILL.md` 的步驟執行。
- **新增技能**：在 `skills/` 下建立新的 kebab-case 資料夾（例如 `skills/<skill-name>/SKILL.md`），並同步更新本檔清單。
- **新增參考資料**：將公開參考資料以 kebab-case 命名存放在 `references/`，標註來源網址與擷取日期，並同步更新本檔清單。
