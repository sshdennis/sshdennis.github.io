---
title: '[Hexo] 維運筆記：如何升級 Hexo 與相關套件'
tags:
  - hexo
date: 2026-12-29 01:39:42
---


部落格放了兩年沒動，重新開始寫之前，我把 Hexo 和相關套件一次升到最新版。這次跨了一個大版本（Hexo 7 到 8），主題也落後了好幾版。

升級的指令只有一行，花時間的是「怎麼確認升級之後網站沒壞」。這篇記錄我的做法。

# 先看落後多少

在專案目錄執行：

```bash
$ npm outdated
```

我的結果是這樣：

```
Package                  Current  Wanted  Latest
hexo                       7.3.0   7.3.0   8.1.2
hexo-generator-searchdb    1.4.1   1.5.0   1.5.0
hexo-renderer-marked       6.3.0   6.3.0   7.0.1
hexo-theme-next           8.21.1  8.29.1  8.29.1
```

三個欄位的意思：

* **Current**：現在裝的版本。
* **Wanted**：在 `package.json` 允許的範圍內，能升到的最高版本。
* **Latest**：這個套件目前的最新版。

`package.json` 裡寫的 `"hexo": "^7.3.0"`，`^` 代表「只接受 7.x」。所以 hexo 的 Wanted 還是 7.3.0，跑 `npm update` 不會把它升到 8。**跨大版本要自己明確指定**。

<!-- more -->

# 升級之前：先留一份比對的基準

升級前先把目前的建置結果存起來，等一下才有東西可以比：

```bash
$ hexo clean && hexo generate
$ cp -R public /tmp/public-before
```

如果你跟我一樣用 NexT 主題，順便把主題的預設設定檔也留一份，後面會用到：

```bash
$ cp node_modules/hexo-theme-next/_config.yml /tmp/next-default-before.yml
```

# 升級

用 `@latest` 明確指定要最新版：

```bash
$ npm install hexo@latest hexo-renderer-marked@latest hexo-generator-searchdb@latest hexo-theme-next@latest
```

裝完確認一下版本，還有新版對 Node.js 的要求：

```bash
$ npm outdated
$ node -p "require('./node_modules/hexo/package.json').engines"
{ node: '>=20.19.0' }
```

`npm outdated` 沒有輸出，就表示都是最新了。Hexo 8 需要 Node.js 20.19 以上，如果你是用 GitHub Actions 建置，記得 workflow 裡的 Node.js 版本也要符合。

# 處理 npm audit 的警告

`npm install` 結束時通常會提醒有已知漏洞。我這次的數字變化：

| 時間點 | 已知漏洞數 |
|---|---|
| 升級前 | 26 |
| 升級到最新版之後 | 23 |
| 執行 `npm audit fix` 之後 | 12 |

`npm audit fix` 會在不破壞相容性的範圍內，更新那些「套件的套件」：

```bash
$ npm audit fix
```

剩下的 12 個，`npm audit` 會建議你執行 `npm audit fix --force`。**先不要急著執行**，看清楚它打算做什麼。以我的例子，它的「修法」是把 hexo 降回 4.1.1、hexo-renderer-marked 降回 5.0.0，等於把剛升好的版本退回好幾年前。

這 12 個警告都來自同一個底層套件，而它是最新版 Hexo 自己在用的，目前只能等上游更新。

至於要不要緊：Hexo 是靜態網站產生器，這些套件只有在建置時執行，處理的也是我自己寫的文章，不會出現在訪客瀏覽的網頁裡。所以我的判斷是可以接受，之後定期再看一次。

# 驗證：升級之後有沒有壞

## 重新建置，看有沒有錯誤

```bash
$ hexo clean && hexo generate
```

留意輸出裡有沒有 `WARN` 或 `ERROR`。我這次沒有，產出的檔案數量也跟升級前一樣是 74 個。

## 比對升級前後的產出

```bash
$ diff -rq /tmp/public-before public
```

我的結果是 74 個檔案裡有 39 個不同。看起來很多，但細看都在預期內：

* `js/`、`css/` 底下的檔案：主題的程式本身更新了。
* 每一頁的 HTML：版本號變了、載入的外部資源版本變了（例如 Font Awesome 從 6.6.0 變成 7.3.1）、選單按鈕的結構有調整。

