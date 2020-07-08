TeXとLaTeXのコントロールシークエンスのメモ．開発の際に役立つかもね．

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

# @
## @A
## @B
## @C
- `\@car`
  ```LaTeX
  \def\@car#1#2\@nil{#1}
  ```
  `\@car abc\@nil`は`a`になる．

- `\@car`
  ```LaTeX
  \def\@cdr#1#2\@nil{#2}
  ```
  `\@car abc\@nil`は`bc`になる．

## @D
## @E
## @F  
- `\@firstoftwo`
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
  トークンとグルーピングの話は[これ](https://zrbabbler.hatenablog.com/entry/20120311/1331438078)とか．

## @G
-  `@gobble`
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

## @H
## @I
- `\@ifundefin@d@i`
  ```LaTeX
  \long\def\@ifundefin@d@i#1\fi#2{\fi
    \expandafter\ifx\csname #2\endcsname\relax
      \@ifundefin@d@ii
    \fi
    \@secondoftwo}
  ```

- `\@ifundefin@d@ii`
  ```LaTeX
  \long\def\@ifundefin@d@ii\fi#1#2#3{\fi #2}
  ```

- `\@ifundefined<tokens>`
  ```LaTeX
  \def\@ifundefined#1{%
    \ifcsname#1\endcsname\@ifundefin@d@i\else\@ifundefin@d@ii\fi{#1}}
  ```
  `\@ifundefined{hoge}{fuga}{foo}`みたいにすれば，`\hoge`が定義されていなければ`fuga`に，定義されていれば`foo`になる．

## @J
## @K
## @L
## @M
## @N
- `\@namedef<tokens>`
  ```LaTeX
  \def\@namedef#1{\expandafter\def\csname #1\endcsname}
  ```
  文字列`#1`を`\def\#1`とする．#1は展開されるので，文字トークンを出力する制御綴トークンも入れることが可能．

- `\@nameuse<tokens>`
  ```LaTeX
  \def\@nameuse#1{\csname #1\endcsname}
  ```
  トークン`#1`を`\#1`なる制御綴とする．#1は展開されるので，文字トークンを出力する制御綴トークンも入れることが可能．

- `\@newl@bael<tokens><tokens><tokens>`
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

## @O
## @P
## @Q
## @R
## @S
- `\@secondoftwo`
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

## @T
## @U
## @V
## @W
## @X
## @Y
## @Z

# A
# B
- `\box<8-bit register number>`
  TeXには，`\box0`から`\box255`までの256個のボックスレジスタが存在する．`\box`は，ボックスの中身を現在のリストに加え，ボックスを空にする．
  ボックスの中の最外層のグルーを取り除く`\unhbox`, `\unvbox`の方が望ましいかも．現在のリストのもうひとつのアイテムとボックスの中身を一致させることができる．
  `\copy`は`\box`と似ているが，`\copy`はボックスを空にしない．LaTeXでは`\newbox`によって，新しいボックスレジスタを割り当てるできる（この方がobsoleteでなく良い）．
  `\insert`系のコマンドはボックスの用途を戻す．また，`\box255\mkindexA{box255}`は，`\output`ルーチンによって使われる現在のページのこと．

  ```LaTeX
  \setbox0=\hbox{AB Hello, World.}
  \box0\par
  \setbox1=\hbox{You were in a box, but now you are not!}
  \box1\box0
  ```
  `\box0`を使ったので，0番目のボックスレジスタは空になっている．よって，`\box1\box0`では`\box1`のみ表示される．

# C
- `\copy<8-bit register number>`
  現在のリストに，ボックスレジスターのコピーを加える．`\box`と似ているが，`\copy`はレジスタの中身を変えない．

  eg:
  ```LaTeX
  \setbox0=\hbox{AB Hello, World.}
  \copy0\par
  \setbox1=\hbox{Are you still in a box?}
  \copy1\copy0
  ```
  `\copy0`で0番目のボックスレジスタは空にならないので，`\copy1\copy0`では`\copy1`, `\copy0`両方とも表示される．

- `\csname`
  `\endcsname`との間に囲まれたトークンを制御綴にする．展開して文字トークンとなる制御綴も入れることができる．ただし，展開の結果がTeXのプリミティブだとエラーになる．
  もし新しく作られた制御綴が未定義なら，`\relax`のように定義される．（`\nameuse`と同じ）

# D
# E
# F
# G
- `\gdef<control sequence><parameter text>{<replacement text>}`
  ```LaTeX
  \global\def
  ```

- `\global<assignment>`
  `<assignment>`はマクロアサインメントでも，非マクロアサインメントでも可能．全てのグループ（`{`と`}`もしくは，`\bgroup`と`\egroup`で囲まれたもの）に対し，アサインメントが適用される．
  ```LaTeX
  {\def\A{hoge}\A} -> hoge
  {\def\A{hoge}}\A -> erorr
  {\global\def\A{hoge}}\A -> hoge
  ```

# H
- `\hbox<box specification>{<horizontal material>}`
  `\hbox`の高さは，中にあるボックスの高さと同じになる．水平モードで使えば段落に，垂直モードで使えば現在のページに追加される．２行にまたがることは出来ない．
    - `\hbox {material}`：特に何もない．ただ行を跨ぐことができなくなる．
    - `\hbox to <dimen> {material}`：ボックスを`<dimen>`の長さに設定する．
    - `\hbox spread <dimen> {meterila}`：ボックスの長さを，自然な長さより`<dimen>`の分だけ長くする

  eg:
  ```LaTeX
  This is \hbox{an interrupted} line.\par
  This is \hbox spread 1em{also an interrupted} line.\par
  \hbox to 3in{\vrule\hfil This is a centered line.\hfil\vrule}\par
  ```

- `\hfil`
  ```LaTeX
  \hskip 0pt plus 1fil
  ```
  無限に伸びることが可能なグルー．

- `\hfill`
  ```LaTeX
  \hskip 0pt plus 1fill
  ```
  無限に延びることが可能なグルー．`\hfill`は`\hfil`に「勝つ」．

- `\hskip<glue>`
  水平・数式モードで，グルーを挿入する．`\hfil`と`\hfill`を作るために，filとfillと併用する．数式グルーとは併用できない．垂直モードで使われると，新規の段落が追加される．

  グルーの３つの長さ`<dimen1>`, `<dimen2>`, `<dimen3>`に対し，`<dimen1>`の分だけスキップする．スキップは`<dimen2>`の分だけ伸長可能，`<dimen3>`の分だけ短縮可能．`<dimen2>`に正の値を設定しても`<dimen3>`に負の値を設定しても良い．省略した場合は0になる．

  eg:
  ```LaTeX
  Here is a line of text\par
  \hskip0.25in Here is a second line of text.\par
  \kern0.25in Here is a third line of text.\par
  \noindent\kern0.25in Here is a final line of text.\par
  ```

# I
- `\ifmmode`
  数式モードならtrue．align環境スタート時点では`\ifmmode`がfalseなので，`\relax\ifmmode`とする必要がある．

- `\ignorespaces<optional spaces>`

  後続の空白トークンを無視する．展開不可能な空白以外のトークンが現れるまでトークンを展開し続ける．

  eg:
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

# J
# K
- `\kern<dimen>`

  現在のリストに特定長のカーニングを追加する．水平モードなら水平の空白，垂直モードなら垂直の空白を追加する．ある意味，伸縮不可なグルーと同じ．kernの直後にグルーがない限り，改行しない．ハイフネーションアルゴリズム（文末で単語をハイフンで分けて改行するやつ）は暗示的なカーニング（フォントに含まれた情報に基づいてTeXが挿入するもの等）と明示的なカーニング（`\kern`で追加したもの）を分類する．

  eg:
  ```LaTeX
  A kern may be used \kern0.25in anywhere.\par
  \kern0.25in However, the results may be unexpected if the mode is wrong.\par
  \noindent\kern0.25in See what I mean?
  ```

# L
- `\label<tokens>`
  ```LaTeX
  \def\label#1{\@bsphack
    \protected@write\@auxout{}%
           {\string\newlabel{#1}{{\@currentlabel}{\thepage}}}%
    \@esphack}
  ```
  `\lablel{<foo>}`とすれば，`hoge.aux`に保護付きで，`\newlabel{<foo>}{{<currentlabel>}{<thepage>}}`を書き出す．
  その他のコマンドは空白とかの処理．

- `\lastskip`
  現在のリストの最後のアイテムがグルーなら，`\lastskip`はグルーの値になる．それ以外の場合は0.0ptになる．
  グルー自体は，`\lastskip`によって取り除かれることはない（`\unskip`コマンドを使うとそうなる）．
  `\if`によってグルーの長さを比較することは出来ない．

  eg:
  ```LaTeX
  \def\skipbreakup
  {%
       \skip0=\lastskip
       \ifdim\skip0=0pt
            WHOOPS: lastskip is: \the\skip0
       \else
            lastskip is: \the\skip0
       \fi
  }
  \def\mkbox#1%
  {%
       \setbox0=\vbox{\kern 6pt\hbox{Hello}\vskip #1}%
       \setbox1=\vbox{\unvcopy0\skipbreakup}%
       \box1
  }
  \mkbox{4pt plus 3pt minus 2pt}
  \mkbox{0pt plus 3pt minus 2pt}
  ```

- `\leavevmode`
  ```LaTeX
  \def\leavevmode{\unhbox\voidb@x}
  ```

- `\long<macro-definition assignment>`
  `\long`を使えば，マクロの引数に`\par`を含むことができる．`\global`や`\outer`との併用も可能（順序は関係ない）．
  もし，`\ifx`によって比較されるトークンがマクロなら，`\long`を含めて，二つのマクロが同一かどうか判断される．

# M
- `\mathchar<15-bit number>`
  必要な数式フォントとフォントファミリーが設定されれば，`\mathchar`によって，数式コード（mathcode）に制御綴と数式文字への参照を割り当てることができる．
  15ビットの数は16進法（４桁）とする．１番目の位は文字のクラスを0から7で指定，２番目の位は文字のファミリーを指定，そして最後の２つの位はファミリーナンバーが２桁のファミリーでの文字の場所を指定する．`\mathchar"`の`"`で16進法を宣言する．
  ```LaTeX
  $\mathchar"7046\mathchar"0016\mathchar"2026$
  ```

- `\mathchardef<control sequence>=<15-bit number>`
  ```LaTeX
  \def \cs{\mathchar<15-bit number>}
  ```
  `\mathchardef`で定義された制御綴に`\the`をつければ，10進数で`<number>`を返す．`\meaning<control sequence>`の場合も10進法で返す．

  eg:
  ```LaTeX
  \mathcode`\'= "8000 % Force ' (right quote) to be active in math mode.
  {\catcode`\'=\active \gdef'{^\bgroup\primeA}}% Global change to Plain Tex.
  \def\primeA{\prime\futurelet\next\primeB}
  \mathchardef\prime="0230 % Page 431 of The TeXBook shows a prime in position
  \def\primeB%               "30 of font 2.
  {%
  \ifx'\next
    \let\nxt=\primeC
    \else
    \ifx^\next
      \let\nxt=\primeD
      \else
      \let\nxt=\egroup
    \fi
  \fi
  \nxt
  }
  `'
  \def\primeC#1{\primeA}
  \def\primeD#1#2{#2\egroup}
  If $f(x) = 2x^3-4x^2+5x-6$, $f'(x)=6x^2-8x+5$, $f''(x)=12x-8$, $f'''(x)=12$,
  and $f''''(x) = f^{(4)}(x) = 0$.\par
  Also, $x'\cdot x' = x'^2$. But what is $x'^{y^2}$?\par
  Compare f'(x) with $f'(x)$.\par
  {\catcode`\'=\active \gdef'{^\bgroup\prim@s}}%reset Plain TeX value.
  ```

# N
- `\newlabel`
  ```LaTeX
  \def\newlabel{\@newl@bel r}
  ```
  `\label{<foo>}`は，`hoge.aux`上で`\@newl@bel r{<foo>}{{<currentlabel>}{<thepage>}}`となる．

# O
- `\outer<macro-definition assignment>`
  もし，マクロの前に`\outer`がつけられれば，別マクロの引数としての使用（など）が禁止される．

  eg:
  ```LaTeX
  \def\macro#1{#1 is true.}
  \outer\def\outerMacro#1{'#1 is arugument'}
  \def\Macro#1{'#1 is arugument'}
  ```
  とすれば，`\macro{\outerMacro{hoge}}`はエラー，`\macro{\Macro{hoge}}`はエラー出ない．
  もし，`\ifx`によって比較されるトークンがマクロなら，`\outer`を含めて，二つのマクロが同一かどうか判断される．

# P
- '\parbox'
  ```LaTeX
  \DeclareRobustCommand\parbox{%
    \@ifnextchar[%]
      \@iparbox
      {\@iiiparbox c\relax[s]}}%
  ```
  昔はインデント作る為にクソほど使っていたが，最近は全く使わない（`enumerate`環境万歳）．

- `\penalty<number>`
  現在のリストにペナルティアイテムを追加する．垂直モードでは，TeXはアイテムが追加された後にページビルダーを実行する．ペナルティは，水平リストで改行が起こる場所５個のうちの１つでと垂直リストで改ページが起こる３個のうちの１つ．どちらの場合でも，TeXがペナルティを自動で追加するし，ユーザーが`\penalty`コマンドで意図的に追加することもできる．もし`<number>`が10000(`\@M`)以上なら，絶対に改行もしくは改ページしない．もし`<number>`が-10000以下なら，常に改行もしくは改ページする．その他のペナルティ値は，水平モードでの行のデメリット，垂直モードでのページのコストによって計算される．`\break`コマンドは`\penalty-10000`で強制改行・改ページを行い，`\nobreak`コマンドは`penalty10000`で改行・改ページを禁止する．水平モードであれば，`\vadjust`コマンドによって垂直リストを囲む時にペナルティを発生させることができる．

  eg:
  ```LaTeX
  \setbox1=\vbox{\hsize=2.25in 1. Hello World. How are you?}
      \setbox2=\vbox{\hsize=2.25in 2. Hello World. How\penalty-10000\ are you?}
      \hbox to 4.75in{\box1\hfil\box2}
  ```

# Q
# R
- `\r@<foo>`
  ```
  \global\def\r@<foo>{{<currentlabel>}{<thepage>}}
  ```
  `\label<foo>`毎に定義される．`hoge.aux`から`{<currentlabel>}{<thepage>}`を抽出する．

- `\ref<tokens>`  
  ```LaTeX
  \def\ref#1{\expandafter\@setref\csname r@#1\endcsname\@firstoftwo{#1}}
  ```
  `\r@#1`つまり`{<currentlabel>}{<thepage>}`から，`<currentlabel>`を取り出す．

# S
- `\setbox<8-bit register number>=<hbox or vbox>`
  THE \setbox command puts material in a box register (\box0 to \box255). Box registers are local to a group.
  A box register is either void or it contains an \hbox, \vbox, or \vtop. Once material is placed in a box, it may be typeset or moved by \box, \copy, \vsplit, or one of the unbox commands [120].

  ```LaTeX
  \setbox0=\hbox{Box 0, level 1.}
  \setbox1=\hbox{Box 1, level 1.}
  \bgroup
      \setbox0=\hbox{Box 0, level 2.}
      \setbox1=\hbox{Box 1, level 2.}
      \bgroup
          \setbox0=\hbox{Box 0, level 3.}
          \global\setbox1=\hbox{Box 1, level 3, global.}
          \bgroup
              \setbox0=\hbox{Box 0, level 4.}
              \setbox1=\hbox{Box 1, level 4.}
              \unhbox0\quad\unhbox1\par
          \egroup
          \unhbox0\quad\unhbox1\par%\box1 is now empty in all levels!
      \egroup
      \unhbox0\quad\unhbox1\par
  \egroup
  \unhbox0\quad\unhbox1\par
  ```

- `\setlength`
  ```LaTeX
  \def\setlength#1#2{#1 #2\relax}
  ```

- `\skip<8-bit register number>=<glue>`
  TeXには`\skip0`から`\skip255`の256個のスキップレジスタがある．それぞれにグルーが設定されている．`\advance`, `\multiply`, `\divide`での算術演算が可能．
  TeXはグルーの伸縮部を消して，スキップレジスタを長さレジスタに置き換えることができる．スキップレジスタはTeXのグルーピング構造に従うので，グループ内でのスキップレジスタの変更はグループ外でのレジスタの値に影響を及ぼさない（`\global`コマンドを使えばグループを越えて影響を与える）．
  `\showthe\skip[unm]`で，`hoge.log`にスキップレジスタの値を出力できる．一時的に，`\skip255`に格納できる．

  eg:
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

- `\spacefactor=<number>`
  （`\spaceskip`，`\xspaceskip`が非零でない限り，普通は）言葉間のグルー(interword glue)は`\spacefactor`で調節する．
  全ての文字には0から32767の整数値のファクターコードが割り当てられている．大文字のAからZは999でそれ以外の文字は1000がデフォルト．
  ピリオド，感嘆符，疑問符の後ろでは3000；コロンの後ろで2000；セミコロンの後ろで1500；コンマの後ろで1250，右括弧，終わりの１重・２重引用符で0．
  新しく定義したスペースファクターコードgについて，gが0の場合はfの値は変化しない，f<1000<gならfは1000になり，それ以外の場合はfはgに設定される．
  各フォントは４つの`<dimen>`パラメーター（`\fontdimen`参照）：`normal space`, `normal stretch`, `normal shrink`, `extra space`がある．
  もし，fが1000なら，言葉間のグルーは`normal space`になる（例えばComputer Modern Roman 10 ptで3.3333 pt）．それ以外の場合は，`normal stretch`がf/1000倍になり，`normal shrink`が1000/f倍される（先程の例では1.66666 ptと1.11111 pt）．そして，fが2000より大きければ`extra space`が`normal space`に追加される（先程の例では1.11111 pt）．
  `\spacefactor`は段落モードかLRモードでのみ使える．`\the\spacefactor`で表示できる．

  eg: . と, のspacefactorを10倍にする
  ```LaTeX
  \gdef\tstory{There are cries, sobs, confusion among the people, and
  at that moment the cardinal himself, the Grand Inquisitor, passes by the
  cathedral. He is an old man, almost ninety, tall and erect, with a
  withered face and sunken eyes, in which there is still a gleam of light.
  He is not dressed in his brilliant cardinal's robes, as he was the day
  before, when he was burning the enemies of the Roman Church~\char144
  \kern2em\hfill Fyodor Dostoyevsky, {\it The Brothers Karamazov}}
  {
  \hsize=2.5in
  \hbox{\box0\kern0.25in\box1}
  {\sfcode`\.30000\sfcode`\?3000\sfcode`\!3000%
  \sfcode`\:2000\sfcode`\;1500\sfcode`\,12500
  \tstory\par}
  }
  ```

# T
- `\the<internal quantity>`
  `\font`以外のパラメーター（整数，長さ，グルー）の値を出力する．`\the\font`の場合，現在のフォントの制御綴を返す．具体的な中身は，TeXBookのp.271-275参照．

  eg:
  ```LaTeX
  Here are some internal quantities: \tprim{inputlineno}; \tprim{spacefactor}\par
  Here are some integer parameters: \tprim{widowpenalty}; \tprim{showboxdepth}\par
  Here are some dimen parameters: \tprim{hsize}; \tprim{vsize}\par
  Here are some glue parameters: \tprim{baselineskip}; \tprim{topskip}\par
  Here are some muglue parameters: \tprim{thinmuskip}\par
  Here are some internal quantities: \tprim{inputlineno}; count0 = \the\count0\par
  ```

- `\toks<8-bit register number>={<replacement text>}`
  トークンレジスタには，`\toks0`から`\toks255`まで256個のレジスタが用意されている．TeXのグルーピングに従うので，（`\global`を使わない限り）グループ内でのトークンの変更はグループ外のレジスタに影響を与えない．
  `\showthe\toksn`によって，logファイルに`\toksn`の中身を書き出すことができ，`\the\toksn`によって`\toksn`の中身を出力できる．

# U
- `\unhbox<8-bit register number>`
  `\box`と似たコマンドだが，`\unhbox`は最外層にグルーを設定しない．ボックスレジスタは`\hbox`を含むか，もしくは空のみ．水平モードでは，もしレジスタが空なら何も起こらないし，`\hbox`なら現在のリストに追加される．垂直モードなら新しい段落が開始され，`\indent`コマンドが実行され，`\everypar`内のトークンは新しい水平リストに加えられる．そして，`\hbox`の中身はそのリストに追加される．数式モードではレジスタは空でなければならない．`\unhbox`コマンドを使うと，`\box`同様，ボックスは空になる．

  eg:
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

# V
- `\vbox<box specification>{<vertical material>}`
  THERE are three forms of \vbox: '\vbox {material}', '\vbox to <dimen> {material}', and '\vbox spread <dimen> {material}' [80]. The material inside a vbox is actually a vertical list make up of boxes, kerns, glue, and other dimensionless items (e.g., marks, penalties, and whatsits\mkindex{whatsit}). The depth of the vbox is zero, unless the last item on the vertical list is a box. If that box has depth d, then the depth of the vbox is min(d,\boxmaxdepth). The natural height h of a vbox is the sum of the heights and depths of all the boxes in the vertical list plus the sum of all the kern items in the list plus the sum of the rigid component of all glue items in the list minus d. For a \vbox without a to or spread component, the height of the box is just h. But, for a to vbox the height is the <dimen>, and for a spread vbox the height is h plus the <dimen>. The last two cases result in overfull or underfull boxes unless the glue in the box can shrink or expand to the actual height of the box. Only the boxes in the vertical list enter into the calculation of the width of a vbox. For each box in the list, which ends to the right of the vbox reference point, compute the distance from the reference point to the box's end. Take into account all \moveright and \moveleft commands that apply to the box. The width of the vbox is the maximum of the distances just computed (assuming the list contains at least one box meeting the restrictions) or it is zero [80-81]. Vboxes tend to have large heights and small depths in contrast to vtops which tend to have small heights and large depths [82]. A \vbox is indecomposable. TeX will not split it between two pages [93].

  ```LaTeX
  \setbox0=\hbox{Here are }
  \setbox1=\hbox{two lines of text}
  \setbox2=\hbox{made by a vbox.}
  \setbox3=\vbox{\box1\box2}
  \hbox{\box0\box3}
  ```

- `\voidb@x`
  ```LaTeX
  \newbox\voidb@x % permanently void box register
  ```

- `\vskip<glue>`
  THIS command inserts glue in vertical mode. It is used with fil and fill to make \vfil and \vfill. Although filll exists, \vfilll is not a primitive [72]. If \vskip appears in unrestricted horizontal mode, the current paragraph ends. It is not allowed in restricted horizontal mode [286].

  eg:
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

# W
# X
# Y
# Z

# Others．
- `glue`    
  グルーは，TeX上の文字（ボックス）の間に作る，伸縮可能な空白こと．グルーは，
  `<fixed part> plus <stretchable part> minus <shrinkable part>`で構成される．
  もし，ボックスの中にいくつかの伸縮可能なグルーがあれば，それぞれが均等に伸びる．もし，全てのグルーを伸ばしてもボックスの長さに足らなければ，"Underfull box"エラーがでる．

- TeXのモードとボックス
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
