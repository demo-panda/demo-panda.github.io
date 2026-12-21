---
name: blog
description: 用 GitHub Pages 內建的 Jekyll 幫網站加一個 Markdown 部落格（blog/ 資料夾、文章列表、第一篇文章、共用版型）。Use when the student wants a blog, 部落格, 文章, 日記, or to write posts in Markdown.
---

# 加一個部落格

GitHub Pages（從 `main` 分支根目錄發布）會自動用 Jekyll 把 `.md` 變成網頁，學生不用安裝或建置任何東西，也不需要 `_config.yml`、Gemfile 或 front matter。`index.html` 沒有 front matter，Jekyll 會原樣發布它。

做完會有：`_layouts/default.html`（共用外框）、`blog/index.md`（文章列表）、`blog/hello.md`（第一篇文章），`index.html` 的 header 多一個「部落格」連結。

## 步驟

1. 讀完 `index.html` 和 `style.css`。
2. 在 `index.html` 加「部落格」連結：
   - `<header>` 裡已經有 `<nav>`：照原本連結的寫法（有包 `<li>` 就也包 `<li>`），在最後加一個 `<a href="blog/">部落格</a>`。根目錄其他有同樣 `<header>` 的頁面也加。
   - 還沒有 `<nav>`：在 `</header>` 的上一行加入
     ```html
     <nav>
       <a href="index.html">首頁</a>
       <a href="blog/">部落格</a>
     </nav>
     ```
     再在 `style.css` 最後加 `nav { display: flex; flex-wrap: wrap; gap: 8px 16px; }`。找出 `<header>` 的 CSS 規則（選擇器可能是 `header` 或它的 class，例如 `.top`）：有 `text-align: center` 就在 `nav` 加 `justify-content: center;`；有 `display: flex` 就在那個規則加 `flex-wrap: wrap;`。
3. 建立 `_layouts/default.html`：把改好的 `index.html` 整份複製過來，再只改三件事：
   - `<title>` 改成 `<title>{{ page.title }} - 原本的標題</title>`。
   - 每個本機路徑前面加 `/`：`style.css` → `/style.css`、`images/me.png` → `/images/me.png`、`index.html` → `/index.html`、`blog/` → `/blog/`。`http` 開頭的網址不改。
   - `<main>` 和 `</main>` 中間全部刪掉，換成跟 `index.html` 的 section 同樣標籤和 class 的外框，裡面只放 `{{ content }}`：
     ```html
     <main>
       <section>
         {{ content }}
       </section>
     </main>
     ```
4. 建立 `blog/index.md`：
   ```markdown
   # 部落格

   <!-- 新文章：在下面加一行 - [標題](檔名.html)，新的放最上面 -->

   - [我的第一篇文章](hello.html)
   ```
5. 建立 `blog/hello.md`，第一行就是 `# 標題`，日期寫今天：
   ```markdown
   # 我的第一篇文章

   2026-12-21

   我做好了自己的網站，這是我的第一篇文章。

   [回文章列表](index.html)
   ```
6. 在回覆裡告訴學生：
   - 新增文章：在 `blog/` 新增 `檔名.md`（檔名用小寫英文和 `-`），第一行寫 `# 標題`；在 `blog/index.md` 加一行 `- [標題](檔名.html)`（是 `.html` 不是 `.md`）；commit、push 後等 1～2 分鐘，開 `https://<帳號>.github.io/blog/`。
   - Live Server 看不到 `.md` 變成的網頁，點「部落格」打不開是正常的。寫文章時用 Markdown 預覽（Ctrl+Shift+V，Mac 是 Cmd+Shift+V），預覽會套用 `style.css`。完整頁面要 push 之後在網站上看；GitHub 的 Actions 分頁出現綠勾就是更新好了。

## 完成後檢查

- [ ] 重讀 `_layouts/default.html`：有 `{{ page.title }}` 和 `{{ content }}`，所有本機路徑都是 `/` 開頭，`<main>` 裡沒有首頁的內容。
- [ ] `blog/index.md` 每個 `xxx.html` 連結都有對應的 `blog/xxx.md`。
- [ ] `index.html` 第一行還是 `<!DOCTYPE html>`，只多了部落格連結。
- [ ] 告訴學生用 Live Server 開 `index.html`，確認首頁沒壞、「部落格」連結有出現；F12 → Ctrl+Shift+M，寬度 375 時 nav 不超出畫面。

## 不要做

- `index.html` 不加 front matter，不改成 `.md`。
- 不建 `_config.yml`、`_posts/`、Gemfile（下面的選用預覽除外），不用 JavaScript 或 CDN 讀 Markdown。
- 文章連結寫 `.html`，不寫 `.md`。

## 選用：想在 Codespaces 看完整預覽

只有學生要求才做。第一次 `bundle install` 要等幾分鐘。

1. 新增 `Gemfile`：
   ```ruby
   source "https://rubygems.org"
   gem "github-pages", group: :jekyll_plugins
   ```
2. 在 `.gitignore` 加 `_site/`、`.jekyll-cache/`、`Gemfile.lock` 三行（沒有這個檔就新增）。
3. 終端機執行 `bundle install`，再執行 `bundle exec jekyll serve`，打開 4000 port 的網址，看 `/blog/`。