真正要確認的是**文章內文有沒有變**，因為 Markdown 的轉換器也升了一個大版本。有一個簡單的檢查方式：`search.xml` 和 `atom.xml` 裡面包含所有文章轉換後的內文，如果這兩個檔案沒有出現在差異清單裡，就代表內文完全一樣。

我這次 `search.xml`、`atom.xml`、`sitemap.xml` 都沒有變。

## 檢查主題的設定檔

NexT 的設定方式是在專案根目錄放一份 `_config.next.yml`，蓋過主題的預設值。主題升級之後，預設值可能改變，也可能有選項被改名或移除，所以要比對新舊兩版的預設設定：

```bash
$ diff /tmp/next-default-before.yml node_modules/hexo-theme-next/_config.yml
```

我這次看到的變動裡，有一個要特別注意：

```diff
- darkmode: false
+ darkmode: true
```

預設值從關閉變成開啟。還好我的 `_config.next.yml` 裡有明確寫 `darkmode: false`，所以不受影響。如果當初沒寫、靠的是預設值，升級之後網站就會多出深色模式。

其他的變動是新增了幾個選項，以及移除了幾個我本來就沒在用的第三方服務。

## 實際看畫面

最後還是要用眼睛看：

```bash
$ hexo server
```

打開 `http://localhost:4000`，我會檢查這幾樣：

* 首頁、文章頁、標籤頁、歸檔頁的版面。
* 文章頁側邊的目錄。
* 程式碼區塊有沒有上色。
* 站內搜尋。
* 把瀏覽器視窗拉窄，看手機版的版面。
* 開瀏覽器的開發者工具，看 Console 有沒有錯誤。

下面是同一篇文章升級前後的畫面，除了行距有一點點差異，看不出其他不同：

{% asset_img before-after.png '"同一篇文章升級前後的畫面對照" "同一篇文章升級前後的畫面對照"' %}

這裡有個小插曲。我一開始是用程式自動截圖來比對，截出來的圖裡側邊的目錄是空的，差點以為升級把它弄壞了。後來才確定是截圖的時間點太早，主題的進場動畫還沒播完。等動畫結束再量一次，目錄是正常的。自動化檢查看到異常時，先確認是網站的問題還是檢查方式的問題。

## 模擬乾淨的環境

如果是用 GitHub Actions 部署，還要確認「從零開始安裝」也建得起來：

```bash
$ git clone . /tmp/ci-test
$ cd /tmp/ci-test
$ npm ci
$ npm run build
$ diff -rq public /原本的專案路徑/public
```

我的結果只有 `css/main.css` 不同，差在一個顏色值。這個值每次建置都不一樣，升級前就是這樣，跟這次升級無關。

# 上線

都確認過之後，把 `package.json` 和 `package-lock.json` 一起 commit：

```bash
$ git add package.json package-lock.json
$ git commit -m "套件升級到最新版"
$ git push
```

兩個檔案都要 commit。`package-lock.json` 記錄每個套件實際安裝的版本，GitHub Actions 的 `npm ci` 就是照它來裝的。

上線之後如果有問題，因為升級是獨立的一個 commit，退回去很簡單：

```bash
$ git revert HEAD
$ git push
```

所以建議**升級單獨一個 commit**，不要跟文章或設定的修改混在一起。

# 整理成檢查清單

1. `npm outdated` 看落後多少。
2. 保存目前的 `public/` 和主題的預設設定檔。
3. `npm install 套件@latest` 升級。
4. `npm audit fix`，但不要加 `--force`。
5. 重新建置，確認沒有 `WARN`、`ERROR`。
6. 比對升級前後的產出，確認 `search.xml` 沒有變。
7. 比對主題新舊版的預設設定。
8. `hexo server` 實際看畫面。
9. 單獨一個 commit，push 上線。

# 結論

升級本身不難，麻煩的是放太久沒升，一次跨很多版本，要檢查的東西就變多。這次因為文章不多、主題也沒有客製化太多，整個過程還算順利。

之後我打算固定每隔幾個月跑一次 `npm outdated`，每次只跨一點點，出問題也比較容易找到原因。

# 同系列文章

這次重啟部落格的過程，我寫成三篇：

1. [[Hexo] 從本機 hexo deploy 改成 GitHub Actions 自動部署](/hexo-deploy-with-github-actions/)
2. [[Git] 同一台電腦使用多個 GitHub 帳號：SSH 設定與 IdentitiesOnly](/github-multiple-accounts-ssh/)
3. [Hexo] 維運筆記：如何升級 Hexo 與相關套件（本篇）
