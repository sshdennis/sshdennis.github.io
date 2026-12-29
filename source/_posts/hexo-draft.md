---
title: '[Hexo] 如何使用 Draft 機制高效管理文章'
date: 2024-11-23 00:52:23
updated: 2026-12-29 01:24:17
alias: Hexo-如何使用-Draft-機制高效管理文章/index.html
tags:
- hexo
---


用 Hexo 寫部落格時，可能會遇到這樣的情況：

有些文章還在構思階段，不想公開，但又想方便地預覽和編輯。Hexo 的 Draft 機制就是為了這個需求設計的，讓寫到一半的文章可以先放著，不會被發佈出去。

# 什麼是 Hexo 的 Draft 機制？

在 Hexo 中，Draft（草稿）是還沒完成的文章。這些文章放在 `source/_drafts` 目錄，而不是一般文章所在的 `source/_posts`。

這個機制有幾個好處：
1. 避免誤 deploy 未完成的文章：草稿不會被產生成網站的靜態檔案，也就不會被 deploy 到 GitHub Pages。
2. 集中管理未完成的內容：草稿放在同一個目錄，一眼就知道哪些文章還在寫。
3. 可以在本機預覽：Hexo 提供 `--draft` 參數，寫草稿的時候可以在本機預覽。

<!-- more -->

# 建立草稿

要建立一篇新的草稿，可以使用以下指令：
```bash
$ hexo new draft <title>
```

這會在 `source/_drafts` 目錄下建立一個新的 Markdown 檔案，檔名是 `<title>.md`。例如：
```bash
$ hexo new draft "my-first-draft"
```

產生的檔案是 `source/_drafts/my-first-draft.md`，內容會帶有 Hexo 預設的 Front Matter，例如：
```yaml
---
title: my-first-draft
date: 2024-11-22 12:00:00
tags:
---
```

接著就可以開始編輯這篇草稿。

# 本機預覽草稿

寫草稿的過程中，常常需要看一下排版和實際效果。`hexo generate` 預設不會把草稿輸出到 `public` 目錄，但只要加上 `--draft` 參數，就可以在本機預覽草稿：
```bash
$ hexo server --draft
```
* 加上這個參數後，`source/_drafts` 目錄下的文章也會出現在本機的預覽網站上。
* 存檔後 Hexo 會自動重新產生頁面，重新整理瀏覽器就能看到修改結果。如果另外安裝 hexo-browsersync 這類外掛，連重新整理都可以省掉。

# 發佈草稿

草稿寫完、準備轉成正式文章時，可以使用以下指令：
```bash
$ hexo publish <title>
```

`<title>` 是草稿的檔名（不含 `.md` 副檔名）。例如：
```bash
$ hexo publish "my-first-draft"
```

這個指令會做兩件事：
  1. 把草稿檔案從 `source/_drafts` 搬到 `source/_posts`。
  2. 檔名與內文維持不變，並在 Front Matter 補上發佈日期。

接著就可以像一般文章一樣，用 `hexo generate` 和 `hexo deploy` 把它部署到 GitHub Pages。如果你的部落格是用 GitHub Actions 部署（做法見[從本機 hexo deploy 改成 GitHub Actions 自動部署](/hexo-deploy-with-github-actions/)），把檔案 push 上去就會自動發布。

# 反悔草稿

如果已經把草稿發佈成正式文章，之後又想改回草稿，只要手動把檔案搬回 `source/_drafts` 目錄就可以了。例如：
```bash
$ mv source/_posts/my-first-draft.md source/_drafts/
```

不需要再執行其他指令，Hexo 是依檔案所在的目錄來區分草稿與正式文章。

# 為什麼要使用 Draft 機制？

Draft 機制在管理文章時有幾個實用的好處：
1. 避免未完成的內容公開

    寫部落格難免會有寫到一半的文章，Draft 機制可以確保這些內容不會意外出現在網站上。
2. 同時管理多篇草稿

    可以同時寫好幾篇文章，只挑完成的發佈，不影響其他草稿。
3. 邊寫邊預覽

    搭配 `--draft` 參數，可以一邊編輯一邊在本機預覽，修改起來比較快。

# 結論

Hexo 的 Draft 機制簡單又實用，適合手上同時有好幾篇文章在寫的人。有了它，你可以：
1. 集中管理未完成的文章，避免誤部署。
2. 邊寫邊預覽，修改起來更有效率。
3. 自己決定文章的發佈時機，等內容準備好再公開。

如果你也在用 Hexo 寫文章，很推薦把 Draft 機制用起來！
