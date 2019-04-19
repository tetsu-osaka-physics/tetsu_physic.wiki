# 使い方
使い方は，普通のalign環境と同じです．
```LaTeX
\begin{align}
  a &= b\label{eq1A.1}\\
    &= c\tag{(*)}\\
    &= d\label{eq1A.2}
\end{align}
```
のように打てば，
```LaTeX
a = b  ・・・①
  = c  ・・・(*)
  = d  ・・・②
```
のようになります．さらに，本文中では`\eqref{eq1A.1}`で①，\eqref{eq1A.2}で②が出力できます．**複数人で持ち寄る場合は，数式のラベルに大問情報を入れるようにすべきです．**