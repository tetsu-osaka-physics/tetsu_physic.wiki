TeXとLaTeXのコントロールシークエンスのリファレンス．メモ程度なので実用には堪えない．
# @
## @A

## @B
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

## @C

## @D

## @E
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
  水平モードなら`\spacefactor`を`\@savsk`（つまり，`\@bsphack`の場所での`\lastskip`）に設定する．
  もし，`\@savsk`が0より大きく，`\lastskip`が0なら，改ページ禁止で間隔0．`\@savsk`が0より大きいなら，後ろの空白を無視．
  もし，垂直モードで`\@nobreak`がtrueなら改ページ禁止．falseで，`\@noskipsec`がtrueなら改ページ禁止．

  Older verison:
  ```LaTeX
  % \begin{macro}{\@esphack}
  %   Companion to |\@bsphack|.  If this command is not properly paired
  %   with |\@bsphack| one might end up with a low-level \TeX{} error:
  %   BAD spacefactor. One possible cause is calling |\@bsphack| in
  %   vertical mode, then doing something that gets you (sometimes) into
  %   horizontal mode and finally calling |\@esphack|. Even if no error
  %   is generated that is wrong, because |\@esphack| will then use the
  %   saved values for |\@savsk| and |\@savsf| from some earlier
  %   invocation of |\@bsphack| which will have nothing to do with the
  %   current situation.
  % \changes{v1.3d}{2015/01/11}{Allow hyphenation (Donald Arseneau pr/3498) (latexrelease)}
  %    \begin{macrocode}
  %</2ekernel>
  %<latexrelease>\IncludeInRelease{2018/10/10}%
  %<latexrelease>                 {\@esphack}{hyphenation and nobreak after space hack}%
  %<* 2ekernel|latexrelease>
  \def\@esphack{%
    \relax
    \ifhmode
      \spacefactor\@savsf
      \ifdim\@savsk>\z@
  %    \end{macrocode}
  % \changes{v1.3f}{2015/11/07}
  %         {Only space if there is no space at the end of the hlist latex/4443}
  %    \begin{macrocode}
        \ifdim\lastskip=\z@
          \nobreak \hskip\z@skip
        \fi
        \ignorespaces
      \fi
  %    \end{macrocode}
  % \changes{v1.3i}{2018/10/10}
  %         {Don't introduce breakpoints if @nobreak is true and after sections}
  %    \begin{macrocode}
    \else
      \ifvmode
        \if@nobreak\nobreak\else\if@noskipsec\nobreak\fi\fi
      \fi
  %    \end{macrocode}
  %
  %    \begin{macrocode}
    \fi}%
  %</2ekernel|latexrelease>
  %<latexrelease>\EndIncludeInRelease
  %<latexrelease>\IncludeInRelease{2015/10/01}%
  %<latexrelease>                 {\@esphack}{hyphenation and nobreak after space hack}%
  %<latexrelease>\def\@esphack{%
  %<latexrelease>  \relax
  %<latexrelease>  \ifhmode
  %<latexrelease>    \spacefactor\@savsf
  %<latexrelease>    \ifdim\@savsk>\z@
  %<latexrelease>      \ifdim\lastskip=\z@
  %<latexrelease>        \nobreak \hskip\z@skip
  %<latexrelease>      \fi
  %<latexrelease>      \ignorespaces
  %<latexrelease>    \fi
  %<latexrelease>  \fi}%
  %<latexrelease>\EndIncludeInRelease
  %<latexrelease>\IncludeInRelease{2015/01/01}%
  %<latexrelease>                 {\@esphack}{hyphenation and nobreak after space hack}%
  %<latexrelease>\def\@esphack{%
  %<latexrelease>  \relax
  %<latexrelease>  \ifhmode
  %<latexrelease>    \spacefactor\@savsf
  %<latexrelease>    \ifdim\@savsk>\z@
  %<latexrelease>      \nobreak \hskip\z@skip
  %<latexrelease>      \ignorespaces
  %<latexrelease>    \fi
  %<latexrelease>  \fi}%
  %<latexrelease>\EndIncludeInRelease
  %<latexrelease>\IncludeInRelease{0000/00/00}%
  %<latexrelease>                 {\@esphack}{hyphenation and nobreak after space hack}%
  %<latexrelease>\def\@esphack{%
  %<latexrelease>  \relax
  %<latexrelease>  \ifhmode
  %<latexrelease>    \spacefactor\@savsf
  %<latexrelease>    \ifdim\@savsk>\z@
  %<latexrelease>      \ignorespaces
  %<latexrelease>    \fi
  %<latexrelease>  \fi}%
  %<latexrelease>\EndIncludeInRelease
  %<* 2ekernel>
  %    \end{macrocode}
  % \end{macro}
  ```

