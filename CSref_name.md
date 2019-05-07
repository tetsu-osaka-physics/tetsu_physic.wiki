TeXとLaTeXのコントロールシークエンスのリファレンス．メモ程度なので実用には堪えない．
# @
* `\@`
  ```LaTeX
  \def\@{\spacefactor\@m{}}%
  ```
  コンマの後ろに使ったりすると，コンマのスペースファクターを1000にできる．

* `\@@par`
  ```LaTeX
  \let\@@par=\par
  ```

## @A
* `\@arrayparboxrestore`
  ```LaTeX
  \def\@arrayparboxrestore{%
  \let\if@nobreak\iffalse
  \let\if@noskipsec\iffalse
  \let\par\@@par
  \let\-\@dischyph
  \let\'\@acci\let\`\@accii\let\=\@acciii
  \parindent\z@ \parskip\z@skip
  \everypar{}%
  \linewidth\hsize
  \@totalleftmargin\z@
  \leftskip\z@skip \rightskip\z@skip \@rightskip\z@skip
  \parfillskip\@flushglue
  \lineskip\normallineskip
  \lineskiplimit\normallineskiplimit
  \baselineskip\normalbaselineskip
  \sloppy}
  ```

## @B
* '\@begin@tempboxa'
  ```LaTeX
  \long\def\@begin@tempboxa#1#2{%
     \begingroup
       \setbox\@tempboxa#1{\color@begingroup#2\color@endgroup}%
       \def\width{\wd\@tempboxa}%
       \def\height{\ht\@tempboxa}%
       \def\depth{\dp\@tempboxa}%
       \let\totalheight\@ovri
       \totalheight\height
       \advance\totalheight\depth}
  ```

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
* `\@empty`
  ```LaTeX
  \def\@empty{}
  ```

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
* `\@ifundefin@d@i`
  ```LaTeX
  \long\def\@ifundefin@d@i#1\fi#2{\fi
    \expandafter\ifx\csname #2\endcsname\relax
      \@ifundefin@d@ii
    \fi
    \@secondoftwo}
  ```

