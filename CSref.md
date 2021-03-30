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

1. [字句解析](#字句解析)
2. [定義](#定義)
3. [レジスタ](#レジスタ)
4. [条件分岐](#条件分岐)
5. [置換](#置換)
6. [ラベルと参照](#ラベルと参照)
7. [演算](#演算)

# 字句解析
## トークン
トークンとマクロ引数の違いに注意．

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
になる（[引用元](https://zrbabbler.hatenablog.com/entry/20120311/1331438078)）．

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
として，以下のマクロの展開を考える．
```LaTeX
\A\B\C % -> \B is \C -> \BB\BB is \C -> foofoo is \C -> foofoo is bar

\expandafter\A\B\C % -> \A\BB\BB\C -> \BB is \BB\C -> foo is \BB\C -> foof is foo\C -> foo is foobar

\expandafter\expandafter\A\B\C % -> \expandafter\B is \C -> \B is \C -> \BB\BB is \C -> foo\BB is \C -> foofoo is \C -> foofoo is bar

\expandafter\expandafter\expandafter\A\B\C % -> \expandafter\A\BB\BB\C -> \Afoo\BB\C -> f is oofoobar

\def\hoge{\B\C}
\A\hoge % -> error
\expandafter\A\hoge % -> \A\B\C -> foofoo is bar

\edef\hoge{\B\C} % -> \def\hoge{foofoobar}
\A\hoge % -> error
\expandafter\A\hoge % -> \Afoofoobar -> f is oofoobar

\edef\hoge{\noexpand\B\C} % -> \def\hoge{\Bbar}
\A\hoge % -> error
\expandafter\A\hoge % -> \A\Bbar -> \B is bar -> \BB\BB is bar -> foofoo is bar

\def\twice#1{#1#1}
\twice\twice hoge % -> error
\expandafter\twice\twice{ho}ge % -> \twicehohoge -> hhohoge
\expandafter\twice\twice{{ho}}ge % -> \twice{ho}hoge -> hohohoge
```

## リラックス
`\relax`．[これ](http://0-chromosome.hatenablog.jp/entry/2015/12/02/000000)とか[これ](https://zrbabbler.hatenablog.com/entry/20151208/1449522194)参照．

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

コマンドの中で引数を持ったマクロを定義する場合は`##`みたいにする．
例えば`\hoge{A}`としたとき，`\foo{B}`が`B is A`となるように定義したい：
```LaTeX
\newcommand\hoge[1]{\def\foo##1{##1 is #1}}
```
`\hoge{A}`は展開の結果，`\def\foo##1{##1 is A}`になる．
`\foo{B}`は展開の結果，`B is A`になる．

**注意**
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

# レジスタ（カウンタ・トークン・長さ）
TeXレジスタの話は[これ](https://texwiki.texjp.org/?TeX%E5%85%A5%E9%96%80%2F%E3%83%9E%E3%82%AF%E3%83%AD%E3%81%AE%E4%BD%9C%E6%88%90#i41b7d06)を参照．
カウンタは[これ](http://www.yamamo10.jp/yamamoto/comp/latex/make_doc/macro/index.php#COUNTER)が分かりやすい．

## マクロ解説
### `settowidth`
```LaTeX
\DeclareRobustCommand\settowidth {\@settodim\wd}
```
長さ`\dim`の長さを文字列`<str>`の長さに揃えるには
```LaTeX
\settowidth\dim{<str>}
```

# 条件分岐
既存の条件は[これ](https://texwiki.texjp.org/?TeX%E5%85%A5%E9%96%80%2F%E3%83%9E%E3%82%AF%E3%83%AD%E3%81%AE%E4%BD%9C%E6%88%90#u303eedc)．
自分で新しく条件を作る場合は[これ](https://beiznotes.org/latex-if/)．

<!-- `\if`と`\ifx`の挙動（展開の話） -->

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

\hoge[foo]{fuga} % -> foo is fuga
\hoge{fuga} % -> hoge is fuga
```

### `\@ifstar`
```LaTeX
\def\@ifstar#1{\@ifnextchar *{\@firstoftwo{#1}}}
```
`*`付きのマクロを作る時に使用．次の文字が`*`なら１つ目，そうでなければ２つ目．
```LaTeX
\newcommand\hoge{\@ifstar{\foo}{\bar}}
\newcommand\foo[2]{#1 is #2.}
\newcommand\bar[2]{#1 isn't #2.}
\hoge{physics}{difficult} % -> \bar{physics}{difficult} -> physics isn't difficult.
\hoge* % -> \foo{physics}{difficult} -> physics is difficult.
```

# 置換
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

# ラベルと参照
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

# 演算
- 割り算の商を返す：
  ```LaTeX
  \the\numexpr32/5\relax
  ```
  （pgfでfloor関数使うのもアリ）
