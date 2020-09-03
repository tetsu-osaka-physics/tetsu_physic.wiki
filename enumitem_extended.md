# labelの設定
`enumitem_extended.sty`は，`enumerate.sty`の延長である`enumitem.sty`を使います．`enumerate`環境は
```LaTeX
\begin{enumerate}
  \item a
  \item b
  \item c
\end{enumerate}
```
のように使います．これだと，
1. a
2. b
3. c

のようになります．このオプションを増やすのが`enumitem.sty`です．例えば，
```LaTeX
\begin{enumerate}[label=\arabic*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のようにすれば，半角のアラビア数字でリストが作れる．さらに，
```LaTeX
\begin{enumerate}[label=\Roman*]
  \item a
  \item b
  \item c
\end{enumerate}
```
だとローマ数字になる．
要はこの種類を増やしたのが`enumitem_extended.sty`（主に`otf.sty`で供給される外字）．

|value|output|
|:--:|:--:|
|`\arabic*`|半角数字|
|`\Carabic*`|縦長の丸数字（マークシート）|
|`\Alph*`|アルファベット大文字|
|`\alph*`|アルファベット小文字|
|`\Roman*`|ローマ数字大文字|
|`\roman*`|ローマ数字小文字|
|`\Kakko*`|括弧附数字|
|`\KAlph*`|括弧附アルファベット大文字|
|`\Kalph*`|括弧附アルファベット小文字|
|`\KRoman*`|括弧附ローマ数字大文字|
|`\Kroman*`|括弧附ローマ数字小文字|
|`\Maru*`|丸数字|
|`\KHira*`|括弧附50音順ひらがな|
|`\KKata*`|括弧附50音順カタカナ|
|`\ksuji*`|漢数字|
|`\Combarabic*`|全角半角数字（９以下は全角）|
|`\iHira*`|伊呂波ひらがな|
|`\iKata*`|伊呂波カタカナ|
|`\Hira*`|50音順ひらがな|
|`\Kata*`|50音順カタカナ|
|`\KHiroha*`|括弧附伊呂波ひらがな|
|`\KKiroha*`|括弧附伊呂波カタカナ|
|`\Wdate*`|毎週日付|

また，
```LaTeX
\begin{enumerate}[label=問\Combarabic*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のようにすれば，問１，問２，問３，...のようなリストアップができる．

# その他のkeyval
文章の途中で，
```LaTeX
\setlist{label=\Maru*, leftmargin=0zw, itemsep=.5zw}
```
みたいに書けば，以降の`enumerate`, `itemize`, `description`環境で`label=\Maru*, leftmargin=0zw, itemsep=.5zw`が適用される．
`enumerate`環境だけに適用させたければ
```LaTeX
\setlist[enumerate]{label=\Maru*, leftmargin=0zw, itemsep=.5zw}
```
みたいにする．
```LaTeX
\setlist[2, enumerate]{label=\Maru*, leftmargin=0zw, itemsep=.5zw}
```
とすれば第２階層の`enumerate`環境に適用される．

## 再開（resume*）
```LaTeX
\begin{enumerate}[label=問\Combarabic*]
  \item a
  \item b
  \item c
\end{enumerate}
hoge...fuga...
\begin{enumerate}[label=問\Combarabic*, resume*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のように，`resume*`をつければ，直前の`enumerate`環境の番号を引き継ぐことができる．
ただし`label`の値は再設定する必要がある．

## ラベル配置（align）
```LaTeX
\begin{enumerate}[label=\roman*, align=left]
  \item a
  \item b
  \item c
\end{enumerate}
```
のように，`align`の値を`left`に設定すれば，ラベルが左寄せになる（ラベルが長めの時に使う）．

## 長さ
長さについては，ターミナルから
```sh
texdoc enumitem
```
で`enumitem`のマニュアルを開いて，3ページ目に載ってる図を見るといい．

![enumitem.pdf Figure 1](./fig/listdiagram.png)

### 行間（itemsep）
```LaTeX
\begin{enumerate}[label=問\Combarabic*, itemsep=1zw]
  \item a
  \item b
  \item c
\end{enumerate}
```

### インデント
```LaTeX
\begin{enumerate}[label=問\Combarabic*, listparindent=1zw, itemindent=1zw]
  \item a
  \item b
  \item c
\end{enumerate}
```

# 選択肢の作成について
選択肢を作る場合は，`enumerate*`環境（インラインリスト）を使う．
本文で`\f{}`を使って空欄を生成した直後に選択肢を入れたい場合，
```LaTeX
〜は\f{}（
\begin{enumerate*}[label=\Maru*, itemjoin*=\quad]
  \item a
  \item b
  \item c
\end{enumerate*}
）となる．
```
次の様な使い方もアリ：
```LaTeX
\begin{description}
  \item[\f{7}の選択肢]
  \begin{enumerate*}[label=\Maru*, itemjoin*=\quad]
    \item a
    \item b
    \item c
  \end{enumerate*}
  \item[\f{11}の選択肢]\

  \begin{enumerate*}[label=\Maru*, itemjoin*=\quad]
    \item a
    \item b
    \item c \\
    \item d
    \item e
    \item f
  \end{enumerate*}
\end{description}
```

# ラベル付けと参照
第１問[A]などであれば，
```LaTeX
\begin{enumerate}[label=実験\roman*：, \ref=実験\roman*]
  \item a\label{q2A.1}
  \item b
  \item c\label{q2A.3}
\end{enumerate}
```
とし，`\ref{q2A.1}`と打てば，実験iと出力される（enumerateのタグは実験i：）．
校内模試のように，何人かで集める場合は問題文の中で参照する時にこれを使うこと！
大問ごとに区別できるようにも心がけてください．
`\ref{q2A.2}`と打てば，実験iiiが出力されます．
（詳しくは[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/general#ラベルと参照)）．

# Wdateについて
毎週の日付を出力する．`\addWdate`を打てば１週間分進めることができる．
```LaTeX
\intercalarytrue % 2020年は閏年！
% \intercalaryfalse % 2021年は閏年じゃ無い！

\setcounter{Wmonth}{1}
\setcounter{Wday}{8}

\begin{enumerate}[label=\Wdate*]
  \item 進捗を生む
  \item 進捗を生む
  \addWdate
  \item 進捗を生む
  \item 進捗を生む
\end{enumerate}
```
とすれば，日付は1/8，1/15，1/29，2/5になります．