* `\@ifundefin@d@ii`
  ```LaTeX
  \long\def\@ifundefin@d@ii\fi#1#2#3{\fi #2}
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

## @J
## @K
## @L
## @M
* `\@m`
  ```LaTeX
  \mathchardef\@m=1000
  ```

* `\@M`
  ```LaTeX
  \mathchardef\@M=10000
  ```
  10000．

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
* `\@parboxto`
  ```LaTeX
  \let\@parboxto\@empty
  ```

* `\@parboxrestore`
  ```LaTeX
  \def\@parboxrestore{\@arrayparboxrestore\let\\\@normalcr}
  ```

## @Q
## @R
## @S
## @T
* `\@totalleftmargin`
  ```LaTeX
  \newdimen\@totalleftmargin \@totalleftmargin=\z@
  ```

## @U
## @V
## @W
## @X
## @Y
## @Z

# A
# B
* `\box<8-bit register number>`

  TeXには，`\box0`から`\box255`までの256個の箱レジスタが存在する．`\box`は，箱の中身を現在のリストに加え，箱を空にする．箱の中の最外層のグルーを取り除く`\unhbox`, `\unvbox`の方が望ましいかも．現在のリストのもうひとつのアイテムとボックスの中身を一致させることができる．`\copy`は`\box`と似ているが，`\copy`はボックスを空にしない．LaTeXでは`\newbox`によって，新しいボックスレジスタを割り当てるできる（この方がobsoleteで良い）．`\insert`系のコマンドはボックスの用途を戻す．また，`\box255\mkindexA{box255}`は，`\output`ルーチンによって使われる現在のページのこと．

  eg:
  ```LaTeX
  \setbox0=\hbox{\selffamily AB ''Hello, World.''}
  \box0\par
  \setbox1=\hbox{''You were in a box, but now you are not!''}
  \box1\box0
  ```

# C
* `\color@begingroup`
```LaTeX
\let\color@begingroup\relax
```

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
  無限に伸びることが可能なグルー．

* `\hfill`
  ```LaTeX
  \hskip 0pt plus 1fill
  ```
  無限に延びることが可能なグルー．`\hfill`は`\hfil`に「勝つ」．

* `\hskip<glue>`
  水平・数式モードで，グルーを挿入する．`\hfil`と`\hfill`を作るために，filとfillと併用する．数式グルーとは併用できない．垂直モードで使われると，新規の段落が追加される．

  グルーの３つの長さ`<dimen1>`, `<dimen2>`, `<dimen3>`に対し，`<dimen1>`の分だけスキップする．スキップは`<dimen2>`の分だけ伸長可能，`<dimen3>`の分だけ短縮可能．`<dimen2>`に正の値を設定しても`<dimen3>`に負の値を設定しても良い．省略した場合は0になる．

  eg:
  ```LaTeX
  Here is a line of text\par
  \hskip0.25in Here is a second line of text.\par
  \kern0.25in Here is a third line of text.\par
  \noindent\kern0.25in Here is a final line of text.\par
  ```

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

  現在のリストに特定長のカーニングを追加する．水平モードなら水平の空白，垂直モードなら垂直の空白を追加する．ある意味，伸縮不可なグルーと同じ．kernの直後にグルーがない限り，改行しない．ハイフネーションアルゴリズム（文末で単語をハイフンで分けて改行するやつ）は暗示的なカーニング（フォントに含まれた情報に基づいてTeXが挿入するもの等）と明示的なカーニング（`\kern`で追加したもの）を分類する．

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
  `\@bsphack`で，`\label`の直前の`\lastskip`（`\label`の前にあるグルーの長さを取得．ない場合は0）を`\@savsk`に保存．`\spacefactor`を`\@savsf`に保存．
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

  現在のリストの最後のアイテムがグルーなら，`\lastskip`はグルーの値になる．それ以外の場合は0.0ptになる．グルー自体は，`\lastskip`によって取り除かれることはない（`\unskip`コマンドを使うとそうなる）．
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

* `\leavevmode`
  ```LaTeX
  \def\leavevmode{\unhbox\voidb@x}
  ```

* `\long<macro-definition assignment>`

  `\long`を使えば，マクロの引数に`\par`を含むことができる．`\global`や`\outer`とどの順使っても良い．
  もし，`\ifx`によって比較されるトークンがマクロなら，`\long`を含めて，二つのマクロが同一かどうか判断される．

# M
* `\m@th`
  ```LaTeX
  \def\m@th{\mathsurround\z@}
  ```

* `\mathchar<15-bit number>`
  必要な数式フォントとフォントファミリーが設定されれば，`\mathchar`によって，数式コード（mathcode）に制御綴と数式文字への参照を割り当てることができる．15ビットの数は16進法（４桁）とする．１番目の位は文字のクラスを0から7で指定，２番目の位は文字のファミリーを指定，そして最後の２つの位はファミリーナンバーが２桁のファミリーでの文字の場所を指定する．`\mathchar"`の`"`で16進法を宣言する．

  ```LaTeX
  $\mathchar"7046\mathchar"0016\mathchar"2026$
  ```

* `\mathchardef<control sequence>=<15-bit number>`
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

  現在のリストにペナルティアイテムを追加する．垂直モードでは，TeXはアイテムが追加された後にページビルダーを実行する．ペナルティは，水平リストで改行が起こる場所５個のうちの１つでと垂直リストで改ページが起こる３個のうちの１つ．どちらの場合でも，ペナルティはTeXによって自動で追加することも，`\penalty`コマンドで意図的に追加することもできる．もし`<number>`が10000(`\@M`)以上なら，絶対に改行もしくは改ページしない．もし`<number>`が-10000以下なら，常に改行もしくは改ページする．その他のペナルティ値は，水平モードでの行のデメリット，垂直モードでのページのコストによって計算される．`\break`コマンドは`\penalty-10000`で強制改行・改ページを行い，`\nobreak`コマンドは`penalty10000`で改行・改ページを禁止する．水平モードであれば，`\vadjust`コマンドによって垂直リストを囲む時にペナルティを発生させることができる．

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

* `\setlength`
  ```LaTeX
  \def\setlength#1#2{#1 #2\relax}
  ```

* `\skip<8-bit register number>=<glue>`

  TeXには`\skip0`から`\skip255`の256個のスキップレジスタがある．それぞれにグルーが設定されている．`\advance`, `\multiply`, `\divide`での算術演算が可能．TeXはグルーの伸縮部を消して，スキップレジスタを長さレジスタに置き換えることができる．スキップレジスタはTeXのグルーピング構造に従うので，グループ内でのスキップレジスタの変更はグループ外でのレジスタの値に影響を及ぼさない（`\global`コマンドを使えばグループを越えて影響を与える）．`\showthe\skip[unm]`で，`hoge.log`にスキップレジスタの値を出力できる．一時的に，`\skip255`に格納できる．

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

  （`\spaceskip`，`\xspaceskip`が非零でない限り，普通は）言葉間のグルー（interword glue）は`\spacefactor`で調節する．全ての文字には0から32767の整数値のファクターコードが割り当てられている．大文字のAからZは999でそれ以外の文字は1000がデフォルト．ピリオド，感嘆符，疑問符の後ろでは3000；コロンの後ろで2000；セミコロンの後ろで1500；コンマの後ろで1250，右括弧，終わりの１重・２重引用符で0．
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
* `\voidb@x`
  ```LaTeX
  \newbox\voidb@x % permanently void box register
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
  グルーは，TeX上の文字（箱）の間に作る，伸縮可能な空白こと．グルーは，
  `<fixed part> plus <stretchable part> minus <shrinkable part>`で構成される．
  もし，箱の中にいくつかの伸縮可能なグルーがあれば，それぞれが均等に伸びる．もし，全てのグルーを伸ばしても箱の長さに足らなければ，"Underfull box"エラーがでる．

