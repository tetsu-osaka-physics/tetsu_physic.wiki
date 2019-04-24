TeXとLaTeXのコントロールシークエンスのリファレンス．メモ程度なので実用には堪えない．
# @
* `\@ifundefined`
```LaTeX
\def\@ifundefined#1{%
  \ifcsname#1\endcsname\@ifundefin@d@i\else\@ifundefin@d@ii\fi{#1}}
```

* `\@namedef#1`
```LaTeX
\def\@namedef#1{\expandafter\def\csname #1\endcsname}
```
文字列`#1`を`\def\#1`とする．#1は展開されるので，文字トークンを出力する制御綴も入れることが可能．

* `\@nameuse#1`
```LaTeX
\def\@nameuse#1{\csname #1\endcsname}
```
トークン`#1`を`\#1`なる制御綴とする．#1は展開されるので，文字トークンを出力する制御綴も入れることが可能．

* `\@newl@bael#1#2#3`
```LaTeX
\def\@newl@bel#1#2#3{{%
  \@ifundefined{#1@#2}%
    \relax
    {\gdef \@multiplelabels {%
       \@latex@warning@no@line{There were multiply-defined labels}}%
     \@latex@warning@no@line{Label `#2' multiply defined}}%
  \global\@namedef{#1@#2}{#3}}}
```

# A
# B
# C
* `\csname`

# D
# E
* `\endcsname`

# F
# G
* `\global`

# H
# I
# J
# K
# L
* `\label#1`
```LaTeX
\def\label#1{\@bsphack
  \protected@write\@auxout{}%
         {\string\newlabel{#1}{{\@currentlabel}{\thepage}}}%
  \@esphack}
```
`\lablel{<foo>}`とすれば，`hoge.aux`に保護付きで，`\newlabel{<foo>}{}{<ラベルとして出力するもの>}{<\label{foo}が存在するページ数>}}`を書き出す．

* `\long#1`
\long is one of the several error-catching mechanisms that Knuth built into TeX. Or rather, not using \long allows TeX to catch missing-brace errors where the argument of a macro would appear to span multiple paragraphs; that's where the "runaway argument" errors come from. So using \long by default means that you may use up TeX's memory before finding an error.
```LaTeX
```

# M
# N
* `\newlabel#1`
```LaTeX
\def\newlabel{\@newl@bel r}
```
`\newlabel{<foo>}{{<ref>}{<page>}}`は`\r@<foo>`を`\gdef\r@<foo>{{<ref>}{<page>}}`とする．
# O
# P
* `\par`

# Q
# R
* `\r@#1`
hoge.auxから<`\label`で指定するもの><ページ数>を抽出．


* `\ref#1`  
```LaTeX
\def\ref#1{\expandafter\@setref\csname r@#1\endcsname\@firstoftwo{#1}}
```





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
