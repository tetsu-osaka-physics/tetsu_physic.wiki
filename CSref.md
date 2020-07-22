TeXとLaTeXのコントロールシークエンスのメモ（目的別）．開発の際に役立つかもね．

コマンドラインから，
```sh
texdef -t tex -s <control sequence>
```
で`\<control sequence>`を調べることができる．`latex.ltx`で定義されている場合は
```sh
latexdef -t tex -s <control sequence>
```
で調べる．`hoge.sty`の場所を知りたい時は
```sh
kpsewhich hoge.sty
```
LaTeXのマクロは`latex.ltx`，jsarticleは`jsarticle.cls`で検索．

# トークン・展開・スコープ
## トークン
トークンとマクロ引数の違いに注（[引用元](https://zrbabbler.hatenablog.com/entry/20120311/1331438078)）．

トークンの基本的なルールとして，
- 複数の空白文字は 1 つと見做される
- 制御綴の直後の空白文字は無視される
- コメントは無視される

マクロの引数はグルーピングが考慮される．

```LaTeX
\someproc A  {B C\relax  } {'\\}\nil %?
```
の**トークン**は，
- `A`
- ` `
- `{`
- `B`
- ` `
- `C`
- `\relax`
- ` `
- `}`
- ` `
- `{`
- `'`
- `\\`
- `}`
- `\nil`
になる．`\someproc`の引数は
- `A`
- `B C\relax`
- `'\\`
- `\nil`
になる．

## 展開
展開のルールについては[この記事](https://texwiki.texjp.org/?TeX%E5%85%A5%E9%96%80%2F%E3%83%9E%E3%82%AF%E3%83%AD%E3%81%AE%E4%BD%9C%E6%88%90#na8d9f89)を参照．
詳しい使い方は[この記事](https://qiita.com/zr_tex8r/items/342bf5c500c35fedb58d)．
もっと発展的なのは[これ](https://qiita.com/zr_tex8r/items/d39a1902b7231b3d8912)．

- 展開の抑制：`\expandafter`．次の制御綴を展開しない．
- 制御綴の中身を全て展開して定義：`\edef`
- 展開しない：`\noexpand`（`\edef`中で使用すると，定義の際に展開されない．実行時は展開される）

```LaTeX
\def\A#1#2{#1 is #2}
\def\B{\BB\BB}
\def\BB{foo}
\def\C{bar}
```

```LaTeX
\A\B\C % -> \B is \C -> \BB\BB is bar -> foofoo is bar

\expandafter\A\B\C % -> \A\BB\BBbar -> \BB is \BBbar -> foo is foobar

\expandafter\expandafter\A\B\C % -> \expandafter \B is \C -> \B is bar -> \BB\BB is bar -> foofoo is bar

\expandafter\expandafter\expandafter\A\B\C % -> \expandafter\A\BB\BBbar -> \Afoofoobar -> f is oofoobar

\def\hoge{\B\C}
\A\hoge % -> error
\expandafter\A\hoge % -> \A\B\C -> foofoo is bar

\edef\hoge{\B\C} % -> \def\hoge{foofoobar}
\A\hoge % -> error
\expandafter\A\hoge % -> \Afoofoobar -> f is oofoobar

\edef\hoge{\noexpand\B\C} % -> \def\hoge{\Bfoo}
\A\hoge % -> error
\expandafter\A\hoge % -> \A\Bfoo -> \B is foo -> \BB\BB is bar -> foofoo is bar

\def\twice#1{#1#1}
\twice\twice hoge % -> error
\expandafter\twice\twice{ho}ge % -> \twicehohoge -> hhohoge
\expandafter\twice\twice{{ho}}ge % -> \twice{ho}hoge -> hohohoge
```

## リラックス
`\relax`


## マクロ解説
### `\global<assignment>`
`<assignment>`はマクロアサインメントでも，非マクロアサインメントでも可能．全てのグループ（`{`と`}`もしくは，`\bgroup`と`\egroup`で囲まれたもの）に対し，アサインメントが適用される．
```LaTeX
{\def\A{hoge}\A} % -> hoge
{\def\A{hoge}}\A % -> erorr
{\global\def\A{hoge}}\A % -> hoge
```

### `\ignorespaces<optional spaces>`
後続の空白トークンを無視する．展開不可能な空白以外のトークンが現れるまでトークンを展開し続ける．
```LaTeX
\def\test#1{(#1)\ignorespaces}
\test{a} b\par
\test{a} b a\par
\test{a} \par      b a\par
\def\test{ a}
(\ignorespaces     \test)b\par
(\ignorespaces  f g\test)b\par
\def\test#1{(\ignorespaces #1)}\par
\test{ a}b\par
\test{ a } b
```

# 定義
詳しい話は[これ](https://texwiki.texjp.org/?TeX%E5%85%A5%E9%96%80%2F%E3%83%9E%E3%82%AF%E3%83%AD%E3%81%AE%E4%BD%9C%E6%88%90#v38e683c)参照．

`\hoge{A}{B}{C}`を`$\frac{dA}{dB}(C)$`というマクロとして定義したければ
```LaTeX
\newcommand\hoge[3]{\frac{d#1}{d#2}(#3)}
```
とすれば良い．以下の例は全て出力結果が違う．
```LaTeX
$\hoge ABCDE$ % #1 -> A, #2 -> B, `#3 -> C
$\hoge A{BC}DE$ % #1 -> A, #2 -> BC, `#3 -> D
$\hoge{A}(B){C}$ % #1 -> A, #2 -> (, `#3 -> B
```

`\def`はもっと柔軟に定義できる．例えば，`\hoge{A}(B){C}`を`$\frac{dA}{dB}(C)$`というマクロとして定義したければ
```LaTeX
\def\hoge#1(#2)#3{\frac{d#1}{d#2}(#3)}
```
とする．以下の例は全て出力結果が違う．
```LaTeX
$\hoge A(BCD)E$ % #1 -> A, #2 -> BCD, #3 -> E
$\hoge ABC(D)E$ % #1 -> ABC, #2 -> D, #3 -> E
$\hoge A{BC}(D)E$ % #1 -> A{BC}, #2 -> D, #3 -> E
```

- 特別な事情がない限りは`\newcommand`と`\renewcommand`使えばいい．
- 定義の中で行末が制御綴じゃない場合は空白が入るので，`%`をつける．（逆にこれを利用して空白入れることも可能）

## マクロ解説
### `\@namedef<tokens>`
```LaTeX
\def\@namedef#1{\expandafter\def\csname #1\endcsname}
```
文字列`#1`を`\def\#1`とする．#1は展開されるので，文字トークンを出力する制御綴トークンも入れることが可能．

### `\@nameuse<tokens>`
```LaTeX
\def\@nameuse#1{\csname #1\endcsname}
```
トークン`#1`を`\#1`なる制御綴とする．#1は展開されるので，文字トークンを出力する制御綴トークンも入れることが可能．

### `\csname`
`\endcsname`との間に囲まれたトークンを制御綴にする．展開して文字トークンとなる制御綴も入れることができる．
ただし，展開の結果がTeXのプリミティブだとエラーになる．
もし新しく作られた制御綴が未定義なら，`\relax`のように定義される．（`\nameuse`と同じ）

### `\gdef<control sequence><parameter text>{<replacement text>}`
```LaTeX
\global\def
```

### `\long<macro-definition assignment>`
`\long`を使えば，マクロの引数に`\par`を含むことができる．`\global`や`\outer`との併用も可能（順序は関係ない）．
もし，`\ifx`によって比較されるトークンがマクロなら，`\long`を含めて，二つのマクロが同一かどうか判断される．

- `\outer<macro-definition assignment>`
もし，マクロの前に`\outer`がつけられれば，別マクロの引数としての使用（など）が禁止される．
```LaTeX
\def\macro#1{#1 is true.}
\outer\def\outerMacro#1{'#1 is arugument'}
\def\Macro#1{'#1 is arugument'}
```
とすれば，`\macro{\outerMacro{hoge}}`はエラー，`\macro{\Macro{hoge}}`はエラー出ない．
もし，`\ifx`によって比較されるトークンがマクロなら，`\outer`を含めて，二つのマクロが同一かどうか判断される．

### `\@ifundefined<tokens>`
```LaTeX
\def\@ifundefined#1{%
  \ifcsname#1\endcsname\@ifundefin@d@i\else\@ifundefin@d@ii\fi{#1}}
\long\def\@ifundefin@d@i#1\fi#2{\fi
  \expandafter\ifx\csname #2\endcsname\relax
  \@ifundefin@d@ii
  \fi
  \@secondoftwo}
\long\def\@ifundefin@d@ii\fi#1#2#3{\fi #2}
```
`\@ifundefined{hoge}{fuga}{foo}`みたいにすれば，`\hoge`が定義されていなければ`fuga`に，定義されていれば`foo`になる．

# 条件分岐
[これ](https://texwiki.texjp.org/?TeX%E5%85%A5%E9%96%80%2F%E3%83%9E%E3%82%AF%E3%83%AD%E3%81%AE%E4%BD%9C%E6%88%90#u303eedc)．

`\if`と`\ifx`は挙動が少し違うのでややこしい．

## マクロ解説
### `\ifmmode`
数式モードならtrue．`align`環境スタート時点では`\ifmmode`がfalseなので，`\relax\ifmmode`とする必要がある．

### `\@ifnextchar`
```LaTeX
\long\def\@ifnextchar#1#2#3{%
  \let\reserved@d=#1%
  \def\reserved@a{#2}%
  \def\reserved@b{#3}%
  \futurelet\@let@token\@ifnch}
```
次の文字が`#1`なら`#2`，それ以外の場合は`#3`になる．
```LaTeX
\newcommand\hoge{\@ifnextchar[%]
\@hoge\@@hoge}
\def\@hoge[#1]#2{#1 is #2}
\def\@@hoge#1{hoge is #1}

\hoge[foo]{fuga} -> foo is fuga
\hoge{fuga} -> hoge is fuga
```

### `\@ifstar`
```LaTeX
\def\@ifstar#1{\@ifnextchar *{\@firstoftwo{#1}}}
```
`*`付きのマクロを作る時に使用．次の文字が`*`なら１つ目，そうでなければ２つ目．
```LaTeX
\newcommand\hoge{\@ifstar{\foo}{\bar}}
\newcommand\foo{foo}
\newcommand\bar{bar}
\hoge -> bar
\hoge* -> foo
```

# 置換とか
## マクロ解説
### `\@car`
```LaTeX
\def\@car#1#2\@nil{#1}
```
`\@car abc\@nil`は`a`になる．

### `\@cdr`
```LaTeX
\def\@cdr#1#2\@nil{#2}
```
`\@car abc\@nil`は`bc`になる．

### `\@firstoftwo`
```LaTeX
\long\def\@firstoftwo#1#2{#1}
```
`\@car \@nil` とは挙動が違う．
```LaTeX
\@firstoftwo abc -> ac
\@firstoftwo {ab}c -> ab
\@firstoftwo a{bc} -> a
\@firstoftwo {abc} -> abc
```

### `\@secondoftwo`
```LaTeX
\long\def\@secondoftwo#1#2{#2}
```
挙動：
```LaTeX
\@secondoftwo abc -> ac
\@secondoftwo a{bc} -> bc
\@secondoftwo {ab}c -> c
\@secondoftwo {abc} ->
```

### `@gobble`
```LaTeX
\long\def \@gobble #1{}
\long\def \@gobbletwo #1#2{}
\long\def \@gobblethree #1#2#3{}
\long\def \@gobblefour #1#2#3#4{}
```
文字を消す時に使う．
```LaTeX
\@gobble abcde -> bcde
\@gobbletwo abcde -> cde
\@gobblethree abcde -> de
\@gobblefour abcde -> e
```
グルーピングに注意が必要．
```LaTeX
\@gobblefour a{bcd}e{fg}hijk -> hijk
```

# ラベル・参照
## マクロ解説
### `\@newl@bael<tokens><tokens><tokens>`
```LaTeX
\def\@newl@bel#1#2#3{{%
  \@ifundefined{#1@#2}%
    \relax
    {\gdef \@multiplelabels {%
       \@latex@warning@no@line{There were multiply-defined labels}}%
     \@latex@warning@no@line{Label `#2' multiply defined}}%
  \global\@namedef{#1@#2}{#3}}}
```
展開の結果，`\label{<foo>}`は，`hoge.aux`に`\global\def\r@<foo>{{<currentlabel>}{<thepage>}}`を書き出すことになる．

### `\label<tokens>`
```LaTeX
\def\label#1{\@bsphack
  \protected@write\@auxout{}%
         {\string\newlabel{#1}{{\@currentlabel}{\thepage}}}%
  \@esphack}
```
`\lablel{<foo>}`とすれば，`hoge.aux`に保護付きで，`\newlabel{<foo>}{{<currentlabel>}{<thepage>}}`を書き出す．
その他のコマンドは空白とかの処理．

### `\newlabel`
```LaTeX
\def\newlabel{\@newl@bel r}
```
`\label{<foo>}`は，`hoge.aux`上で`\@newl@bel r{<foo>}{{<currentlabel>}{<thepage>}}`となる．

### `\r@<foo>`
```LaTeX
\global\def\r@<foo>{{<currentlabel>}{<thepage>}}
```
`\label<foo>`毎に定義される．`hoge.aux`から`{<currentlabel>}{<thepage>}`を抽出する．

### `\ref<tokens>`  
```LaTeX
\def\ref#1{\expandafter\@setref\csname r@#1\endcsname\@firstoftwo{#1}}
```
`\r@#1`つまり`{<currentlabel>}{<thepage>}`から，`<currentlabel>`を取り出す．



# ボックス・グルー
## TeXのモードとボックス
- 水平モード（horizontal mode）：TeXにおけるもっとも標準的なモードが「水平モード」．このモードではtexファイルにある文字の羅列をどんどん読み込み，データとしてどんどん右に追加する．一つの段落が全て読み込まれると，TeXは段落を，幅が`\hsize`の行に分割する．それぞれの行は一つの「ボックス」となる．

- 制限水平モード（restricted horizontal mode）：`\hbox`で作られるボックスの中のモード．ボックスをひたすら横に並べ，改行はできない．
- 垂直モード（vertical mode）：ページに出力する時にボックスを垂直に並べるモード．ペナルティなどで，改ページの場所をTeXが空気を読んでくれる．
- 内部垂直モード（internal vertical mode）：`\vbox`, `\vtop`, `\vcenter`で作られるボックス内のモード．上と同じことをローカルに実行する．ひたすらボックスを垂直に並べていく．`\vbox`でできるボックスに対し，改ページはできない．
- インライン数式モード（inline math mode）：改行せずに，本文の続きで数式を出力するモード．`$...$`で作られる．
- 別行立て数式モード（display math mode）：改行して，数式を表示するモード．`$$...$$`で作られる．

デフォルトは垂直モード．上述の通り，制限水平モードは`\hbox`で始まる．内部垂直モードは`\vbox`で始まる．水平モードは通常の文字，`\noindent`, `\hskip`, `\indent`, `\vrule`, `\quad`, `\hfil`, etc...で始まる．また，垂直モードは`\vskip`, `\hrule`, `\vfil`, etc...で始まる．また，ボックスは入れ子になる．例えば，
```
a \vbox{\hsize=5cm \hbox{AAAAAAAAAA}\hbox{B}C\hbox{DDD}}.
```
だと，`a`で水平モードが始まり，`a`というボックス，`\vbox{}`というボックス，`.`というボックスを横に並べる．`\vbox`中は，デフォルトが内部垂直モードで，`\hbox{AAAAAAAAAA}`というボックス，`\hbox{B}`というボックスが垂直に並べられるが，次の`C`で水平モードに切り替わる．よって，次の`\hbox{DDD}`というボックスは単に`C`の横に並べられる．

また，ボックスのサイズは`\hbox to <width>`で変えることができる．詳しくは`\hsize`の項目を参照．

`\hbox`の制限水平モード内ではボックスはbaselineが揃うように並べられる．そして，その共通のbaselineが`\hbox`で作られるボックス自体のbaselineになる．`\vbox`の内部垂直モードだと，一番下のボックスのbaselineが，`\vbox`で作られるボックス自体のbaselineになる．`\vtop`を使うと，一番上のボックスのbaselineが`\vtop`で作られるボックス自体のbaselineになる：
```
aaaa \vtop{\hsize=5cm \hbox{AAAAAAAAAA}\hbox{B}C\hbox{DDD}}.
```
また，位置を調整したいときは，
- 上：`\raise`（水平モード）
- 下：`\lower`（水平モード）
- 左：`\moveleft`（垂直モード）
- 右：`\moveright`（垂直モード）
を使う：
```
aaaa \lower 1cm \vbox{\hsize=5cm \hbox{AAAAAAAAAA}\moveright 1cm \hbox{B}C\hbox{DDD}}.\par
```

##グルー
グルーは，TeX上の文字（ボックス）の間に作る，伸縮可能な空白こと．グルーは，
`<fixed part> plus <stretchable part> minus <shrinkable part>`で構成される．
もし，ボックスの中にいくつかの伸縮可能なグルーがあれば，それぞれが均等に伸びる．もし，全てのグルーを伸ばしてもボックスの長さに足らなければ，"Underfull box"エラーがでる．

## マクロ解説
### `\box<8-bit register number>`
```LaTeX
\setbox0=\hbox{AB Hello, World.}
\box0\par
\setbox1=\hbox{You were in a box, but now you are not!}
\box1\box0
```
`\box0`を使ったので，0番目のボックスレジスタは空になっている．よって，`\box1\box0`では`\box1`のみ表示される．

### `\copy<8-bit register number>`
現在のリストに，ボックスレジスターのコピーを加える．`\box`と似ているけど，`\copy`はレジスタの中身を変えない．
```LaTeX
\setbox0=\hbox{AB Hello, World.}
\copy0\par
\setbox1=\hbox{Are you still in a box?}
\copy1\copy0
```
`\copy0`で0番目のボックスレジスタは空にならないので，`\copy1\copy0`では`\copy1`, `\copy0`両方とも表示される．

### `\hbox<box specification>{<horizontal material>}`
`\hbox`の高さは，中にあるボックスの高さと同じになる．水平モードで使えば段落に，垂直モードで使えば現在のページに追加される．２行にまたがることは出来ない．
  - `\hbox {material}`：特に何もない．ただ行を跨ぐことができなくなる．
  - `\hbox to <dimen> {material}`：ボックスを`<dimen>`の長さに設定する．
  - `\hbox spread <dimen> {meterila}`：ボックスの長さを，自然な長さより`<dimen>`の分だけ長くする
```LaTeX
This is \hbox{an interrupted} line.\par
This is \hbox spread 1em{also an interrupted} line.\par
\hbox to 3in{\vrule\hfil This is a centered line.\hfil\vrule}\par
```

### `\hfil`
  ```LaTeX
  \hskip 0pt plus 1fil
  ```
  無限に伸長可能なグルー．

### `\hfill`
  ```LaTeX
  \hskip 0pt plus 1fill
  ```
  無限に伸長可能なグルー．`\hfill`は`\hfil`より強い．

### `\hskip<glue>`
水平・数式モードで，グルーを挿入する．`\hfil`と`\hfill`を作るために，filとfillと併用する．数式グルーとは併用できない．垂直モードで使われると，新規の段落が追加される．

グルーの３つの長さ`<dimen1>`, `<dimen2>`, `<dimen3>`に対し，`<dimen1>`の分だけスキップする．スキップは`<dimen2>`の分だけ伸長可能，`<dimen3>`の分だけ短縮可能．`<dimen2>`に正の値を設定しても`<dimen3>`に負の値を設定しても良い．省略した場合は0になる．

```LaTeX
Here is a line of text\par
\hskip0.25in Here is a second line of text.\par
\kern0.25in Here is a third line of text.\par
\noindent\kern0.25in Here is a final line of text.\par
```

### `\kern<dimen>`
```LaTeX
A kern may be used \kern0.25in anywhere.\par
\kern0.25in However, the results may be unexpected if the mode is wrong.\par
\noindent\kern0.25in See what I mean?
```

### `\skip<8-bit register number>=<glue>`
TeXには`\skip0`から`\skip255`の256個のスキップレジスタがある．それぞれにグルーが設定されている．`\advance`, `\multiply`, `\divide`での算術演算が可能．
TeXはグルーの伸縮部を消して，スキップレジスタを長さレジスタに置き換えることができる．スキップレジスタはTeXのグルーピング構造に従うので，グループ内でのスキップレジスタの変更はグループ外でのレジスタの値に影響を及ぼさない（`\global`コマンドを使えばグループを越えて影響を与える）．
`\showthe\skip[unm]`で，`hoge.log`にスキップレジスタの値を出力できる．

```LaTeX
\skip1=0.75\baselineskip plus 10pt minus 6pt
\skip2=1.5\skip1
\skip3=-\skip2
\skip4=0.66667\skip3
The skips are: \the\skip1; \the\skip2; \the\skip3; \the\skip4.\par
\skip5=6pt plus-4pt minus2pt
\advance\skip5 by \skip1
\skip6=\skip1
Skip5 = \the\skip5; skip6 = \the\skip6.\par
\dimen1=\skip1
\count1=\dimen1
\count4=\skip4
Dimen1 = \the\dimen1; count1 = \the\count1; count4 = \the\count4.\par
```

- `\unhbox<8-bit register number>`
`\box`と似たコマンドだが，`\unhbox`は最外層にグルーを設定しない．ボックスレジスタは`\hbox`を含むか，もしくは空のみ．水平モードでは，もしレジスタが空なら何も起こらないし，`\hbox`なら現在のリストに追加される．垂直モードなら新しい段落が開始され，`\indent`コマンドが実行され，`\everypar`内のトークンは新しい水平リストに加えられる．そして，`\hbox`の中身はそのリストに追加される．数式モードではレジスタは空でなければならない．`\unhbox`コマンドを使うと，`\box`同様，ボックスは空になる．
```LaTeX
\parindent=0pt
\setbox0=\hbox{Watch this}
\setbox1=\hbox{line closely.}
\setbox2=\hbox{\copy0\ \copy1}
\setbox3=\hbox spread 2em{\copy0\ \copy1}
\setbox4=\hbox spread 2em{\unhcopy0\ \unhcopy1}
\setbox5=\hbox{\copy4}
c2. \copy2\par
u2. \unhbox2\par
c3. \copy3\par
u3. \unhbox3\par
c4. \copy4\par
u4. \unhbox4\par
u5. \unhbox5\par
```
- `\vbox<box specification>{<vertical material>}`

  ```LaTeX
  \setbox0=\hbox{Here are }
  \setbox1=\hbox{two lines of text}
  \setbox2=\hbox{made by a vbox.}
  \setbox3=\vbox{\box1\box2}
  \hbox{\box0\box3}
  ```

- `\vskip<glue>`
  ```LaTeX
  \hsize=2in
    \def\tcenterline#1{\hbox to \hsize{\hfil #1\hfil}}
    \moveright1.5in\vbox to 1in
    {%
         \hrule
         \vskip 6pt plus 6pt minus 3pt
         \tcenterline{The Name of the Game}
         \vskip 6pt plus 6pt minus 3pt
         \tcenterline{is}
         \vskip 6pt plus 6pt minus 3pt
         \tcenterline{\it A Good Question}
         \vskip 6pt plus 6pt minus 3pt
         \hrule
    }
  ```







# カウンター・トークン・長さとか
### `\the<internal quantity>`
`\font`以外のパラメーター（整数，長さ，グルー）の値を出力する．`\the\font`の場合，現在のフォントの制御綴を返す．具体的な中身は，TeXBookのp.271-275参照．
```LaTeX
Here are some internal quantities: \tprim{inputlineno}; \tprim{spacefactor}\par
Here are some integer parameters: \tprim{widowpenalty}; \tprim{showboxdepth}\par
Here are some dimen parameters: \tprim{hsize}; \tprim{vsize}\par
Here are some glue parameters: \tprim{baselineskip}; \tprim{topskip}\par
Here are some muglue parameters: \tprim{thinmuskip}\par
Here are some internal quantities: \tprim{inputlineno}; count0 = \the\count0\par
```

### `\toks<8-bit register number>={<replacement text>}`
トークンレジスタには，`\toks0`から`\toks255`まで256個のレジスタが用意されている．TeXのグルーピングに従うので，（`\global`を使わない限り）グループ内でのトークンの変更はグループ外のレジスタに影響を与えない．
`\showthe\toksn`によって，logファイルに`\toksn`の中身を書き出すことができ，`\the\toksn`によって`\toksn`の中身を出力できる．
