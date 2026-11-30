# 捉放法｜Pond-Field v1.0.3

剛剛の數位小教室 — 2026-11-30 驗收版（控制列與觀察盤版面微調）。
原「線上捉放法」由剛名老師與王楹老師共同開發。

## 部署
解壓縮後，將 `index.html`、`home-button.js` 放在 `Pond-Field` repository 根目錄。README.md 可選擇上傳。
GitHub Pages：main / (root)。預期網址：https://pipipopo7410.github.io/Pond-Field/

## 檔案
- index.html：原驗收教材；小、中、大族群固定為 100、200、400 隻，預設小族群，介面仍隱藏實際數量；控制列五等分，觀察盤數值框縮小並留白；其他教材程式與美術不變。
- home-button.js：正式共用 v2.0-b.4，僅新增 Pond-Field → pond-field 單元映射。正式網址允許確認後重新載入，不清除其他教材紀錄。
- 離線鏡像須同時包含 HTML 與 JS，並由 Bio-Class 重新建置離線快取；鏡像識別使用 pond-field。
- 本機 file:// 開啟可測教材與首頁按鈕；正式共用腳本基於來源及路徑驗證，非正式來源不顯示重新開始。