## @F
## @G
## @H
## @I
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

## @J
## @K
## @L
## @M
* `\@M`
  ```LaTeX
  \mathchardef\@M=10000
  ```

## @N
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

## @O
## @P
## @Q
## @R
## @S
## @T
## @U
## @V
## @W
## @X
## @Y
## @Z

# A
# B
* `\box<8-bit register number>`

  THERE are 256 box registers: \box0 to \box255. A \box command adds the contents of the box to the current list, and it empties the box. It often is better to use \unhbox or \unvbox since they remove the outermost layer of glue in the box. That allows the box's contents to mesh with the other items in the current list. The \copy command is similar to \box except \copy does not empty the box [120]. Plain TeX has a \newbox command which reserves a box for a special purpose [121]. Each insertion class (\insert) reserves a box for its use [122]. Also, \box255\mkindexA{box255} holds the current page which is used by the \output routine [253].
  ```LaTeX
  \setbox0=\hbox{\selffamily AB ''Hello, World.''}
  \box0\par
  \setbox1=\hbox{''You were in a box, but now you are not!''}
  \box1\box0
  ```

# C
* `\csname`

  `\endcsname`との間に囲まれたトークンを制御綴にする．展開して文字トークンとなる制御綴も入れることができる．ただし，展開の結果がTeXのプリミティブだとエラーになる．もし新しく作られた制御綴が未定義なら，`\relax`のように定義される．

# D
# E
* `\endcsname`

  `\csname`との間に囲まれたトークンを制御綴にする．展開して文字トークンとなる制御綴も入れることができる．ただし，展開の結果がTeXのプリミティブだとエラーになる．もし新しく作られた制御綴が未定義なら，`\relax`のように定義される．

# F
# G
* `\gdef<control sequence><parameter text>{<replacement text>}`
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

* `\hfil`
  ```LaTeX
  \hskip 0pt plus 1fil
  ```
  無限に伸びることが可能なglue．

* `\hfill`
```LaTeX
\hskip 0pt plus 1fill
```
'\hfill'は`\hfil`に勝つ．

* `\hskip<glue>`

  THIS command inserts glue in horizontal [285] or math [290] mode. It is used with fil and fill to make \hfil and \hfill. It should not be used with math glue [168]. If \hskip appears in vertical mode, a new paragraph is started [283]. Although filll exists, \hfilll is not a primitive [72].

  eg:
  ```LaTeX
  Here is a line of text\par
  \hskip0.25in Here is a second line of text.\par
  \kern0.25in Here is a third line of text.\par
  \noindent\kern0.25in Here is a final line of text.\par
  ```

  The commands \hskip and \vskip produce horizontal and vertical glue respectively, while \mskip produces horizontal glue in math mode. These commands skip over a distance of <dimen1>, which can be stretched by <dimen2> or shrunk by <dimen3>. Either the plus <dimen2>, the minus <dimen3>, or both can be omitted (the omitted values are taken to be zero). Any of <dimen1>, <dimen2> and <dimen3> is a TeX dimension and can be negative.

Should a line break occur immediately before or after one of these commands, then the intended distance/glue will not be inserted!

Example: the following command produces a horizontal glue of 3cm which can be stretched by 5mm:

 \hskip 3cm plus 5mm

