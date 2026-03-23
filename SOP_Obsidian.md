# Obsidian SOP（高效筆記作業手冊）

這份 SOP 讓你每天/每週都用同一套流程運作：**收集（Inbox）→ 產出（Daily/Projects/Knowledge）→ 檢視（Weekly Review）→ 歸檔（Archive）**。

---

## 角色分工（你不用想太多）
- `00_Inbox`：只收不整理（等待搬遷）
- `01_Daily`：每天 3 件重要事 + 任務（當天輸出）
- `02_Projects`：正在做的專案入口（行動與追蹤）
- `03_Areas`：長期責任（每週檢視）
- `04_Knowledge`：原子化知識（單一觀點、可重複引用）
- `90_References`：來源/摘錄（盡量保持原貌）
- `99_Archive`：不再需要/停止活躍的內容

---

## 每次捕捉（Capture）— 用 Inbox
1. 任何靈感、草稿、待辦想法先丟進 `00_Inbox`（用 `Templates/Inbox.md` 建一張）
2. 在 Inbox 先填「它可能屬於哪個 PARA」：
   - Project / Area / Knowledge / Reference（你也可以先空著，週檢視再補）
3. Inbox 的重點不是分類正確，而是「先有地方收」

---

## 每天工作（Daily）— 用 Daily
1. 每天打開今天的 `01_Daily/`（建議用 `Templates/Daily.md`）
2. 填「當天 3 件重要事（Focus）」與「任務（Tasks）」
3. 如果你今天產出的是知識（能被引用的觀點），就把內容轉成 `04_Knowledge`（見下方「產出 Knowledge Atomic」）

---

## 每週檢視（Weekly Review）— 用 Weekly Review
1. 打開本週的 `01_Daily/Weekly_Review_YYYY-Www.md`
2. 先做 `Inbox 搬遷（必做）`（按 4 條規則）
   - 能推進行動：搬到 `02_Projects` 或 `03_Areas`
   - 能成為單一觀點：寫成 `04_Knowledge`，並連到至少 1 個 MOC（Project 或 Area）
   - 只是資訊/原文：丟進 `90_References`
   - 太舊/不再需要：送進 `99_Archive`
3. 再做 `Projects 檢視（逐一）`
   - 每個 Project 回答：狀態 / 下一步
4. 再做 `Areas 檢視（逐一）`（你目前的 4 個 Area）
   - 每個 Area 回答：觀察 / 下一步 / 本週對應的 Projects（產出）
5. 最後填 `下週承諾（Next Week Commitments）`
   - 把「下週最想推進的 2-5 件事」寫清楚

---

## 產出 Knowledge Atomic（最重要的 Zettelkasten 步驟）
用 `Templates/Knowledge_Atomic.md` 建一則：
1. 寫一個「可被引用的單一句核心觀點」（不要寫成大段文章）
2. 補：背景/為什麼重要、例子/證據（簡短就好）
3. 必填連結：
   - `連到的 MOC（必填 1+）`：連到至少 1 個 `Project MOC` 或 `Area`
4. 盡量連結到相關筆記（Related），並在「來源」放回 `90_References`

---

## 產出 Project/Area 入口（MOC）
- 新增 Project（用 `Templates/Project_MOC.md`）
- 新增 Area（你已有 `Templates/Area_MOC.md`，每週檢視用）

MOC 的目的：讓你在週檢視時「快速看到要做什麼、現在卡在哪、下一步是什麼」。

---

## Cursor 協作（快速對齊你的 Obsidian 格式）
當你要讓 Cursor 幫你做「把內容變成 Obsidian 筆記」時，直接說：
- 你要產出的類型：`Knowledge Atomic` / `Inbox` / `Daily` / `Weekly Review`
- 你要用的模板：對應 `Templates/*.md`
- 以及必填規則（例如 Knowledge Atomic 必須連到至少 1 個 MOC）

範例提示詞（你可以直接複製）：
> 幫我依照 `Templates/Knowledge_Atomic.md` 把下面內容變成一則 Obsidian `Knowledge Atomic`。  
> 必填：`連到的 MOC` 至少 1 個（我會用 `[[學習 Area]]` 或 `[[Project XXX]]` 連結）。  
> 輸出只要符合 .md 內容，不要額外解釋。

