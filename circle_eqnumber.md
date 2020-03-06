# circle_eqnumber
align環境を丸数字にした．それだけ．
```LaTeX
\begin{align}
  a &= b\label{eq1A.1}\\
    &= c\tag{(+)}\label{plus}\\
    &= d\label{eq1A.2}\\
    &= e\notag
\end{align}
```
みたいに打てば，
```
a = b  … ①
  = c  … (+)
  = d  … ②
  = e
```
さらに，本文中では`\eqref{eq1A.1}`で①，`\ref{plus}`で(+)，`\eqref{eq1A.2}`で②が出力できる．

校内模試など複数人で持ち寄る場合は，数式のラベルに大問情報を入れるようにしてください！（詳しくは[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/general#ラベルと参照)）
