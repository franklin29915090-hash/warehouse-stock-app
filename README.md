# 進出貨登記手機 App

這是可安裝到 iPhone、Android 手機、平板與電腦的 PWA（漸進式網頁 App）。使用者以 HTTPS 網址開啟後，可安裝至主畫面；首次載入完成後，網路中斷時仍可開啟已快取的 App。這不是 App Store / Google Play 上架的原生程式。

## 內容

- `index.html`：進貨、出貨、領貨、盤點、庫存、報表及資料管理。
- `manifest.json`、`sw.js`、`icon-192.png`、`icon-512.png`：安裝圖示、PWA 設定與離線快取。
- `.github/workflows/pages.yml`：推送到 GitHub `main` 分支後發布 GitHub Pages。

## 在手機安裝

先依下方「發布到 GitHub Pages」完成網站發布並取得 `https://帳號.github.io/專案名稱/` 網址。

### iPhone / iPad

1. 用 **Safari** 開啟 GitHub Pages 網址，等待頁面完整載入。
2. 點 Safari 工具列的「分享」圖示（方框上箭頭）。
3. 向下選「加入主畫面」。如果沒有看到，往下捲動或點「編輯動作」加入該選項。
4. 名稱填「進出貨」，點「加入」。
5. 回到主畫面點新圖示即可使用。第一次載入需有網路；成功載入後可離線開啟。

### Android

1. 用 **Chrome** 開啟 GitHub Pages 網址，等待頁面完整載入。
2. 點右上角「⋮」選單。
3. 選「安裝應用程式」或「加到主畫面」，再確認安裝。
4. 從主畫面或 App 清單點「進出貨」開啟。第一次載入需有網路；成功載入後可離線開啟。

### 平板與電腦

在 Chrome、Edge 等瀏覽器開啟網址；若網址列出現安裝圖示，點擊並確認安裝。也可以直接以瀏覽器使用。

## 日常操作

1. **登記**：上方切換「領貨、出貨、進貨、盤點」類型，選擇貨物並輸入數量；可新增多個貨物項目，再按「送出登記」。日期、公司或地點及庫房位置依畫面欄位填寫。出貨可附照片；盤點可填實際數量與補充資料。
2. **看最近紀錄**：登記頁面下方按四個類型按鈕，可分別查看領貨、出貨、進貨、盤點紀錄。需要刪除時，按該筆「刪」並再次確認。
3. **看庫存**：切換「庫存」查看上月底原始、庫存、進貨、出貨與剩餘數量。領貨是獨立紀錄，不納入剩餘數量；盤點實盤會更新庫存基準。
4. **輸出月報**：切換「報表」，選擇年份和月份，按「輸出 PDF」或「輸出圖片」。月報採 A4 橫式版型；輸出包含當月進出貨、領貨、盤點紀錄，庫房位置格預填「聯華／山莊」。
5. **備份資料**：切換「資料管理」→「下載完整備份檔（.json）」，將檔案另存到安全位置。換手機或清除瀏覽資料前先備份。
6. **還原資料**：在新裝置開啟 App →「資料管理」→選擇備份 JSON →「覆蓋還原」並再按一次確認。覆蓋會取代該裝置目前的資料；若要保留既有資料，使用「合併匯入」。
7. **設定清單**：切換「設定」，編輯公司、貨物、進出貨地點清單後儲存。

## 發布到 GitHub Pages（GitHub Desktop 圖形介面）

### A. 建立 GitHub 儲存庫

1. 登入 [GitHub](https://github.com/)，右上角按「＋」→「New repository」。
2. Repository name 填 `warehouse-stock-app`（或自訂英文名稱），選 **Public**，不要勾選新增 README、`.gitignore` 或 License，按「Create repository」。
3. 安裝並開啟 [GitHub Desktop](https://desktop.github.com/)，登入同一個 GitHub 帳號。

### B. 把本資料夾發布上去

1. GitHub Desktop 選「File」→「Clone repository…」→「URL」，貼上剛建立儲存庫頁面提供的 HTTPS 網址。
2. Local path 選一個容易找到的位置（例如桌面上的 `warehouse-stock-app`），按「Clone」。
3. 在 Finder 開啟剛克隆的空資料夾，再開另一個 Finder 視窗，開啟本套件的 `進出貨手機App` 資料夾。
4. 將套件內**所有檔案和隱藏的 `.github` 資料夾**複製到剛克隆的資料夾根目錄。若 Finder 沒顯示 `.github`，按 `Command + Shift + .` 顯示隱藏檔案。
5. 回到 GitHub Desktop，Summary 填 `Publish inventory PWA`，按「Commit to main」，再按「Push origin」。

### C. 開啟 GitHub Pages

1. 在 GitHub 網站開啟該儲存庫 →「Settings」→左側「Pages」。
2. Build and deployment 的 Source 選 **GitHub Actions**。
3. 回到「Actions」頁面，等待 `Deploy PWA to GitHub Pages` 工作列顯示綠色成功勾號（第一次通常需數分鐘）。
4. 完成後在儲存庫「Settings」→「Pages」或 Actions 部署摘要取得網站網址，格式為 `https://你的帳號.github.io/warehouse-stock-app/`。
5. 用手機開啟該網址，再依前面 iPhone 或 Android 步驟加入主畫面。

之後更新 App：把新版檔案覆蓋到克隆資料夾，GitHub Desktop 填寫變更摘要 →「Commit to main」→「Push origin」。Pages 會自動重新發布。若手機仍顯示舊版，先連網重新開啟網站並關閉再重開 App；服務工作者會下載新版快取。

## 資料及隱私

- 紀錄、設定與照片保存在**該台裝置、該個瀏覽器**的本機儲存空間，不會自動同步到 GitHub 或其他手機。
- 不同裝置之間要手動透過 JSON 備份檔「還原」或「合併匯入」。請定期備份，且不要把包含個人資料的備份檔提交到 GitHub。
- 清除瀏覽器網站資料、移除瀏覽器設定檔或更換裝置，可能會清掉該裝置的紀錄。先備份再進行。
- 離線使用需先在有網路時透過 HTTPS 網址完整開啟一次；直接以 `file://` 開啟 HTML 不會啟用 PWA 安裝與離線快取。
