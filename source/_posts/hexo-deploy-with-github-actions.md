---
title: '[Hexo] 從本機 hexo deploy 改成 GitHub Actions 自動部署'
tags:
  - hexo
date: 2026-12-29 01:39:39
---


這個部落格放了兩年沒動，最近想重新開始寫，動手前先回頭檢查了一次架構。結果最大的問題不在 Hexo 本身，而是當初照著教學設定的部署方式：在自己的電腦上跑 `hexo deploy`。

這篇記錄我怎麼把部署改成 GitHub Actions，以及過程中遇到的幾個問題。

# 原本的做法有什麼問題？

之前的流程是這樣：

1. 在筆電上寫 Markdown。
2. 跑 `hexo clean && hexo deploy`。
3. `hexo-deployer-git` 把 `public/` 裡產出的 HTML 推到 GitHub 的 `master` branch，GitHub Pages 再把它變成網站。

用起來很順，但有兩個當時沒注意到的問題：

1. 文章原始檔沒有備份

    `hexo deploy` 推上去的是**產出的 HTML**，不是 Markdown。我去看遠端的 repo，裡面只有 `index.html`、`css/`、`js/` 這些，一個 `.md` 都沒有。也就是說文章原始檔、`_config.yml`、主題設定全部只存在這台筆電上，硬碟壞了就只能從 HTML 反推回來。

    {% asset_img master-only-html.png 660 '"遠端的 master 裡只有產出的 HTML，沒有任何 Markdown 原始檔" "遠端的 master 裡只有產出的 HTML，沒有任何 Markdown 原始檔"' %}

2. 發文綁在一台電腦上

    要發文就得有這台電腦的 Node.js 環境、裝好的套件、還有 SSH key。換電腦或重灌之後，要先把環境裝回來才能發一篇文章。

<!-- more -->

# 改完之後的流程

改完之後變成：

1. 寫 Markdown。
2. `git push` 到 `main`。
3. GitHub Actions 自動安裝套件、跑 `hexo generate`、發布到 GitHub Pages。

原始檔進了版控，建置搬到 GitHub 上做，自己的電腦只需要 Git。

# 步驟一：把原始檔放進版控

先加 `.gitignore`，把不需要進版控的東西排除：

```
node_modules/
public/
.deploy_git/
db.json
.DS_Store
*.log
```

* `public/` 和 `db.json` 都是建置時產生的，不用存。
* `.deploy_git/` 是 `hexo-deployer-git` 的暫存目錄。

接著開一個新的 branch 放原始檔。原本的 `master` 裡是產出的 HTML，兩邊的歷史完全無關，所以我沒有動 `master`，另外開了 `main`：

```bash
$ git switch -c main
$ git add -A
$ git commit -m "把部落格原始檔納入版控"
```

**commit 之前記得檢查設定檔**。GitHub Pages 的 repo 通常是公開的，原始檔推上去就等於公開。主題設定檔裡如果填過留言系統或搜尋服務的金鑰，要先拿掉。可以用這個指令大致掃一次：

```bash
$ grep -nEi 'secret|token|api_key|password' _config.yml _config.next.yml
```

# 步驟二：新增 workflow

在專案裡建立 `.github/workflows/pages.yml`：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 26
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/configure-pages@v6
      - uses: actions/upload-pages-artifact@v5
        with:
          path: public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

幾個地方說明一下：

* `on.push.branches`：只有推到 `main` 才會觸發。`workflow_dispatch` 讓你可以在 GitHub 網頁上手動執行。
* `permissions`：發布到 Pages 需要 `pages: write` 和 `id-token: write`。
* `npm ci`：照 `package-lock.json` 安裝，版本跟本機完全一樣。所以 `package-lock.json` 一定要進版控。
* `npm run build`：就是 `hexo generate`，Hexo 初始化時已經寫在 `package.json` 的 `scripts` 裡。
* `node-version`：填你本機實際在用、確認建得起來的版本。
* 各個 action 的版本號是我寫這篇文章時的最新版，照抄之前建議到各自的 repo 確認一下。

# 步驟三：修正文章的「更新時間」

這一步很容易漏掉。Hexo 的 `_config.yml` 預設是：

```yaml
updated_option: 'mtime'
```

意思是文章的更新時間取自檔案的修改時間。在自己電腦上沒問題，但 GitHub Actions 每次都是重新 checkout 一份，所有檔案的修改時間都是建置當下。

我實際測過：把整個專案複製到另一個資料夾再建置，三篇兩年前的文章，修改時間全部變成今天。

修法是改成 `date`，更新時間就不再看檔案時間：

```yaml
updated_option: 'date'
```

之後文章有修改，就自己在 front matter 寫 `updated`：

```yaml
---
title: 文章標題
date: 2024-11-14 22:58:36
updated: 2024-11-23 00:56:31
---
```

舊文章原本顯示的修改時間，我是從線上的頁面抄回來補進 front matter 的，這樣改完之後顯示的時間跟之前一樣。

