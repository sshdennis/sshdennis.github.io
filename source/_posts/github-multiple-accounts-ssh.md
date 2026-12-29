---
title: '[Git] 同一台電腦使用多個 GitHub 帳號：SSH 設定與 IdentitiesOnly'
tags:
  - git
date: 2026-12-29 01:39:37
---


工作用的電腦上，除了公司的 GitHub 帳號，常常也會想用自己的帳號管理個人專案。我的做法是每個帳號各用一把 SSH key，再用 SSH 的 Host alias 區分。

這個設定用了很久都沒事，直到最近整理部落格、要 push 到個人的 repo 時被拒絕。查了一輪才知道，SSH 一直是用工作帳號的身分在連線，只是之前剛好沒遇到會出錯的操作。

這篇整理多個帳號並存的設定方式，以及這個問題的原因和解法。範例用兩個帳號說明，要加第三個、第四個也是同樣的步驟，文末有整理。

<!-- more -->

# 基本設定

## 1. 每個帳號各產生一把 key

```bash
$ ssh-keygen -t ed25519 -C "work" -f ~/.ssh/id_ed25519_work
$ ssh-keygen -t ed25519 -C "personal" -f ~/.ssh/id_ed25519_personal
```

`-f` 指定檔名，每把 key 存成不同的檔案，才不會互相蓋掉。`-C` 是註解，方便之後辨認是哪一把。

## 2. 把公鑰加到各自的 GitHub 帳號

分別登入每個帳號，到 **Settings → SSH and GPG keys → New SSH key**，貼上對應的公鑰內容：

```bash
$ cat ~/.ssh/id_ed25519_personal.pub
```

同一把 key 只能加到一個 GitHub 帳號，所以有幾個帳號就要幾把 key。

## 3. 在 SSH 設定檔裡用 Host alias 區分

編輯 `~/.ssh/config`：

```
# 工作帳號：直接用 github.com
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes

# 個人帳號：用一個自己取的別名
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
```

`github.com-personal` 是自己取的名字，不是真的網域。SSH 看到這個名字時，會照設定連到 `HostName` 指定的 `github.com`，並使用 `IdentityFile` 指定的那把 key。

`IdentitiesOnly yes` 那一行很重要，後面會說明少了它會發生什麼事。

## 4. 個人專案的 remote 網址改用別名

把網址裡的 `github.com` 換成剛才取的別名：

```bash
# 原本 GitHub 給的網址
git@github.com:personal-account/my-blog.git

# 改成
git@github.com-personal:personal-account/my-blog.git
```

clone 的時候直接用改過的網址：

```bash
$ git clone git@github.com-personal:personal-account/my-blog.git
```

已經 clone 下來的 repo，用 `git remote set-url` 修改：

```bash
$ git remote set-url origin git@github.com-personal:personal-account/my-blog.git
```

工作的 repo 維持原本的 `github.com`，不用改。

## 5. 每個 repo 設定自己的作者資訊

SSH key 決定的是「用哪個帳號連線」，commit 上顯示的作者則是另一回事，由 Git 的 `user.name` 和 `user.email` 決定。兩者要分開設定。

在個人專案的目錄裡執行（不加 `--global`，只對這個 repo 生效）：

```bash
$ git config user.name "personal-account"
$ git config user.email "personal@example.com"
```

沒設的話，會沿用全域的設定，個人專案的 commit 就會掛上公司的 email。公開的 repo 尤其要注意。

帳號或 repo 一多，每個 repo 都要記得設一次，很容易漏掉。後面「帳號變多之後」那一節有自動套用的做法。

# 我遇到的問題：fetch 正常，push 被拒

我原本的設定少了 `IdentitiesOnly yes`：

```
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
```

`git fetch`、`git ls-remote` 都正常，但 push 的時候被拒絕，訊息的最後兩行是：

```
Please make sure you have the correct access rights
and the repository exists.
```

## 先確認登入的是哪個帳號

GitHub 提供一個測試連線的方式：

```bash
$ ssh -T git@github.com-personal
Hi work-account! You've successfully authenticated, but GitHub does not provide shell access.
```

用的是個人帳號的別名，GitHub 回應的卻是工作帳號。

## 原因

SSH 連線時可以用的 key 有兩個來源：設定檔裡 `IdentityFile` 指定的檔案，以及 ssh-agent 裡已經載入的 key。

用 `ssh-add -l` 可以看 ssh-agent 裡有哪些 key：

```bash
$ ssh-add -l
256 SHA256:xxxxxxxx work (ED25519)
```

我的 agent 裡只載入了工作用的那一把。這種情況下，SSH 會先拿 agent 裡的 key 去試。GitHub 認得這把 key，所以直接驗證通過，把我當成工作帳號，根本沒輪到 `IdentityFile` 指定的個人 key。

接下來的行為就說得通了：

* **fetch 正常**：個人的 repo 是公開的，任何 GitHub 帳號都能讀。
* **push 被拒**：工作帳號對個人的 repo 沒有寫入權限。

也因為讀取都正常，這個問題可以藏很久。如果個人的 repo 是私有的，會在第一次 clone 時就出錯，反而比較早知道。

# 解法：IdentitiesOnly yes

在個人帳號的 Host 區塊加上一行：

```
Host github.com-personal
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_personal
  IdentitiesOnly yes
```

