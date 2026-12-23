# 開專案的方法工具箱（agent-dotfiles）

這是一只**開專案的方法工具箱**：未來創造新專案時，從這裡拿現成的工具去用，不必每次從零想專案架構、規則與文件怎麼寫。

先說清楚這不是什麼：倉庫名 `agent-dotfiles` 是早期由 AI 建議留下的歷史名稱，本倉庫**不是** dotfiles（個人設定檔部署庫），裡面沒有設定檔，也沒有安裝或同步機制。它源自一個真實工作專案的工作流程架構萃取，定位是方法工具箱，不是文件範本庫：**統一的是開專案要回答的問題，不是每個專案文件的長相**——每個專案需要的文件差異很大是正常的，工具箱只提供共同的問題、紅線與檢查方法，答案由各專案自己填。

工具分兩種：`skills/` 是給 AI 執行的流程（怎麼做），`templates/` 是複製填空的骨架（做成什麼樣）。`references/` 是工具背後的原料區——公開業界標準的原始截錄與出處，平常不用讀，查依據或萃取新工具時才翻。

本倉庫是公開的，請不要放入帳號、密碼、金鑰、個人電腦路徑，或實際工作文件的內容。

維護本倉庫的規則寫在根目錄 `AGENTS.md`；本檔只寫給人看的入口說明。

## 我想做什麼，拿哪件工具

| 情境 | 工具 | 產出 |
|---|---|---|
| 開新專案，要給 AI 一份操作手冊 | [`templates/project-agents-md/`](templates/project-agents-md/README.md) 範本＋[`skills/create-project-manual/`](skills/create-project-manual/SKILL.md) 技能 | 新專案根目錄的 `AGENTS.md` |
| 把散亂文件分類、命名、建索引 | [`skills/document-organize/`](skills/document-organize/SKILL.md) | `work/` 工作檔、`output/` 成品與索引 |
| 檢視既有專案文件有沒有漏洞、矛盾、含糊 | [`skills/audit-project-docs/`](skills/audit-project-docs/SKILL.md) 技能 | 問題清單（位置、類型、影響、修法）＋最可能做錯的三處 |
| 查某個標準的出處，或想萃取新工具 | [`references/`](references/README.md) 索引 | 原始截錄與萃取狀態 |

## 工具箱裡有什麼

- `skills/`：AI 任務流程技能，每個技能一個資料夾，內含 `SKILL.md`。
- `templates/`：可複製到新專案填空的範本，每件範本一個資料夾，含填寫指南；範本本體用 `<名稱>.template.md` 命名，避免被 AI 誤認為現行規則檔。
- `references/`：公開原始參考資料（原料區）。每篇的用途與萃取狀態見 [`references/README.md`](references/README.md)。

## 怎麼新增工具

工具不是文章：進工具箱的東西要新手照著做能完成，並標明何時用、輸入、產出與完成檢查。不要求先在真實專案用過才能進來；還沒實際使用過的，標明「未驗證」狀態，第一次使用後依結果修訂。只有原始文章與未成形的想法留在 `references/` 當原料。完整准入標準見 `AGENTS.md`。

新增工具後，同步更新本檔的情境表；若工具萃取自某篇 reference，一併更新 `references/README.md` 的狀態。

## 怎麼新增參考資料

將公開參考資料以 kebab-case 命名存放在 `references/`，標註來源網址與擷取日期，並在 `references/README.md` 登記狀態（已萃取／候選工具／背景原則）。