同樣的道理，沒有寫 `date` 的頁面（例如自己加的 404 頁）也會用檔案時間，記得補上固定的日期。

# 步驟四：調整 GitHub 的設定

workflow 推上去之後，還要到 GitHub 網頁改三個地方：

1. **Settings → Pages → Build and deployment → Source**，從 `Deploy from a branch` 改成 `GitHub Actions`。

    {% asset_img settings-pages-source.png 740 '"Settings → Pages，Source 選 GitHub Actions" "Settings → Pages，Source 選 GitHub Actions"' %}

2. **Settings → Environments → github-pages → Deployment branches and tags**，把 `main` 加進允許清單。

    {% asset_img settings-environment-branches.png 740 '"github-pages 環境允許發布的 branch 清單" "github-pages 環境允許發布的 branch 清單"' %}

3. **Settings → General → Default branch**，改成 `main`。

    {% asset_img settings-default-branch.png 640 '"Settings → General 的 Default branch" "Settings → General 的 Default branch"' %}

第 2 點是我實際遇到的。第一次 push 之後，建置成功，但發布那一步失敗，錯誤訊息是：

```
Branch "main" is not allowed to deploy to github-pages due to environment protection rules.
```

{% asset_img deploy-rejected.png 740 '"第一次執行：build 成功，deploy 被部署環境的規則擋下" "第一次執行：build 成功，deploy 被部署環境的規則擋下"' %}

原因是 Pages 的部署環境原本只允許 `master` 發布。把 `main` 加進去之後，回到 Actions 頁面對失敗的那一筆按 **Re-run failed jobs** 就過了。

這一步失敗不會影響線上的網站，舊版會繼續留著，可以放心處理。

# 步驟五：移除用不到的部署外掛

改用 GitHub Actions 之後，`hexo-deployer-git` 就用不到了：

```bash
$ npm uninstall hexo-deployer-git
```

`_config.yml` 的 `deploy` 區塊也一起清掉：

```yaml
deploy:
  type: ''
```

# 其他遇到的問題

## 同一台電腦有兩個 GitHub 帳號

我的電腦上同時有工作用和個人的 GitHub 帳號。第一次 push `main` 時被拒絕，查了才知道 SSH 登入到的是工作帳號，不是個人帳號。麻煩的是 `git fetch` 這類讀取的操作都正常，因為公開的 repo 任何帳號都能讀，要到 push 才會出錯。

原因和解法我另外寫了一篇：[同一台電腦使用多個 GitHub 帳號：SSH 設定與 IdentitiesOnly](/github-multiple-accounts-ssh/)。

## npm 的 registry 指到別的地方

我的電腦全域的 npm 設定指向公司內部的 registry，登入過期時連 `npm outdated` 都跑不了。個人專案不應該受這個影響，在專案根目錄放一個 `.npmrc` 就能分開：

```
registry=https://registry.npmjs.org/
```

# 怎麼確認沒有改壞？

改部署方式最怕的是「看起來成功，其實內容不一樣了」。我用了兩個方法確認：

1. 跟線上比對

    改之前先在本機建置一次，拿產出的 `search.xml` 跟線上的比對。`search.xml` 包含所有文章的內文，兩邊完全相同，就能確定本機的原始檔跟線上是同一版。

    ```bash
    $ curl -s https://你的網域/search.xml | cmp - public/search.xml
    ```

2. 模擬 GitHub Actions 的環境

    把 repo clone 到另一個資料夾，照 workflow 的步驟跑一次，再跟本機的產出比對：

    ```bash
    $ git clone . /tmp/ci-test
    $ cd /tmp/ci-test
    $ npm ci
    $ npm run build
    $ diff -rq public /原本的專案路徑/public
    ```

    前面說的更新時間問題，就是這樣測出來的。

# 現在怎麼發文

```bash
$ hexo new "english-file-name"
# 編輯 source/_posts/english-file-name.md
$ git add -A
$ git commit -m "新文章"
$ git push
```

push 之後大約一分鐘，新文章就會出現在網站上。

# 結論

`hexo deploy` 很方便，網路上大部分的教學也都這樣教，但它只幫你把產出的網頁推上去，原始檔的備份要自己處理。改成 GitHub Actions 之後：

* 文章和設定都在版控裡，有完整的修改紀錄。
* 發文只需要 Git，換電腦不用重建環境。
* 每次建置都從乾淨的環境開始，不會有「只有我的電腦建得起來」的狀況。

如果你的 Hexo 部落格也是用 `hexo deploy`，可以先去看一下遠端的 repo 裡有沒有 Markdown 原始檔。沒有的話，至少先把原始檔推到另一個 branch 備份起來。

# 同系列文章

這次重啟部落格的過程，我寫成三篇：

1. [Hexo] 從本機 hexo deploy 改成 GitHub Actions 自動部署（本篇）
2. [[Git] 同一台電腦使用多個 GitHub 帳號：SSH 設定與 IdentitiesOnly](/github-multiple-accounts-ssh/)
3. [[Hexo] 維運筆記：如何升級 Hexo 與相關套件](/hexo-upgrade-packages/)