# I
* `\ignorespaces<optional spaces>`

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
* `\kern<dimen>`

  THIS command adds a kern item with the specified dimension to the current list [280]. A \kern specifies vertical spacing in vertical mode and horizontal spacing in horizontal [87] or math [168] mode. Also, a kern is similar to glue except it cannot stretch or shrink. TeX will not break a line at a kern, unless the kern is immediately followed by glue [75]. The hyphenation algorithm distinguishes between implicit kern items (i.e., kerns inserted by TeX because of information stored with the current font) [454] and explicit kern items (i.e., ones added with \kern) [306].

  eg:
  ```LaTeX
  A kern may be used \kern0.25in anywhere.\par
  \kern0.25in However, the results may be unexpected if the mode is wrong.\par
  \noindent\kern0.25in See what I mean?
  ```

# L
* `\label<tokens>`
  ```LaTeX
  \def\label#1{\@bsphack
    \protected@write\@auxout{}%
           {\string\newlabel{#1}{{\@currentlabel}{\thepage}}}%
    \@esphack}
  ```
  `\@bsphack`で，`\label`の直前の`\lastskip`（`\label`の前にあるglueの長さを取得．ない場合は0）を`\@savsk`に保存．`\spacefactor`を`\@savsf`に保存．
  `\lablel{<foo>}`とすれば，`hoge.aux`に保護付きで，`\newlabel{<foo>}{{<currentlabel>}{<thepage>}}`を書き出す．
  `\@esphack`で，`\spacefactor`を`\@savsf`（`\@bsphack`で保存した`\spacefactor`）に設定．

  eg:

  `A\label{<foo>}`とすれば，`\@savsk`は0pt，`\lastskip`は0ptになる．この場合，`\@esphack`で`\ignorespaces`が入らない．よって，
  ```LaTeX
  A\label{<foo>}B -> AB
  A\label{<foo>} B -> A B
  ```
  `A \label{<foo>}`とすれば`\@savsk`は3.3pt，`\lastskip`は0ptになる．この場合，`\@esphack`で`\ignorespaces`が入る．よって，
  ```LaTeX
  A \label{<foo>}B -> A B
  A \label{<foo>} B -> A B
  ```
  `A\label{<foo>} \label{hoge}`とすれば，hoge側の`\@savsk`は3.3pt，`\lastskip`は0ptになる．この場合，`\@esphack`で`\label{hoge}`の後ろには`\ignorespaces`が入る．ただし，fooでは`\ignorespaces`が入らない．よって，
  ```LaTeX
  A\label{<foo>} \label{hoge}B -> A B
  A\label{<foo>} \label{hoge} B -> A B
  ```
  `A \label{<foo>}\label{hoge}`とすれば，hoge側の`\@savsk`は0pt，`\lastskip`は0ptになる．この場合，`\@esphack`で`\label{hoge}`の後ろには`\ignorespaces`が入らない．ただし，`\label{<foo>}`の後ろには`\ignorespaces`が入る．よって，
  ```LaTeX
  A \label{<foo>}\label{hoge}B -> A B
  A \label{<foo>}\label{hoge} B -> A  B
  ```
  `A\label{<foo>}\label{hoge}`とすれば，hoge側の`\@savsk`は0pt，`\lastskip`は0ptになる．この場合，`\@esphack`で`\label{hoge}`の後ろには`\ignorespaces`が入らない．ただし，`\label{<foo>}`の後ろには`\ignorespaces`が入る．よって，
  ```LaTeX
  A\label{<foo>}\label{hoge}B -> AB
  A\label{<foo>}\label{hoge} B -> A B
  ```
  `A \label{<foo>} \label{hoge}`とすれば，hoge側の`\@savsk`は0pt，`\lastskip`は0ptになる．この場合，`\@esphack`で`\label{hoge}`の後ろには`\ignorespaces`が入らない．ただし，`\label{<foo>}`の後ろには`\ignorespaces`が入る．よって，
  ```LaTeX
  A \label{<foo>} \label{hoge}B -> A B
  A \label{<foo>} \label{hoge} B -> A  B
  ```  

