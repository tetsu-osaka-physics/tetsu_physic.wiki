# eqnum_extended
align環境の式番号の種類を増やす．

三点リーダ`…`を付けたくない場合は，
```LaTeX
\documentclass[nodots]{jsarticle}
```
とする．

## eqnumsty
デフォルトは丸数字．変更するには
```
\eqnumsty{<str>}
```
（`\fstyle`と全く同じ）．
`\defstyle`で定義したスタイルも使える．

|eqnumstyの引数|ラベル|
|:--:|:--:|
|arabic|半角数字|
|Carabic|縦長の丸数字（マークシート）|
|Alph|アルファベット大文字|
|alph|アルファベット小文字|
|Roman|ローマ数字大文字|
|roman|ローマ数字小文字|
|Kakko|括弧附数字|
|KAlph|括弧附アルファベット大文字|
|Kalph|括弧附アルファベット小文字|
|KRoman|括弧附ローマ数字大文字|
|Kroman|括弧附ローマ数字小文字|
|Maru|丸数字|
|KHira|括弧附50音順ひらがな|
|KKata|括弧附50音順カタカナ|
|ksuji|漢数字|
|Combarabic|全角半角数字（９以下は全角）|
|iHira|伊呂波ひらがな|
|iKata|伊呂波カタカナ|
|Hira|50音順ひらがな|
|Kata|50音順カタカナ|
|KHiroha|括弧附伊呂波ひらがな|
|KKiroha|括弧附伊呂波カタカナ|
|Wdate|毎週日付|

## 例
デフォルト（`\eqnumsty{Maru}`）の状態で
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

校内模試など複数人で持ち寄る場合は，数式のラベルに大問情報を入れるようにしてください！
（詳しくは[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/general#ラベルと参照)）
