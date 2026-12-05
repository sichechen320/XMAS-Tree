# 聖誕樹名字牆

靜態網頁 + Firebase Realtime Database 即時同步，可直接放在 GitHub Pages。

## 功能
- 每位訪客可掛上／更新／撤除自己的名字（最多 20 字），按 ↻ 重新整理就能看到別人的名字
- 名字依加入的先後順序，由樹頂往下、由左到右自動排列（第 1 列 1 個、第 2 列 2 個……）
- 更新名字不會改變順序；撤除後後面的名字會自動往前補位

## 設定步驟
1. 到 https://console.firebase.google.com 建立專案
2. **Build → Realtime Database** 建立資料庫
3. **Build → Authentication → Sign-in method**：啟用「匿名」
4. Realtime Database 的「規則」頁貼上 `database.rules.json` 的內容並發布
5. 專案設定 → 新增 Web 應用程式，把設定貼到 `config.js`

## 部署到 GitHub Pages
1. 把 `index.html`、`config.js`、`database.rules.json`、`README.md` 上傳到 repo
2. Settings → Pages → Branch 選 `main`，資料夾 `/ (root)`
3. 開啟 `https://你的帳號.github.io/repo名稱/`

## 備註
- Firebase 的 apiKey 公開是正常的，安全性由資料庫規則控制：每人只能改自己的名字
- 每位訪客（依瀏覽器匿名身分）只有一個名字；清除瀏覽器資料後會變成新身分
- 本機測試請用 `python3 -m http.server`（ES module 不能用 file:// 開啟）

## 連線方式
- 不使用 Firebase SDK，直接用 REST 讀寫，載入很快；讀取最多等 8 秒，失敗會顯示錯誤
- 頁面會先顯示上次看到的名字，再讀取最新名單
- 建立 Realtime Database 時，位置選離使用者最近的（台灣建議 `asia-southeast1`）
- 尚未填 `config.js` 時會進入「示範模式」，名字只存在自己的瀏覽器
- **Claude 內的預覽無法連到 Firebase**，只能看示範模式；要測試雲端同步請部署到 GitHub Pages