* `\lastskip`

  現在のリストの最後のアイテムがglueかmuglueなら，`\lastskip`はglueの値になる．それ以外の場合は0.0ptになる．glue自体は，`\lastskip`によって取り除かれることはない（`\unskip`コマンドを使うとそうなる）．
  `\if`によってglueの長さを比較することは出来ない．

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
* `\mathchardef<control sequence>=<15-bit number>`

  THE command `\mathchardef\cs=<15-bit number>` is an efficient alternate to `\def \cs{\mathchar<15-bit number>}` [155]. Control sequences defined by \mathchardef may be used with '\the'. That combination returns <number> in decimal notation [214]. Expansion is suppressed when TeX is reading the <control sequence> [215]. TeX uses hexadecimal notation when it expands `\meaning<control sequence>` [336].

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
  `' $``$ ``
  {\catcode`\'=\active \gdef'{^\bgroup\prim@s}}%reset Plain TeX value.
  ```

# N
* `\newlabel`
  ```LaTeX
  \def\newlabel{\@newl@bel r}
  ```
  `\label{<foo>}`は，`hoge.aux`上で`\@newl@bel r{<foo>}{{<currentlabel>}{<thepage>}}`となる．

* `\nobreak`
  ```
  \def\nobreak{\penalty \@M}
  ```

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

* `\penalty<number>`

  THIS command adds a penalty item to the current list. In vertical mode TeX exercises the page builder after the item is added [280]. A penalty is one of five places where a line break can occur in a horizontal list [96] and one of three places where a page break can occur in a vertical list [110]. Penalties in both places may be made automatically by TeX or added by the \penalty command. If <number> is 10,000 or larger, TeX will never break a line or a page there. Also, if <number> is -10,000 or less, it will always break a line or a page there [97 and 110]. Any other penalty value is used in the calculation of: a potential line's demerits (in horizontal mode) [98] or a potential page's cost (in vertical mode) [111]. Plain TeX has \break and \nobreak macros which are defined to be: \penalty-10000 and \penalty10000. The macros may be used in any mode [353]. In horizontal mode, the \vadjust command may be used to add a penalty that will show up in the enclosing vertical list [105].

  eg:
  ```LaTeX
  \setbox1=\vbox{\hsize=2.25in 1. Hello World. How are you?}
      \setbox2=\vbox{\hsize=2.25in 2. Hello World. How\penalty-10000\ are you?}
      \hbox to 4.75in{\box1\hfil\box2}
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
* `\setbox<8-bit register number>=<hbox or vbox>`

  THE \setbox command puts material in a box register (\box0 to \box255). Box registers are local to a group. A box register is either void or it contains an \hbox, \vbox, or \vtop. Once material is placed in a box, it may be typeset or moved by \box, \copy, \vsplit, or one of the unbox commands [120].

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

* `\skip<8-bit register number>=<glue>`

  THERE are 256 skip registers: \skip0 to \skip255. Each may hold <glue>. The commands \advance, \multiply, and \divide allow limited arithemetic with the registers. A skip register may be placed in a dimen register. TeX converts glue to a dimension by dropping the stretch and shrink components of the glue [118]. The skip registers obey TeX's grouping structure. So, changes to a register inside a group will not affect the value of the register outside the group unless \global is used with the register [119]. The command `\showthe\skipn` writes the value for \skipn to the terminal and to the log file [121]. The register \skip255 is available for temporary storage [122].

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

* `\spacefactor=<number>`

  （`\spaceskip`，`\xspaceskip`が非零でない限り，普通は）言葉間のglue（interword glue）は`\spacefactor`で調節する．全ての文字には0から32767の整数値のファクターコードが割り当てられている．大文字のAからZは999でそれ以外の文字は1000がデフォルト．ピリオド，感嘆符，疑問符の後ろでは3000；コロンの後ろで2000；セミコロンの後ろで1500；コンマの後ろで1250，右括弧，終わりの１重・２重引用符で0．
  新しく定義したスペースファクターコードgについて，gが0の場合はfの値は変化しない，f<1000<gならfは1000になり，それ以外の場合はfはgに設定される．
  各フォントは４つの`<dimen>`パラメーター（`\fontdimen`参照）：`normal space`, `normal stretch`, `normal shrink`, `extra space`がある．
  もし，fが1000なら，言葉間のglueは`normal space`になる（例えばComputer Modern Roman 10 ptで3.3333 pt）．それ以外の場合は，`normal stretch`がf/1000倍になり，`normal shrink`が1000/f倍される（先程の例では1.66666 ptと1.11111 pt）．そして，fが2000より大きければ`extra space`が`normal space`に追加される（先程の例では1.11111 pt）．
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
* `\the<internal quantity>`

  THIS command is used in 3 ways: a) it typesets the value of one of the parameters (integer, dimen, glue, or muglue) or one of the internal quantities (except \font) [214]; b) \the\font returns a control sequence for the current font; and c) \the<token parameter> produces a copy of the token list for the token parameter [215]. The internal quantites are listed on page 271 of The TeXbook, and the parameters are listed on pages 272-275. Each of the reference pages in this book includes the primitive's type near the top of the page. This was done in part so it would be clear if \the could be used with the primitive or not.

  eg:
  ```LaTeX
  1. \def\tprim#1{#1 = \the\csname #1\endcsname}
  2. Here are some internal quantities: \tprim{inputlineno}; \tprim{spacefactor}\par
  3. Here are some integer parameters: \tprim{widowpenalty}; \tprim{showboxdepth}\par
  4. Here are some dimen parameters: \tprim{hsize}; \tprim{vsize}\par
  5. Here are some glue parameters: \tprim{baselineskip}; \tprim{topskip}\par
  6. Here are some muglue parameters: \tprim{thinmuskip}\par
  7. Here are some internal quantities: \tprim{inputlineno}; count0 = \the\count0\par
  ```

