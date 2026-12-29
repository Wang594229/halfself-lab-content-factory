# halfself.lab 內容工廠（半熟人研究所）

離線優先、零依賴、單一 HTML 檔案的自媒體內容生產線工具。
將 `@halfself.lab` 的每日生產流程整合成一條線：**題庫 → 草稿審核 → 排程週曆 → 發布紀錄與數據 → 賽道測試**，並整合 **動畫腳本**、**業配準備（預設上鎖）** 與 **簡報紀錄**。

> **安全護欄（寫死於程式中）**
> - **絕不自動發文、不自動留言、不自動回私訊、不自動寄信。**
> - 不連接任何社群帳號、沒有「一鍵發布」開關。所有內容都以草稿形式管理，審核通過後再手動複製貼到 Threads／IG 發布。
> - 僅支援 **Threads（主）** 與 **IG（輔）**，不包含 X 發布功能。
> - 所有追蹤數、按讚、轉發、留言皆由你手動填寫，系統絕不編造假數字。

---

## 快速開始（離線本機使用）

1. 解壓縮本專案後，直接用任何現代瀏覽器（Chrome、Safari、Edge、Firefox）開啟 `index.html` 即可使用。
2. 不需要安裝 Node.js、不需要後端、不需要登入帳號，完全離線運作。
3. 資料預設儲存在瀏覽器的 `localStorage`（鍵值：`halfself_lab_content_factory_v1`），重新整理頁面資料仍會保留。

---

## 部署到 GitHub Pages

1. 在 GitHub 建立一個新的 repository（例如 `halfself-lab-content-factory`）。
2. 將本資料夾內的 `index.html`（以及本 `README.md`、`CHANGELOG.md`）上傳或 push 到 `main` 分支根目錄。
3. 進入 repository 的 **Settings → Pages**：
   - **Source**：選擇 `Deploy from a branch`
   - **Branch**：選擇 `main`，資料夾選 `/ (root)`
   - 點選 **Save**
4. 等待約 1～2 分鐘，即可透過 `https://<你的帳號>.github.io/<repo名稱>/` 開啟使用（手機、電腦皆可加入主畫面書籤）。

> **小提醒**：GitHub Pages 屬於純靜態託管，你的內容資料仍然只存在「你當下使用的那台裝置瀏覽器」的 `localStorage` 裡，不會公開到 GitHub，也不會自動跨裝置同步。跨裝置使用請透過下方的 **JSON 備份匯出／匯入**。

---

## 資料備份與還原（JSON 匯出／匯入）

為避免瀏覽器清除快取或更換電腦／手機導致資料遺失，建議每週日做週回顧時順手匯出一份 JSON 備份：

### 匯出備份
1. 點擊左下角（手機版為右上角設定圖示）的 **「資料備份與設定」**。
2. 點選 **「匯出 JSON 備份」**。
3. 瀏覽器會自動下載檔名為 `halfself-lab-factory-backup-YYYY-MM-DD.json` 的備份檔，可存到雲端硬碟或本機備份資料夾。

### 匯入還原
1. 開啟 **「資料備份與設定」** → 點選 **「匯入 JSON 還原」**。
2. 選擇先前匯出的 `.json` 檔案。
3. 系統會驗證格式並顯示筆數摘要（題庫、草稿、排程、發布紀錄、動畫腳本），按下確認後即完成還原並自動寫入 `localStorage`。

---

## 檔案清單

- `index.html`：完整的單一離線 HTML 應用程式（內含 HTML、CSS 與 JavaScript，零外部相依）。
- `README.md`：使用說明、GitHub Pages 部署步驟與 JSON 備份教學。
- `CHANGELOG.md`：本次交辦單的功能實作明細與初始種子資料清單。
