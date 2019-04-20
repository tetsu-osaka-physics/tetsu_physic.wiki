# Homebrewの導入
CUIによるインストール方法には色々ありますが，やはりHomebrewが一番でしょう． ターミナル（MacのCUIアプリ．標準で入ってます．）で以下の文章を打ってください（ユーザー名$の後ろにコピペ）．
```
$ /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
ターミナルでプロセスが進行している時は絶対に閉じないでください． これでHomebrewのインストールができます． また，この先ターミナルで Password: と言う風にパスワードを求められることがあります． Macに設定しているパスワードを入力してください．自分が打った文字は出てこないで注意． 
　次にHomebrew caskをインストールします．ターミナルで以下の文章を打ってください．
```
brew tap caskroom/cask
```
これでPCで簡単にソフトのインストールができるようになります．もうzipやexe，dmgをダウンロードする必要は（ほぼ）ありません！
# GS導入
nkscapeで，svg以外のScriptファイルをinkscapeで使ったりする時に必要です．mactexでGSを入れると，HomebrewがlinkできないGSが入るので，よくない．ターミナル：
```
brew install ghostscript
```
で先に入れて下さい．もし，先にmactexを入れた場合は，`usr/local`以下のghostscriptのフォルダを全部消し，`Library/caches/Homebrew`からキャッシュを消す．
# mactex導入
物理科ではpLaTeXという組版ソフトを使って教材を作っています．先ずはTeXのインストールから始めましょう．ターミナルで以下の文章を打ってください．
```
brew cask install mactex
```
# Atomの導入
　先程のステップでTeXディストリビューションのインストールが終わり，標準のエディタとしてTeX Shopが入っていると思います．ですが，TeX Shopは使わないようにしましょう．代わりに，Atomを使います．AtomはGitHub社製なので，GituHubとの相性が良いからです．ターミナルで次の文章を打ちましょう．
```
brew cask install atom
apm install language-latex latexer latextools latex pdf-view
```
次に，Atomでpathの設定をしてしまいます（あとで通します）．Atomの設定（command + ,）からPackagesを開いてlatexパッケージを開きます．そのSettingsで次のように設定します．
```
Tex Path: /usr/local/texlive/2018/bin/x86_64-darwin
Engine: platex
Opner: pdf-view
```
これでAtomのTeX設定は終わりです． もしtexlive201Xが出たら，texlive/201X/で設定する必要があります．
# Pathの設定
実際にTeXを使う際はpathを通しておく必要があります（鉄TeXとの優先順位変更のため）． ターミナル：
```
touch .bash_profile
atom ~/.bash_profile
```
でAtomを開き，
```
export PATH="/usr/local/texlive/2018/bin/x86_64-darwin:$PATH"
```
を入れて終了．もしtexlive201Xが出たら，texlive/201X/で設定する必要があります．
# ヒラギノフォントの埋め込み設定

