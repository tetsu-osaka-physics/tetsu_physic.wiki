Welcome to the tetsu_physic wiki!
# 詳しい使い方
# enumitem_extended.sty
enumitem_extendedについては，enumerate環境の延長であるenumitemを使います．普通，enumerate環境は
```
\begin{enumerate}
  \item a
  \item b
  \item c
\end{enumerate}
```
のように使います．お使いの環境にもよりますが，これだと，
1. a
2. b
3. c

のようになるでしょう．これを変えるのが，enumitemです．例えば，
```
\begin{enumerate}[label=\arabic*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のようにすれば，半角のアラビア数字でリストが作られます．さらに，
```
\begin{enumerate}[label=\Roman*]
  \item a
  \item b
  \item c
\end{enumerate}
```
だとローマ数字になります．要はこの種類を増やしたのが，enumitem_extendedです（主にotf.styで供給される外字）．