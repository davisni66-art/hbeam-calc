鋼構荷重計算書 PWA（完全離線版）使用說明
========================================

這個資料夾已移除所有外部網路套件，包含：
- index.html        （主程式，100% 離線可執行）
- manifest.json     （PWA 安裝設定檔）
- sw.js             （離線快取 Service Worker）
- icons/            （192px / 512px / iOS 主畫面圖示）

【方法一：最快上架手機（Netlify Drop，約 2 分鐘）】
1. 解壓縮本 zip，確認裡面有 index.html 等檔案。
2. 開啟 https://app.netlify.com/drop （可免費登入）。
3. 把「整個解壓縮後的資料夾」拖曳進去，會立刻產生一個 https://... 網址。
4. 用手機打開該網址：
   - Android (Chrome)：點上方「安裝到主畫面」按鈕，或右上角選單 → 安裝應用程式。
   - iPhone (Safari)：點底部「分享」→「加入主畫面」。
5. 開啟一次後即可快取離線，沒網路也能在工地直接使用！

【方法二：放到 GitHub Pages】
1. 在 GitHub 建立新 Repository，上傳解壓縮後的全部檔案（index.html 放根目錄）。
2. 到 Settings → Pages，將 Branch 設為 main / root 並儲存，取得 https://... 網址後即可安裝到手機。

【方法三：電腦直接用】
- 不用上傳，直接雙擊 index.html 就能在瀏覽器離線開啟使用。

【想要打包成 Android APK】
- 上架取得 https://... 網址後，開啟 https://www.pwabuilder.com/ ，貼上網址即可產生 APK / AAB 安裝檔。