* モード
  TeXの６モードの話．

* 箱
  箱の話．




  ○TeX のモード と hbox, vbox
  まず TeX のモードについて説明します。
  (広い意味の)水平モード：要素を水平方向に並べるモード
  水平モード(horizontal mode)
  TeX におけるもっとも標準的なモードは「水平モード」です。 このモードは通常のテキストをどんどん(ファイルまたはキーボードから)入力すると そのデータはどんどん右に追加されていきます。 あとで(ひとつの段落のデータがすべて読み込まれた時点で)、TeX は段落を いくつかの\hsizeの幅の行に分割します。 それぞれの行は、それぞれひとつの「箱」となります。 日本語のみの文書ではこれは禁則処理程度で十分ですが、欧文の場合は改行の際、 ひとつの単語をむやみに2行にわけてはいけないので、なかなか大変な作業なのです。
  制限水平モード(restricted horizontal mode)
  「箱」をひたすら横に並べるモードです。改行しません。 /hbox{ .... }によって作られる「箱」の中のモードです。
  (広い意味の)垂直モード：要素を垂直方向に並べるモード
  垂直モード(vertical mode)
  最終的にページを作るときに箱を垂直方向に並べるモードです。 どこで改ページしたらよいか TeX が判断してくれます。
  内部垂直モード(internal vertical mode)
  上と同じことをローカルに行うモードです。 \vbox{ .... }, \vtop{ .... }, \vcenter{ .... } によって作られる「箱」の中のモードです。 ただひたすら「箱」を垂直に並べていきます。 \hboxでできる箱には改行のための分割が行われないのと同様に、 \vboxによりできる「箱」に対して改ページのための分割は行われません。
  数式モード：数式を作成するモードです。ここでは解説しません。
  インライン・モード
  ディスプレイ・モード
  もちろんいろいろなモードは入れ子にできます。 一番最初は垂直モードです。 制限水平モードの開始は\hboxですし、 内部垂直モードの開始は\vboxです。 以下の「コマンド」により水平モードに移行します：
  通常の文字。
  \noindent, \hskip, \indent, \vrule, \quad, \hfill, ...
  また、以下の「コマンド」により垂直モードに移行します：
  通常の文字。
  \vskip, \hrule, \vfill, ...
  第1節ですでに vbox 使用の例 ： tex002.tex(S-JIS) -- tex002.dviを示しました。
  これは垂直箱の例です： \vbox{\hbox{アイウエオ}\hbox{柿}}。いかがですか？

  \bye
  「これは～」で水平モードになり、 通常のテキストと2つの hbox が縦にならべられてできるひとつの box が横に 並んでいます。vbox の中は内部垂直モードが支配しています。

  今度は tex002a.tex(S-JIS) -- tex002a.dviを見て下さい。
  これは垂直箱の例です： \vbox{A\hbox{アイウエオ}\hbox{柿}}。いかがですか？

  \bye
  前との違いは vbox の中にある「A」という文字のため水平モードに移行し、 ふたつあるhboxは単にふたつの箱として水平方向にならべられひとつの行の 一部となります。次にその横長のvboxが他の文字や句読点などと一緒に 水平モードの中で横にならびます。実際には、vbox の幅が \hsize だけ あるので、それ以降は改行されて次の行の先頭に出力されています。 わかりにくいので、vbox の中で局所的に \hsize を変えてみます：

  tex002b.tex(S-JIS) -- tex002b.dviを見て下さい。
  これは垂直箱の例です： \vbox{\hsize=5cm A\hbox{アイウエオ}\hbox{柿}}。いかがですか？

  \bye
  ○ hbox, vbox のサイズ
  hbox, vbox など にもその高さ(height), 深さ(depth), 幅(width) があります。

  hbox, vbox は中身の自然な大きさが box の大きさになりますが、 明示的にhboxの幅やvbox の高さを指定することができます。 \hfil, \hfill や \vfil, \vfill などの伸び縮みする空白を入れておかない場合の 挙動は欧文・和文・拗音の存在などで変わります。 次の例では hbox の幅を 3cm に指定しています。

  例： tex009a.tex(S-JIS) -- tex009a.dvi
  あいうえお\hbox to 3cm{ち ょ っ と}さしすせそ\par
  あいうえお\hbox to 3cm{\hfil ちょっと}さしすせそ\par
  あいうえお\hbox to 3cm{ちょっと\hfil}さしすせそ\par
  \bye
  vbox の幅は中に積み重なっている box たちから自然にきまります。 もし、vbox の中で水平モードを用いる(つまり段落を用いる)ときは、 その時点で \hsize を適切に設定することで、幅の調整ができます (上の tex002b.tex で試しました)。

  ○ hbox, vbox の baseline
  hbox で並べられるとき、箱たちは baseline が揃うように並べられ、 その共通の baseline が外の箱の baseline となります。

  vbox においては一番下の箱の baseline が外の箱の baseline となります。 \vboxに類似の\vtopというコマンドがありますが、 こちらを用いると 一番上の箱のbaselineが外の箱の baseline となります。

  例： tex009b.tex(S-JIS) -- tex009b.dvi
  12345
  \vbox{\hsize=2cm \noindent あいうえおかきくけこさしすせそたちy}
  \vtop{\hsize=2cm \noindent 亜唖娃阿哀愛挨姶葵逢茜穐悪握渥旭葦}
  67890
  \bye
  vbox の本当の一番下や vtop の本当の一番上を baseline にするには 次の例のように厚さ 0pt の hrule をそこにひいておきます。

  例： tex009c.tex(S-JIS) -- tex009c.dvi
  12345
  \def\myrule{\hrule height 0pt depth 0pt}
  \vbox{\hsize=2cm \noindent あいうえおかきくけこさしすせそたちy\myrule}
  \vtop{\hsize=2cm \myrule \noindent 亜唖娃阿哀愛挨姶葵逢茜穐悪握渥旭葦}
  67890
  \bye
  ○ box の位置調整
  box の baseline については上で説明しました。 これが自分の希望するものでない場合上下に移動する必要があります。 また、左右に動かしたい場合もあるでしょう。 これらは以下のコマンドを用いて実行します。 いずれも次の書式を用います：

          コマンド 移動距離 箱 (例：\raise 3pt \vbox{ ... } )
  上： \raise (水平モードで使用可)
  下： \lower (水平モードで使用可)
  左： \moveleft (垂直モードで使用可)
  右： \moveright (垂直モードで使用可)
  それではA Gentle Introduction to TeXの p.89 にある \boxtext マクロを少し変更してみましょう：



  tex009d.tex(S-JIS) -- tex009d.dvi
  \def\boxtext#1{%
  \lower 3.5pt \vbox{%
  \hrule
  \hbox{\strut\vrule {} #1 \vrule}%
  \hrule
  }%
  }

  \noindent
  \boxtext{This} is a \boxtext{sample usage}.
  \bye
