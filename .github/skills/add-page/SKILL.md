---
name: add-page
description: 幫網站新增一個頁面（例如「我的遊戲」「作品集」），並在每一頁的 header 放同一組導覽連結（nav）。Use when the student wants a new page, a second page, or links between pages.
---

# 新增一個頁面

做完會有：根目錄一個新的 `<檔名>.html`，外觀跟 `index.html` 一樣；每一頁的 `<header>` 裡都有同一組導覽連結。

## 步驟

1. 讀完 `index.html` 和 `style.css`。記下 `<header>`、`<footer>` 的寫法，還有 `<section>` 用的標籤和 class。
2. 決定檔名和頁面名稱。檔名只用小寫英文、數字和 `-`（例如 `games.html`）；頁面名稱用學生說的中文（例如「我的遊戲」）。學生沒說要什麼頁面，先問他。下面步驟裡的 `games.html`、「我的遊戲」都換成這一步決定的檔名和名稱。
3. 先在 `index.html` 加導覽連結：
   - `<header>` 裡已經有 `<nav>`：照原本連結的寫法（有包 `<li>` 就也包 `<li>`），在最後加一個 `<a href="games.html">我的遊戲</a>`。
   - 還沒有 `<nav>`：在 `</header>` 的上一行加入下面這段，然後做第 5 步。
     ```html
     <nav>
       <a href="index.html">首頁</a>
       <a href="games.html">我的遊戲</a>
     </nav>
     ```
   - 根目錄其他有同樣 `<header>` 的頁面，也改成一樣的 `<nav>`。
   - 有 `_layouts/default.html` 的話也加，路徑前面加 `/`（`/games.html`）。
4. 建立新頁面 `games.html`，由三段組成：
   - 從 `index.html` 第一行複製到 `</header>`（整段照抄，含剛加好的 `<nav>`），只把 `<title>` 改成「我的遊戲 - 原本的標題」。
   - 新的 `<main>`：裡面放一個跟 `index.html` 一樣寫法（同樣標籤、同樣 class）的 `<section>`，內容是 `<h2>我的遊戲</h2>` 和學生要放的東西。學生沒給內容就放 `<p>這裡還沒寫內容。</p>`。
   - 從 `index.html` 的 `<footer>` 複製到 `</html>`，整段照抄。
5. 只有這次新加了 `<nav>` 才做：在 `style.css` 最後加
   ```css
   nav {
     display: flex;
     flex-wrap: wrap;
     gap: 8px 16px;
   }
   ```
   找出 `<header>` 的 CSS 規則（選擇器可能是 `header` 或它的 class，例如 `.top`）：
   - 有 `text-align: center`：`nav` 再加 `justify-content: center;`。
   - 有 `display: flex`：在那個規則裡加一行 `flex-wrap: wrap;`，手機上 nav 才能換到下一行。

## 完成後檢查

- [ ] 重新讀新頁面：從 `<!DOCTYPE html>` 到 `</html>` 都在，標籤都有關好，`<head>` 裡有 `<link rel="stylesheet" href="style.css">`。
- [ ] 每一頁的 `<nav>` 一模一樣，每個 `href` 指到的檔案真的存在，大小寫也一樣（GitHub Pages 分大小寫）。
- [ ] 新頁面裡的圖片、iframe 路徑都指到存在的檔案或網址。
- [ ] 告訴學生：用 Live Server 開 `index.html`，點 nav 到新頁面再點「首頁」回來；F12 → Ctrl+Shift+M，寬度 375，nav 不會超出畫面。

## 不要做

- 導覽列直接寫在每一頁的 HTML 裡，不用 JavaScript 產生或載入。
- 不新增 CSS 檔，不在標籤上寫 `style="..."`。
- 不搬動或刪除 `index.html` 原本的內容，除非學生要求。
- 不改 Pyxel 遊戲檔（遊戲的 `.html` 沒有網站的 `<header>`，不用加 nav）。
