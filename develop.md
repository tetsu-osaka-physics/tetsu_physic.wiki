# 開発者向けのメモ
## 開発チームに参加する
1. GitHubアカウントの設定をする
  [GitHubのページ](https://github.com/)でサインアップする

2. gitアカウントの設定
   ターミナル：
   ```sh
   git config --global user.name "[username]"
   git config --global user.email "[address@mail.com]"
   ```
   `[usename]`と`[address@mail.com]`はGiuHubに登録した名前とメアド．

3. 鍵の生成
   ```sh
   mkdir ~/.ssh
   cd ~/.ssh
   ssh-keygen -t rsa
   ```
   で公開鍵を作る（３回くらいenter押す）．
   ```sh
   pbcopy < ~/.ssh/id_rsa.pub
   ```
   で公開鍵がコピーされる．
   [sshのページ](https://github.com/settings/ssh/new)で適当にtitleを入れて，Keyに公開鍵をペースト(`command+v`)．

4. tetsu-osaka-physicsに参加する（管理者が招待を送る）．

## ローカルへのclone
1. git用のディレクトリの生成
   ```sh
   mkdir ~/github && cd ~/github
   mkdir Tetsuryoku
   ```
2. `~/github/Tetsuryoku`にリモートリポジトリをcloneする（ssh経由）
   ```sh
   cd ~/github/Tetsuryoku
   git clone git@github.com:tetsu-osaka-physics/tetsu_physic.git
   git clone git@github.com:tetsu-osaka-physics/tetsu_physic.wiki.git
   git clone git@github.com:tetsu-osaka-physics/setting-up.git
   git clone git@github.com:tetsu-osaka-physics/samples.git
   ```

3. styファイルのシンボックリンクをTeXディストリビューションに作成
   ```sh
   sudo rm -rf /usr/local/texlive/texmf-local/tex/latex/local/tetsu_physic
   sudo ln -s ~/github/Tetsuryoku/tetsu_physic /usr/local/texlive/texmf-local/tex/latex/local
   sudo mktexlsr
   ```
   **注意**
   * LaTeXのコンパイルの際に`~/github/Tetsuryoku/tetsu_physic`内のstyファイルを参照するための設定
   * `get-sty.sh`は実行しないこと！（Desktopから削除してok）

## 開発とリモートへの反映
以下では`tetsu_physic`を編集する場合を想定します（branchはmasterのみ切ってます）
1. 編集するディレクトリへ移動，atomで開く
   ```sh
   cd ~/github/Teturyoku/tetsu_physic && atom .
   ```
2. atom上で編集，動作確認
3. commitしてpush
   `<commit-name>`は好きな名前をつけてください（何を修正したのか分かり易い名前で）．
   ```sh
   git add *
   git commit -m "<commit-name>"
   git push
   ```
atom上からも反映できる．
1. styファイル等をatomで編集，動作確認をした後，右下のGit(?)をクリック（?は変更の数）
2. `Stage All`をクリック
3. `<Commit message>` に修正の名前を書き，`commit to master`をクリック
4. 一番下の段の`push`をクリック


## その他
### Branch
* リモートのブランチ削除
  ```sh
  git push --delete origin [branch name]
  ```
* リモートで既に消えているが，ローカルには参照が残っている場合
  remoteブランチを単純参照して，remoteブランチでは削除されているがローカルに参照が残っているブランチを表示．
  すでに削除されているremoteブランチのローカル参照を削除してきれいにする
  ```sh
  git remote show origin
  git remote prune --dry-run origin
  git remote prune origin
  ```
* 複数のPCで作業する場合，ローカルのdevelopブランチでの`git push`で`origin/master`に通ってしまうことがあるので注意．
  `git push`でのpush先のリモートブランチを変更する時は，
  ```sh
  git branch [local branch name] --set-upstream-to origin/[remote branch name]
  ```

### 読みもの
pLaTeX2e以外の言語の入門的な記事
- LaTeX3の話：[TeX言語者のためのexpl3入門](https://blog.wtsnjp.com/2018/04/28/expl3-for-tex-users/)
- luaTeXの話：[LuaTeX-jaの使い方](https://ja.osdn.net/projects/luatex-ja/wiki/LuaTeX-ja%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
- ConTeXtの話：[ConTeXt超入門](http://konoyonohana.blog.fc2.com/blog-entry-14.html)
