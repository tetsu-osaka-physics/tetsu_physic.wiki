TeXとLaTeXのコントロールシークエンスのリファレンス．メモ程度なので実用には堪えない．
# @
* `\@bsphack`
```LaTeX
\newdimen\@savsk
\newcount\@savsf
\def\@bsphack{%
  \relax
  \ifhmode
    \@savsk\lastskip
    \@savsf\spacefactor
  \fi}
```
水平モードなら，`\lastskip`を長さレジスタ`\@savsk`に，`\spacefactor`を`\@savsf`に保存．

* `\@esphack`
```LaTeX
\def\@esphack{%
  \relax
  \ifhmode
    \spacefactor\@savsf
    \ifdim\@savsk>\z@
      \ifdim\lastskip=\z@
        \nobreak \hskip\z@skip
      \fi
      \ignorespaces
    \fi
  \else
    \ifvmode
      \if@nobreak\nobreak\else\if@noskipsec\nobreak\fi\fi
    \fi
  \fi}%
```

* `\@ifundefined<tokens>`
```LaTeX
\def\@ifundefined#1{%
  \ifcsname#1\endcsname\@ifundefin@d@i\else\@ifundefin@d@ii\fi{#1}}
```

* `\@iiiparbox`
```LaTeX
\long\def\@iiiparbox#1#2[#3]#4#5{%
  \leavevmode
  \@pboxswfalse
  \setlength\@tempdima{#4}%
  \@begin@tempboxa\vbox{\hsize\@tempdima\@parboxrestore#5\@@par}%
    \ifx\relax#2\else
      \setlength\@tempdimb{#2}%
      \edef\@parboxto{to\the\@tempdimb}%
    \fi
    \if#1b\vbox
    \else\if #1t\vtop
    \else\ifmmode\vcenter
    \else\@pboxswtrue $\vcenter
    \fi\fi\fi
    \@parboxto{\let\hss\vss\let\unhbox\unvbox
       \csname bm@#3\endcsname}%
    \if@pboxsw \m@th$\fi
  \@end@tempboxa}
```

* `\@iiparbox`
```LaTeX
\def\@iiparbox#1[#2]{%
  \@ifnextchar[%]
  {\@iiiparbox{#1}{#2}}%
  {\@iiiparbox{#1}{#2}[#1]}}
  ```

* `\@iparbox`
```LaTeX
\def\@iparbox[#1]{%
  \@ifnextchar[%]
    {\@iiparbox{#1}}%
    {\@iiiparbox{#1}\relax[s]}}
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
* `\hbox<box specification>{<horizontal material>}`
`\hbox`の高さは，中にある箱の高さと同じになる．水平モードで使えば段落に，垂直モードで使えば現在のページに追加される．２行にまたがることは出来ない．
  * `\hbox {material}`：特に何もない．ただ行を跨ぐことができなくなる．
  * `\hbox to <dimen> {material}`：箱を`<dimen>`の長さに設定する．
  * `\hbox spread <dimen> {meterila}`：箱の長さを，自然な長さより`<dimen>`の分だけ長くする    

  eg:
```LaTeX
This is \hbox{an interrupted} line.\par
This is \hbox spread 1em{also an interrupted} line.\par
\hbox to 3in{\vrule\hfil This is a centered line.\hfil\vrule}\par
```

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

* `\lastskip`
IF the last item on the current list is glue or muglue, \lastskip is the amount of that glue; otherwise \lastskip is 0.0pt. The glue item itself is not removed from the list by \lastskip [214]. The \unskip command does that [280]. Unfortunately, there is not an 'if...' test which compares two glue values. That makes it difficult to breakup boxes containing glue with stretchable or shrinkable compontents [nr].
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

* `\leavevmode`
```LaTeX
\def\leavevmode{\unhbox\voidb@x}
```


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

* '\parbox'
```LaTeX
\DeclareRobustCommand\parbox{%
  \@ifnextchar[%]
    \@iparbox
    {\@iiiparbox c\relax[s]}}%
```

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
* `\spacefactor=<number>`
THERE are two ways to control interword spacing. The normal way uses \spacefactor; the alternate way uses \spaceskip and \xspaceskip. The normal way is used unless \spaceskip and/or \xspaceskip is nonzero. Each of the 256 characters in a font has a space factor code which is an integer from 0 to 32767. Initially, the uppercase letters `A' to `Z' are assigned 999 and all other characters are assigned 1000. TeX maintains \spacefactor, but its value f may be changed at any time. At the start of a new horizontal list it is set to 1000. Each time a character with a space factor code g is added to the current list, f is set to g unless: a) g is zero (f is not changed); or b) f < 1000 < g (f is set to 1000). Each font has a number of special <dimen> parameters (see \fontdimen). Four of them are used to determine interword glue: normal space, normal stretch, normal shrink, and extra space. When f is 1000, the interword glue is glue consisting of the three normal dimensions. Otherwise, the stretch component is multiplied by f/1000 and the shrink component is multiplied by 1000/f. Finally, if f >= 2000, the extra space dimension is added to the normal space component of the interword glue [76].
eg:
```LaTeX
{\sfcode`\.3000\sfcode`\?3000\sfcode`\!3000%
\sfcode`\:2000\sfcode`\;1500\sfcode`\,1250
\tstory\par}% The \adjdemerits reference page holds the definition of \tstory
\vskip6pt
{\frenchspacing
\tstory\par}% This book uses \frenchspacing.
```


# T
# U
* `\unhbox<8-bit register number>`
THIS command is similar to \box except it unsets glue at the box's outermost level [120]. Also, the box register must either contain an \hbox or be empty [285]. In horizontal mode nothing happens if the register is empty, and the horizontal list in the register is added without change to the current list if it is not [285]. In vertical mode a new paragraph is begun; the \indent command is performed; the tokens in \everypar are added to the new horizontal list; and the contents of the \hbox are added to that list [283]. In math mode the register must be empty [293]. After an \unhbox command the box register is empty [285].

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

* `glue`    
glueは，TeX上の文字（箱）の間に作る，伸縮可能な空白こと．glueは，
`<fixed part> plus <stretchable part> minus <shrinkable part>`で構成される．
もし，箱の中にいくつかの伸縮可能なglueがあれば，それぞれが均等に伸びる．もし，全てのglueを伸ばしても箱の長さに足らなければ，"Underfull box"エラーがでる．    
`\hfil`は`\hskip 0pt plus 1fil`と同じ．`\hfill`は`\hskip 0pt plus 1fill`と同じ．'\hfil'は`\hfill`に負ける．