意思是這個 Host 只能使用 `IdentityFile` 指定的 key，不管 ssh-agent 裡有什麼。

改完之後驗證：

```bash
$ ssh -T git@github.com-personal
Hi personal-account! You've successfully authenticated, but GitHub does not provide shell access.

$ ssh -T git@github.com
Hi work-account! You've successfully authenticated, but GitHub does not provide shell access.
```

每個別名各自對應到正確的帳號。再用 `--dry-run` 試推一次，確認有寫入權限，但不會真的送出任何東西：

```bash
$ git push --dry-run origin main
```

# 帳號變多之後

## 再加一個帳號

要加第三個帳號時，前面的步驟照做一次就好，原本的設定都不用動：

1. 產生一把新的 key，檔名跟其他把不同。
2. 把公鑰加到新的 GitHub 帳號。
3. 在 `~/.ssh/config` 加一個 Host 區塊，取一個新的別名：
    ```
    Host github.com-side
      HostName github.com
      User git
      IdentityFile ~/.ssh/id_ed25519_side
      IdentitiesOnly yes
    ```
4. 這個帳號的 repo，remote 網址用新的別名：`git@github.com-side:side-account/my-site.git`。
5. 用 `ssh -T git@github.com-side` 確認回應的是新帳號。

每個 Host 區塊都寫了 `IdentitiesOnly yes`，所以不管有幾把 key、ssh-agent 裡載入了哪些，各個別名都只會用自己那一把。

## 作者資訊自動套用

帳號一多，最容易漏掉的是作者資訊：新建的 repo 忘了設，commit 就會掛上全域設定的那個身分。

Git 的 `includeIf` 可以依條件載入另一份設定檔。既然 remote 網址已經用別名區分帳號，就可以拿它當條件。在 `~/.gitconfig` 加上：

```ini
[user]
  name = work-account
  email = work@example.com

[includeIf "hasconfig:remote.*.url:git@github.com-personal:*/**"]
  path = ~/.gitconfig-personal

[includeIf "hasconfig:remote.*.url:git@github.com-side:*/**"]
  path = ~/.gitconfig-side
```

再幫每個帳號建一份設定檔，例如 `~/.gitconfig-personal`：

```ini
[user]
  name = personal-account
  email = personal@example.com
```

之後只要 repo 的 remote 網址用的是 `github.com-personal`，就會自動套用個人帳號的作者資訊，不用每個 repo 各設一次。在 repo 裡執行 `git config user.email` 可以確認套用的是哪一個。

這個做法有兩點要注意：

* 需要 Git 2.36 以上的版本。
* 條件看的是 remote 網址，所以剛 `git init`、還沒加 remote 的 repo 不會套用，這時候 commit 用的仍然是全域的身分。先 `git remote add` 再 commit 就沒問題。

如果你的 repo 是照帳號分資料夾放的，也可以改用資料夾當條件，剛建好的 repo 一樣會套用：

```ini
[includeIf "gitdir:~/personal/"]
  path = ~/.gitconfig-personal
```

# 排查時好用的指令

| 想確認的事 | 指令 |
|---|---|
| 這個 Host 實際登入到哪個帳號 | `ssh -T git@github.com-personal` |
| ssh-agent 裡載入了哪些 key | `ssh-add -l` |
| 某個 Host 最後生效的設定 | `ssh -G git@github.com-personal` |
| 某一把 key 本身能不能用 | `ssh -T -o IdentitiesOnly=yes -o IdentityAgent=none -i ~/.ssh/id_ed25519_personal git@github.com` |
| repo 的 remote 網址 | `git remote -v` |
| 這個 repo 會用什麼作者資訊 commit | `git config user.name`、`git config user.email` |
| 有沒有寫入權限（不會真的推） | `git push --dry-run origin main` |

`ssh -G` 會印出很多行，可以只看需要的：

```bash
$ ssh -G git@github.com-personal | grep -iE '^(hostname|identityfile|identitiesonly) '
hostname github.com
identitiesonly yes
identityfile ~/.ssh/id_ed25519_personal
```

第四個指令是我用來釐清問題的：完全不經過 ssh-agent，只用指定的那把 key 連線。它回應的是個人帳號，就能確定 key 本身沒問題，問題出在 SSH 選了別把 key。

# 結論

同一台電腦用多個 GitHub 帳號，不管有幾個，要顧到的都是三件事：

1. **連線身分**：每個帳號一把 key 加上 Host alias，而且每個 Host 都要寫 `IdentitiesOnly yes`。
2. **remote 網址**：每個 repo 的網址要用它所屬帳號的別名。
3. **作者資訊**：每個 repo 各自設定 `user.name` 和 `user.email`，或是用 `includeIf` 自動套用。

其中第一點最容易出問題，因為少了 `IdentitiesOnly yes` 時，讀取公開的 repo 完全正常，看不出異狀。設定完之後建議用 `ssh -T` 把每個別名都測一次，確認回應的帳號是對的。

# 同系列文章

這次重啟部落格的過程，我寫成三篇：

1. [[Hexo] 從本機 hexo deploy 改成 GitHub Actions 自動部署](/hexo-deploy-with-github-actions/)
2. [Git] 同一台電腦使用多個 GitHub 帳號：SSH 設定與 IdentitiesOnly（本篇）
3. [[Hexo] 維運筆記：如何升級 Hexo 與相關套件](/hexo-upgrade-packages/)
