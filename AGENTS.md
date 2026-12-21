# 專案規則

這是高中生自己手寫的個人網站，用 GitHub Pages 發布在 `https://<帳號>.github.io/`。

- 用繁體中文（臺灣）回覆。
- 只用 HTML 和 CSS，需要時加一點原生 JavaScript。不用 npm、框架、建置工具或 CDN，除非 skill 裡有寫。
- 動手前先讀完 `index.html` 和 `style.css`。學生寫的文字、結構、class 名稱、顏色和排版都保留，只改這次任務需要的地方。用小範圍修改，不重寫整個檔案。
- 樣式寫在現有的 `style.css`，沿用學生原本的寫法。HTML 標籤上不寫 `style="..."`。
- 每個改動在手機寬度（約 375px）也要正常：不會左右捲動，文字和按鈕不被切掉。只有真的需要時才加 `@media (max-width: 600px)`。
- 網站在網域根目錄。根目錄的頁面用相對路徑（`style.css`、`games.html`）；`_layouts/` 裡的版型用 `/` 開頭（`/style.css`）。
- `index.html` 維持一般 HTML 檔：第一行是 `<!DOCTYPE html>`，不加 `---` front matter。
- 做完後列出改了哪些檔案、各改了什麼，再告訴學生怎麼檢查：在 `index.html` 按右鍵選「Open with Live Server」，要看哪一頁、點哪裡；按 F12 再按 Ctrl+Shift+M，把寬度設成 375 看手機版。
