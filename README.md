# SWP05 網頁小遊戲 — 排球接發王

## 遊戲介紹
45 秒排球接球反應挑戰。選擇簡單、普通或困難，等來球進入綠色區域並按下對應位置。完美接球加 100 分、普通接球加 60 分，漏接或失誤會中斷連擊。時間到顯示結果。

## 執行方式
解壓縮後直接用 Chrome、Edge 或 Safari 開啟 `index.html`，不需安裝任何軟體、API 或套件。

## 控制
- 左側：A 或 1
- 中間：S 或 2
- 右側：D 或 3
- 手機／平板：點擊球場上的對應位置，或下方按鈕。

## 作業要求
- HTML：遊戲介面、比分、按鈕、Canvas 球場。
- CSS：排版、響應式畫面與色彩。
- JavaScript：球動畫、難度、計分、連擊、倒數、開始／重玩、結果顯示。
- LocalStorage：使用 `swp05-volleyball-best-v1` 儲存此瀏覽器的跨難度最高分。
- 無外部依賴：可直接部署為靜態網站。

## GitHub Pages 部署
1. 登入 GitHub，建立新的 public repository，例如 `SWP05`。
2. 在 repository 選擇 Add file → Upload files。
3. 上傳解壓縮後的 `index.html`（以及此 README.md，如需要），確認檔案就在 repository 根目錄，並提交（Commit changes）。
4. 打開 Settings → Pages。
5. 在 Build and deployment 的 Source 選擇 Deploy from a branch。
6. 選擇 main 與 /(root)，按 Save。
7. 等候部署完成，再從 Pages 頁面開啟網址。通常為 https://你的GitHub帳號.github.io/SWP05/ 。

若想繳交，將實際的 GitHub Pages 網址及 GitHub repository 網址交給老師。

## 測試項目
- 開啟遊戲，選擇難度，按開始遊戲。
- 驗證計時、接球、計分、連擊、失誤與時間到結果。
- 重新整理頁面，確認最高分保留。
- 按重新開始，確認分數及連擊歸零，最高分保留。
- 使用不同難度與手機版操作。
