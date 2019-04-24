TeXとLaTeXのコントロールシークエンスのリファレンス．メモ程度なので実用には堪えない．
# @
* `\@bsphack`

* `\@esphack`

* `\@ifundefined<tokens>`
```LaTeX
\def\@ifundefined#1{%
  \ifcsname#1\endcsname\@ifundefin@d@i\else\@ifundefin@d@ii\fi{#1}}
```

* `\@namedef<tokens>`
```LaTeX
\def\@namedef#1{\expandafter\def\csname #1\endcsname}
```
文字列`#1`を`\def\#1`とする．#1は展開されるので，文字トークンを出力する制御綴トークンも入れることが可能．

* `\@nameuse<tokens>`
```LaTeX
\def\@nameuse#1{\csname #1\endcsname}
```
トークン`#1`を`\#1`なる制御綴とする．#1は展開されるので，文字トークンを出力する制御綴トークンも入れることが可能．

* `\@newl@bael<tokens><tokens><tokens>`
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

# A
# B
# C
* `\csname`   
`\endcsname`との間に囲まれたトークンを制御綴にする．展開して文字トークンとなる制御綴も入れることができる．ただし，展開の結果がTeXのプリミティブだとエラーになる．もし新しく作られた制御綴が未定義なら，`\relax`のように定義される．

# D
# E
* `\endcsname`    
`\csname`との間に囲まれたトークンを制御綴にする．展開して文字トークンとなる制御綴も入れることができる．ただし，展開の結果がTeXのプリミティブだとエラーになる．もし新しく作られた制御綴が未定義なら，`\relax`のように定義される．

# F
# G
* `\gedf<control sequence><parameter text>{<replacement text>}`
```LaTeX
\global\def
```
* `\global<assignment>`   
`<assignment>`はマクロアサインメントでも，非マクロアサインメントでも可能．全てのグループ（`{`と`}`もしくは，`\bgroup`と`\egroup`で囲まれたもの）に対し，アサインメントが適用される．

# H
# I
# J
# K
# L
* `\label<tokens>`
```LaTeX
\def\label#1{\@bsphack
  \protected@write\@auxout{}%
         {\string\newlabel{#1}{{\@currentlabel}{\thepage}}}%
  \@esphack}
```
`\lablel{<foo>}`とすれば，`hoge.aux`に保護付きで，`\newlabel{<foo>}{{<currentlabel>}{<thepage>}}`を書き出す．

* `\long<macro-definition assignment>`    
`\long`を使えば，マクロの引数に`\par`を含むことができる．`\global`や`\outer`とどの順使っても良い．
もし，`\ifx`によって比較されるトークンがマクロなら，`\long`を含めて，二つのマクロが同一かどうか判断される．

# M
# N
* `\newlabel`
```LaTeX
\def\newlabel{\@newl@bel r}
```
`\label{<foo>}`は，`hoge.aux`上で`\@newl@bel r{<foo>}{{<currentlabel>}{<thepage>}}`となる．


# O
* `\outer<macro-definition assignment>`   
もし，マクロの前に`\outer`がつけられれば，別マクロの引数としての使用（など）が禁止される．`\global`や`\outer`とどの順使っても良い．
eg:
```LaTeX
\def\macro#1{#1 is true.}
\outer\def\outerMacro#1{'#1 is arugument'}
\def\Macro#1{'#1 is arugument'}
```
とすれば，`\macro{\outerMacro{hoge}}`はエラー，`\macro{\Macro{hoge}}`はエラー出ない．
もし，`\ifx`によって比較されるトークンがマクロなら，`\outer`を含めて，二つのマクロが同一かどうか判断される．


# P
* `\par`    
改行．

# Q
# R
* `\r@<foo>`
```
\global\def\r@<foo>{{<currentlabel>}{<thepage>}}
```
`\label<foo>`毎に定義される．`hoge.aux`から`{<currentlabel>}{<thepage>}`を抽出する．

* `\ref<tokens>`  
```LaTeX
\def\ref#1{\expandafter\@setref\csname r@#1\endcsname\@firstoftwo{#1}}
```
`\r@#1`つまり`{<currentlabel>}{<thepage>}`から，`<currentlabel>`を取り出す．

# S
# T
# U
# V
# W
# X
# Y
# Z
# Others
* `texdef`
コマンドラインから，
```
texdef -t tex -s <control sequence>
```
で`\<control sequence>`を調べることができる．
