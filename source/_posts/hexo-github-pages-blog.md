---
title: '[Hexo] 使用 Hexo + GitHub Pages 架設個人 Blog'
date: 2024-11-14 22:58:36
updated: 2026-12-29 01:24:17
alias: Hexo-使用-Hexo-GitHub-Pages-架設個人-Blog/index.html
tags:
- hexo
---

# 什麼是 Hexo？

[Hexo](https://hexo.io/zh-tw/) 是一款以 Node.js 開發的靜態網站產生器，特色是簡單、速度快。它很適合用來架技術部落格或個人網站：文章用 Markdown 寫，再由 Hexo 轉成網頁。另外 Hexo 有大量的佈景主題和外掛，可以很快調整出想要的外觀與功能。

# 什麼是 GitHub？

[GitHub](https://github.com/) 只要是工程師就一定不陌生，它是目前全球最多人使用的程式碼託管平台，主要用來存放和管理軟體專案。它把 Git 的版本控制和協作工具整合在一起，讓開發者可以管理程式碼、追蹤變更，並和其他人一起完成專案。

<!-- more -->

# 為什麼選擇 GitHub 搭配 Hexo 來建立個人網站？

GitHub 搭配 Hexo 是很常見的架站組合，特別適合技術 Blog 或簡單的個人網站。主要有以下幾個原因：

1. 免費的網站託管服務

    **GitHub Pages** 提供免費的網站託管，很適合靜態網站（例如 Hexo 產生的網站）。
    * 成本低：不用付伺服器費用，有 GitHub 帳號就能用。
    * 簡單易用：把網站的靜態檔案推到 GitHub Pages，網站就會自動上線。

2. Hexo 使用簡單

    Hexo 是一款輕量、速度快的靜態網站產生器。
    * 支援 Markdown：用簡單的 Markdown 語法就能寫文章，寫起來比較省事。
    * 產生速度快：文章很多的時候，也能很快產生靜態檔案。
    * 擴充性好：**提供多種佈景主題與外掛**，可以依需求調整網站的功能和外觀。

3. GitHub 與 Hexo 搭配得很好

    Git 的版本控制
    * 調整網站時，每次變更都有紀錄。
    * 不小心改壞了，可以很快回到之前的版本。

    部署流程簡單
    * Hexo 提供 `hexo deploy` 指令，搭配 Git 部署外掛，一行指令就能把網站的靜態檔案部署到 GitHub Pages。

4. 穩定與安全

    GitHub Pages 的穩定性和安全性都有一定水準：
    * 可靠：GitHub 的伺服器分佈在全球各地，各地連線的速度和穩定性都不錯。
    * 自動 SSL 憑證：GitHub Pages 的網站都會自動設定好 HTTPS。

5. 可以用自己的網域，也適合展示作品
    * GitHub Pages 支援自訂網域，可以用自己的網址（例如 yourname.com），不過網域要另外購買。
    * 用 Hexo 可以建立作品集、技術部落格或個人網站，用來展示技能與成果，對求職和建立專業形象都有幫助。

# 安裝前的準備工具

在開始安裝 Hexo 之前，需要先準備以下工具：
1. [Git](https://git-scm.com/)：版本控制工具，用來管理專案的程式碼並進行部署。
2. [NVM（Node Version Manager）](https://github.com/nvm-sh/nvm)：Node.js 的版本管理工具，方便切換不同版本的 Node.js。
3. Node.js：Hexo 是用 Node.js 開發的，所以需要先安裝。建議用 **NVM** 安裝，之後要切換 Node.js 版本比較方便。
4. [Visual Studio Code](https://code.visualstudio.com/)：常見的編輯器，用來編輯 Hexo 專案裡的檔案。可以另外安裝 Markdown 相關的擴充套件，也可以改用其他你習慣的文字編輯器。

# 安裝 Hexo

準備好上述工具後，開啟終端機，用 npm 安裝 Hexo：
```bash
$ npm install hexo-cli -g
```

安裝完成後，可以用以下指令確認 Hexo 有沒有裝好：
```bash
$ hexo -v
```

不想全域安裝的話，也可以改用 `npx`：把這篇文章裡指令開頭的 `hexo` 換成 `npx hexo` 就行，例如 `npx hexo init`、`npx hexo server`。

# 建立 GitHub 專案

要把網站部署到 GitHub Pages，需要先建立一個 GitHub Repository：
1. 登入 GitHub。
2. 點擊右上角的「+」按鈕，選擇 New repository。
3. 輸入專案名稱（例如：username.github.io），一定要是 `.github.io` 結尾。
4. 選擇「Public」，並點擊 Create repository。

# 建立 Hexo 專案

GitHub Repository 建好之後，照以下步驟建立 Hexo 專案並部署：

1. 初始化 Hexo 專案：
    ```bash
    $ hexo init sshdennis.github.io
    $ cd sshdennis.github.io
    ```
    * `hexo init` 只能用在空的資料夾，所以這裡是直接建立一個新的資料夾，不用先把 repository clone 下來。

2. 安裝所需的套件：
    ```bash
    $ npm install
    ```

3. 啟動 Hexo server 並預覽網站：
    ```bash
    $ hexo server
    ```
    * 在瀏覽器輸入 <http://localhost:4000>，即可看到你的 Hexo 網站。

4. 安裝 Hexo 部署外掛，方便將網站內容推送到 GitHub Pages：
    ```bash
    $ npm install hexo-deployer-git --save
    ```

5. 在 `_config.yml` 設定要部署到哪個 repository：
    ```yaml
    deploy:
      type: git
      repo: git@github.com:sshdennis/sshdennis.github.io.git
      branch: master
    ```
    * `sshdennis` 記得換成你自己的帳號。
    * `branch` 填 GitHub Pages 用來發布網站的那個 branch，我用的是 `master`。

6. 清理 cache 並 deploy 網站到 GitHub Pages：
    ```bash
    $ hexo clean && hexo deploy
    ```

要注意的是，`hexo deploy` 推上去的只有產出的網頁，文章的原始檔不會一起備份到 GitHub。我後來把部署改成 GitHub Actions，原因和做法寫在[從本機 hexo deploy 改成 GitHub Actions 自動部署](/hexo-deploy-with-github-actions/)。

# Hexo 資料夾與檔案

Hexo 專案裡有幾個重要的目錄與檔案：
* `_config.yml`
  * 主要設定檔，用來設定網站資訊、路徑與外掛等。
* `source/`
  * 存放網站內容，例如文章與頁面。
* `public/`
  * 產生出來的靜態網站檔案，部署的就是這個目錄的內容。


# Hexo theme 佈景主題

Hexo 有很多佈景主題可以選，風格與功能各有不同。以下是兩個熱門的選擇：

* [Butterfly](https://github.com/jerryc127/hexo-theme-butterfly)
  * 設計精美、功能多，適合技術部落格。
  * 安裝與設定的文件很詳細，新手也容易上手。
* [NexT](https://github.com/next-theme/hexo-theme-next)
  * 設計簡約，功能模組化，方便客製化。
  * 支援多種社群分享按鈕與外掛。

# 結語

Hexo 是一款快速又有彈性的靜態網站產生器，不管是技術部落格還是個人作品集都適用。希望這篇教學能幫你順利架好自己的網站。有其他問題的話，歡迎在留言區提出！
