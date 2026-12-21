---
name: dark-mode
description: 幫網站加深色模式切換按鈕：顏色改成 CSS 變數、加深色版本、用一個小 script.js 切換並記住選擇，第一次照系統設定。Use when the student wants dark mode, 深色模式, 夜間模式, or a light/dark theme toggle.
---

# 深色模式切換

做完會有：`style.css` 裡的顏色變數和深色版本、根目錄的 `script.js`、每一頁 `<header>` 裡一個切換按鈕。淺色模式要跟原本看起來一模一樣。

## 步驟

1. 讀完 `style.css`，和每一個有網站 `<header>` 的頁面（根目錄的 `.html`；有 `_layouts/default.html` 也算）。
2. 在 `style.css` 找出所有 `color`、`background`、`background-color`、`border` 系列裡的顏色（`#333`、`white`、`rgb(...)` 都算；`box-shadow` 不用管）。
3. 在 `style.css` 最上面加 `:root`，每種用途一個變數，值照抄原本的顏色。同一個顏色用在不同用途（例如白色同時是卡片背景和 footer 文字），就分成不同變數。例如：
   ```css
   :root {
     --bg: #fdf6e3;
     --text: #333;
     --card-bg: white;
     --accent: royalblue;
   }
   ```
   再把原本的顏色值換成 `var(--bg)` 這種寫法。只換顏色，其他屬性和數字都不動。
4. 補三個一定要有的顏色：
   - `body` 要有 `background-color: var(--bg);` 和 `color: var(--text);`。原本沒設的，變數值用 `--bg: #ffffff;`、`--text: #000000;`，在 `body` 規則裡補上（沒有 `body` 規則就新增）。
   - `a` 沒設顏色的話，加 `--link: #0000ee;`，並在最後加 `a { color: var(--link); }`。
5. 在 `:root` 下面加深色版本。變數名稱跟 `:root` 完全一樣、一個都不少，背景用深色、文字用淺色，文字要看得清楚：
   ```css
   :root[data-theme="dark"] {
     color-scheme: dark;
     --bg: #121212;
     --text: #e8e8e8;
     --card-bg: #1e1e1e;
     --accent: #8ab4f8;
     --link: #8ab4f8;
   }
   ```
6. 在根目錄新增 `script.js`，內容照抄：
   ```js
   // 深色模式：記住使用者的選擇，沒選過就跟系統設定
   const root = document.documentElement;
   const saved = localStorage.getItem("theme");
   const systemDark = window.matchMedia("(prefers-color-scheme: dark)").matches;
   root.dataset.theme = saved || (systemDark ? "dark" : "light");

   document.addEventListener("DOMContentLoaded", () => {
     const button = document.getElementById("theme-toggle");
     if (!button) return;
     const show = () => {
       const dark = root.dataset.theme === "dark";
       button.setAttribute("aria-pressed", dark);
       button.textContent = dark ? "☀️" : "🌙";
     };
     show();
     button.addEventListener("click", () => {
       root.dataset.theme = root.dataset.theme === "dark" ? "light" : "dark";
       localStorage.setItem("theme", root.dataset.theme);
       show();
     });
   });
   ```
7. 每一個步驟 1 找到的頁面都改兩處：
   - `<head>` 裡 `<link rel="stylesheet" ...>` 的下一行加 `<script src="script.js"></script>`（`_layouts/default.html` 寫 `/script.js`）。
   - `</header>` 的上一行加 `<button id="theme-toggle" type="button" aria-label="深色模式" aria-pressed="false">🌙</button>`。
8. 在 `style.css` 最後加 `#theme-toggle { font-size: 20px; padding: 4px 10px; cursor: pointer; }`。`<header>` 的 CSS 規則（選擇器可能是 `header` 或它的 class，例如 `.top`）有 `display: flex` 的話，在那個規則加 `flex-wrap: wrap;`，手機上按鈕才能換行。

## 完成後檢查

- [ ] 比對 `style.css` 的改動：只有顏色值變成 `var(...)`，加了 `:root`、深色區塊、補的 `body`／`a` 顏色和按鈕樣式。
- [ ] 每個 `var(--名稱)` 在 `:root` 和 `:root[data-theme="dark"]` 裡都有定義。
- [ ] 每個頁面都有一個 `<script src="script.js">` 和一個 `id="theme-toggle"` 的按鈕。
- [ ] 告訴學生：用 Live Server 開 `index.html`，點按鈕會切換，重新整理後還記得；每一頁都試一次；F12 → Ctrl+Shift+M，寬度 375 時按鈕不超出畫面。

## 不要做

- 不改淺色模式的任何顏色；不另外寫 `@media (prefers-color-scheme: dark)`，`script.js` 已經處理系統設定。
- 按鈕用 `<button>`，不用 `<div>` 或 `<a>`；JavaScript 放 `script.js`，不寫在 HTML 裡，不用 CDN。