* `\toks<8-bit register number>={<replacement text>}`

  THERE are 256 toks registers: \toks0 to \toks255. Each may hold a token list [212]. The toks registers obey TeX's grouping structure. So, changes to a register inside a group will not affect the value of the register outside the group unless \global was used with the register [nr]. The command `\showthe\toksn' writes the contents of \toksn to the terminal and to the log file. Also, the command `\the\toksn' typesets the contents of \toksn [215].

# U
* `\unhbox<8-bit register number>`

  THIS command is similar to \box except it unsets glue at the box's outermost level [120]. Also, the box register must either contain an \hbox or be empty [285]. In horizontal mode nothing happens if the register is empty, and the horizontal list in the register is added without change to the current list if it is not [285]. In vertical mode a new paragraph is begun; the \indent command is performed; the tokens in \everypar are added to the new horizontal list; and the contents of the \hbox are added to that list [283]. In math mode the register must be empty [293]. After an \unhbox command the box register is empty [285].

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
* `\vbox<box specification>{<vertical material>}`

  THERE are three forms of \vbox: '\vbox {material}', '\vbox to <dimen> {material}', and '\vbox spread <dimen> {material}' [80]. The material inside a vbox is actually a vertical list make up of boxes, kerns, glue, and other dimensionless items (e.g., marks, penalties, and whatsits\mkindex{whatsit}). The depth of the vbox is zero, unless the last item on the vertical list is a box. If that box has depth d, then the depth of the vbox is min(d,\boxmaxdepth). The natural height h of a vbox is the sum of the heights and depths of all the boxes in the vertical list plus the sum of all the kern items in the list plus the sum of the rigid component of all glue items in the list minus d. For a \vbox without a to or spread component, the height of the box is just h. But, for a to vbox the height is the <dimen>, and for a spread vbox the height is h plus the <dimen>. The last two cases result in overfull or underfull boxes unless the glue in the box can shrink or expand to the actual height of the box. Only the boxes in the vertical list enter into the calculation of the width of a vbox. For each box in the list, which ends to the right of the vbox reference point, compute the distance from the reference point to the box's end. Take into account all \moveright and \moveleft commands that apply to the box. The width of the vbox is the maximum of the distances just computed (assuming the list contains at least one box meeting the restrictions) or it is zero [80-81]. Vboxes tend to have large heights and small depths in contrast to vtops which tend to have small heights and large depths [82]. A \vbox is indecomposable. TeX will not split it between two pages [93].
  ```LaTeX
  \setbox0=\hbox{Here are }
  \setbox1=\hbox{two lines of text}
  \setbox2=\hbox{made by a vbox.}
  \setbox3=\vbox{\box1\box2}
  \hbox{\box0\box3}
  ```

* '\vskip<glue>'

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
* `z@skip`
  ```LaTeX
  \newskip\z@skip \z@skip=0pt plus0pt minus0pt
  ```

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

* モード
  TeXの６モードの話．

* 箱
  箱の話．
