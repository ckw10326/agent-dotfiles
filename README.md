# agent-dotfiles

這是一份中央規則倉庫。之後每開一個新的文件或資料整理專案，就從這裡複製規則和資料夾範本，讓 AI 用同一套習慣來幫忙。

本倉庫是公開的，請不要放入帳號、密碼、金鑰、個人電腦路徑，或實際工作文件的內容。

使用說明都寫在這份 `README.md`。給 AI 維護本倉庫用的規則，寫在 `AGENTS.md`。

## 裡面有什麼

- `README.md`：給你看的說明（本檔）。
- `AGENTS.md`：給 AI 看的維護規則，只適用於這個倉庫本身。
- `rules/AGENTS.base.md`：通用規則。開新專案時，會複製進該專案的 `AGENTS.md`。
- `skills/document-organize/SKILL.md`：整理文件時，請 AI 依照這份技能的步驟進行。
- `templates/document-project/`：文件整理專案的範本，已含資料夾與規則。

範本裡的資料夾是：

- `raw/`：放原始檔，只可讀取，不可改動。
- `work/`：放整理過程中的工作檔。
- `output/`：放完成後要交付的成品，以及索引檔。

## 如何開一個新專案

範本裡的 `AGENTS.md` 已經含有通用規則，只要複製範本、填寫專案資料即可，不必再另外複製規則。

下面兩種方法擇一即可。若你已經把這個倉庫下載到電腦，建議用方法一。

### 方法一：在電腦上複製（建議）

1. 若還沒下載本倉庫：打開本倉庫的 GitHub 頁面，按 `Code`，再按 `Download ZIP`，下載後解壓縮。
2. 複製裡面的 `templates/document-project/` 資料夾，貼到你要放專案的位置。
3. 把複製出來的資料夾，改成你的專案名稱。
4. 打開裡面的 `README.md` 和 `AGENTS.md`，把 `<專案名稱>` 這類括號提示，改成這個專案的實際內容。
5. 把要整理的原始檔放進 `raw/`。只放進去，不要改這些檔。
6. 若這個專案需要 AI 依固定步驟整理文件，可把 `skills/document-organize/` 一併複製進專案，例如放到專案裡的 `skills/document-organize/`。
7. 若要放到 GitHub：在 GitHub 網站按 `New` 建立一個新的空白倉庫（不要勾選自動加入 README），再把這個專案資料夾裡的檔案上傳到新倉庫。

### 方法二：只用 GitHub 網頁操作

這份說明不使用 GitHub 的 `Use this template` 按鈕，改用手動複製。

1. 打開本倉庫的 GitHub 頁面，按 `Code`，再按 `Download ZIP`，下載後解壓縮。
2. 在 GitHub 按 `New` 建立一個新的空白倉庫，輸入專案名稱。不要勾選自動加入 README。
3. 進入新倉庫，用上傳檔案的方式（頁面上的 `uploading an existing file`），把 `templates/document-project/` 裡的檔案全部上傳上去。請一併上傳 `raw`、`work`、`output` 裡的 `.gitkeep`，這樣空資料夾才會被保留。
4. 在 GitHub 上編輯新專案的 `README.md` 和 `AGENTS.md`，把括號提示改成這個專案的實際內容。
5. 若需要整理文件用的技能，再把 `skills/document-organize/` 裡的檔案上傳到新專案對應位置。
6. 之後把原始檔上傳到新專案的 `raw/`。

## 規則之後若有更新，怎麼辦

通用規則只寫在 `rules/AGENTS.base.md`。若這裡有改，也要同步改 `templates/document-project/AGENTS.md` 裡的通用規則區塊，讓兩份內容保持一致，並更新上面的版本日期。

已經開好的舊專案，不會自動更新。要不要跟上，由你決定。

若要更新某個舊專案：

1. 打開該專案的 `AGENTS.md`。
2. 把裡面的通用規則區塊，換成這份倉庫最新的 `rules/AGENTS.base.md` 內容。
3. 更新「複製自……」那一行的版本日期。
4. 保留該專案「專案專屬規則」那一段，不要覆蓋掉。

## 開專案後請 AI 做什麼

用 Antigravity 打開該專案後，AI 會讀專案裡的 `AGENTS.md`。若要整理文件，請它依照 `skills/document-organize/SKILL.md` 的步驟進行（若你有把技能一併複製進專案，可直接指定專案內的路徑）。
