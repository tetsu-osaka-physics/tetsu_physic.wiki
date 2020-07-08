# 開発チームに参加する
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
  で公開鍵を作る．
  ```sh
  pbcopy < ~/.ssh/id_rsa.pub
  ```
  で公開鍵をコピーして，[sshのページ](https://github.com/settings/ssh/new)で適当にtitleを入れて，Keyに公開鍵をペースト(`command+v`)．

4. tetsu-osaka-physicsに参加する（管理者が招待を送る）．

5. [リポジトリ](https://github.com/tetsu-osaka-physics/tetsu_physic)をWatchingにする．

# 軽い説明
## リポジトリ
そもそも，GitHubとかgitとかなんだと言う話ですが，
- GitHubはリモートリポジトリ，
- 各人のPCのフォルダはローカルリポジトリ．
リモートリポジトリはネット上のファイルの保存場所で[こんな風に](https://github.com/tetsu-osaka-physics/tetsu_physic)誰でもブラウザから見れます．
`get-sty.sh`は，このリモートリポジトリを各人のPCのtexディストリビューションにコピーしている訳です．

開発の際は，自分のPCでファイルをいじります．ただし，ローカルリポジトリで変更を加えても，リモートに反映させなければ（他の人達は見れないので）意味がありません．その為に，
```sh
git push
```
によって，ローカルリポジトリをリモートリポジトリへpushします．

複数人で開発している場合は，他の人が新しい物を作って（この段階では他の人のローカルリポジドリでの更新です），リモートリポジトリにpushしてくることがあります．
（リモートリポジトリが更新される）
この時，自分のローカルリポジトリは古い状態なので，リモートリポジトリに追い付かせる必要があります：
```sh
git pull
```
でリモートリポジトリをローカルリポジトリにpullします．これで，自分のローカルリポジトリは最新の状態になります．

## ブランチ
ブランチの詳しい概念はネットで検索してください．現在は
- リモート
  - master
  - develop
- ローカル
  - develop

だけで開発を行っています．本当は別のブランチも切った方が良いんだけど面倒w
複数人で開発する場合はちゃんとブランチ切りましょう）．
ただ，更新頻度はそんな高く無いし，develop一本で行ける気もする...（こまめにpullしろよ！）．

## conflict
複数人で開発する場合，全員に別のブランチを切って，誰が何をどうするかってのを共有しておくのが大事
（こう言うこと考えると一人でやる方が楽なんだよね）．

開発者は，自分のローカルブランチを対応するリモートブランチにpushして，developにプルリクする．
自分のリモートブランチにはエラーあるやつ上げても構わないので，バックアップもかねてこまめにpush．
開発の間，ローカルのdevelopブランチは消しても構わない（ややこしいし）．

開発が完成したら，リモートの自分のブランチをリモートのdevelopにプルリクする．
責任者がプルリクを承認する．
これで開発は終わり．開発者はローカル・リモートの自分のブランチを消す．
ローカルのdevelopブランチにリモートのdevelopをpullして，新しく開発用の自分のブランチを切る．

責任者は良い感じのタイミングでリモートdevelopからリモートmasterにプルリクして承認．

# 開発の流れ
- リモートリポジトリを`git clone`してくる．
- ローカルのdevelopブランチからリモートのdevelopブランチにコミットできるよう設定．
- AtomだとgitへのコミットもGUIでできて便利．
- Atomでローカルリポジトリを開く．
- 編集が終わったら，Atomの右下のGitてタブを開いて，左上のStage Allを押す．Commit messageに適当に入力してcommit to developを押す．
- Atom右下のGitHubタブを開いてOpen new pull requestを開く．
- ブラウザが開かれるのでプルリク（リモートdevelopからリモートmaster）を実行する．
- **できなきゃ最悪，ブラウザ上でGitHub開いて編集すれば良い．**

# Branch
ちょっとしたコマンド集
- リモートのブランチ削除
```sh
git push --delete origin [branch name]
```
- リモートで既に消えているが，ローカルには参照が残っている場合
remoteブランチを単純参照して，remoteブランチでは削除されているがローカルに参照が残っているブランチを表示して，すでに削除されているremoteブランチのローカル参照を削除してきれいにする
```sh
git remote show origin
git remote prune --dry-run origin
git remote prune origin
```
- 複数のPCで作業する場合，ローカルのdevelopブランチでの`git push`で`origin/master`に通ってしまうことがあるので注意．
`git push`でのpush先のリモートブランチを変更する時は，
```sh
git branch [local branch name] --set-upstream-to origin/[remote branch name]
```

# その他
## 技術的なこと
- 開発者は`get-sty`使うより，ローカルリポジトリのシンボリックリンクを`/usr/local/texlive/texmf-local/tex/latex/local`に作ったほうが良い（commitする前に動作確認できる）．
  新しい`sty`ファイルがある場合は`sudo mktexlsr`する必要がある．

## 読みもの
pLaTeX2e以外の言語の入門的な記事
- LaTeX3の話：[TeX言語者のためのexpl3入門](https://blog.wtsnjp.com/2018/04/28/expl3-for-tex-users/)
- luaTeXの話：[LuaTeX-jaの使い方](https://ja.osdn.net/projects/luatex-ja/wiki/LuaTeX-ja%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9)
- ConTeXtの話：[ConTeXt超入門](http://konoyonohana.blog.fc2.com/blog-entry-14.html)
