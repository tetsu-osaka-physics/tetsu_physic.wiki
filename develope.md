# 開発チームに参加する
1. GitHubアカウントの設定をする
  [GitHubのページ](https://github.com/)でサインアップする
2. gitアカウントの設定
  ターミナル：
  ```sh
  git config --global user.name=[username]
  git config --global user.email=[address@mail.com]
  ```
  `[usename]``[address@mail.com]`はGiuHubに登録した名前とメアド．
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
そもそも，GitHubとかgitとかなんだと言う話ですが，
* GitHubはリモートリポジトリ，
* 各人のPCのフォルダはローカルリポジトリ．
リモートリポジトリはネット上のファイルの保存場所で[こんな風に](https://github.com/tetsu-osaka-physics/tetsu_physic)誰でもブラウザから見れます．
`get-sty.sh`は，このリモートリポジトリを各人のPCのtexディストリブーションにコピーしている訳です．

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



# How to develop
1. 自分のPCに
* リモートリポジトリを`git clone`してくる．
* `tetsu_physic`はmasterブランチとdevelopブランチ切ってる．
* ローカルブランチはdevelopだけでok．ローカルのmasterブランチは不要．
* ローカルのdevelopブランチからリモートのdevelopブランチにコミットできるよう設定．
* AtomだとgitへのコミットもGUIでできて便利．
* Atomでローカルリポジトリ（自分のmacにある`tetsu_physic`とかのフォルダのこと）を開く．
* 編集が終わったら，Atomの右下のGitてタブを開いて，左上のStage All，を押す．Commit messageに適当に入力してcommit to developを押す．
* Atom右下のGitHubタブを開いてOpen new pull requestを開く．
* ブラウザが開かれるのでプルリクを実行する．

# Branch
ブランチ関連（管理者向け）

* リモートのブランチ削除
```
git push --delete origin [branch name]
```
* リモートで既に消えているが，ローカルには参照が残っている場合
remoteブランチを単純参照して，remoteブランチでは削除されているがローカルに参照が残っているブランチを表示して，すでに削除されているremoteブランチのローカル参照を削除してきれいにする
```
git remote show origin
git remote prune --dry-run origin
git remote prune origin
```
複数のPCで作業する場合，ローカルのdevelopブランチでの`git push`で`origin/master`に通ってしまうことがあるので注意（バグが残ったものを`origin/master`に上げると顰蹙を買う）．`git push`でのpush先のリモートブランチを変更する時は，
```
git branch [local branch name] --set-upstream-to origin/[remote branch name]
```
