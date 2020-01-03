# labelの設定
`enumitem_extended.sty`は，`enumerate.sty`の延長である`enumitem.sty`を使います．`enumerate`環境は
```LaTeX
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

のようになります．このオプションを増やすのが`enumitem.sty`です．例えば，
```LaTeX
\begin{enumerate}[label=\arabic*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のようにすれば，半角のアラビア数字でリストが作られます．さらに，
```LaTeX
\begin{enumerate}[label=\Roman*]
  \item a
  \item b
  \item c
\end{enumerate}
```
だとローマ数字になります．要はこの種類を増やしたのが`enumitem_extended.sty`です（主に`otf.sty`で供給される外字）．`\`と`*`つけるのを忘れないでください．

|value|output|
|:--:|:--:|
|arabic*|半角数字|
|Carabic*|縦長の丸数字（マークシート）|
|Alph*|アルファベット大文字|
|alph*|アルファベット小文字|
|Roman*|ローマ数字大文字|
|roman*|ローマ数字小文字|
|Kakko*|括弧附数字|
|KAlpha*|括弧附アルファベット大文字|
|Kalpha*|括弧附アルファベット小文字|
|KRoman*|括弧附ローマ数字大文字|
|Kroman*|括弧附ローマ数字小文字|
|Maru*|丸数字|
|KHira|括弧附50音順ひらがな|
|KKata|括弧附50音順カタカナ|
|ksuji*|漢数字|
|Combarabic*|全角半角数字（９以下は全角）|
|iHira*|伊呂波ひらがな|
|iKata*|伊呂波カタカナ|
|Hira*|50音順ひらがな|
|Kata*|50音順カタカナ|
|KHiroha*|括弧附伊呂波ひらがな|
|KKiroha*|括弧附伊呂波カタカナ|
|Wdate*|毎週日付|

また，
```LaTeX
\begin{enumerate}[label=問\Combarabic*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のようにすれば，問１，問２，問３，...のようなリストアップができます．

# その他のkeyval
## 再開（resume*）
```LaTeX
\begin{enumerate}[label=問\Combarabic*]
  \item a
  \item b
  \item c
\end{enumerate}
By the way ...
\begin{enumerate}[label=問\Combarabic*, resume*]
  \item a
  \item b
  \item c
\end{enumerate}
```
のように，`resume*`をつければ，直前の`enumerate`環境の番号を引き継ぐことができます．ただし`label`の値は再設定する必要があります．

## ラベル配置（align）
```LaTeX
\begin{enumerate}[label=\roman*, align=left]
  \item a
  \item b
  \item c
\end{enumerate}
```
のように，`align`の値を`left`に設定すれば，ラベルが左寄せになります．

## 行間（parsep）
```LaTeX
\begin{enumerate}[label=問\Combarabic*, parsep=1zw]
  \item a
  \item b
  \item c
\end{enumerate}
```
のように`parsep`値を設定すれば，行間を調節できます．

# インデントについて
`enumitem_extended.sty`を読み込む際に
```LaTeX
\usepackage[ideographic]{enumitem_extended}
```
とすれば，`\item`の後に手動で全角スペースを入れなくても，自動で１字下げしてくれます．既に`enumitem_extended.sty`をノーオプションで読み込んでいる場合はクラッシュするので，
```LaTeX
\makeatletter
\ideographic@true
\makeatother
```
とすればokです．若干，ラベルとリストの隙間が大きくなるので
```LaTeX
\begin{enumerate}[label=\bfseries{問\Combarabic*}, itemsep=1zw, labelsep=0zw]
  \item a
  \item b
  \item c
\end{enumerate}
```
のように`labelsep`を指定すれば隙間を調整できます（センター演習は`labelsep=-.5zw`）．`\item `を`\item　`に一括変換すれば良いだけな気もするけどね．

# 選択肢の作成について
選択肢を作る場合は，`enumerate*`環境（インラインリスト）を使います．本文で`\f{}`を使って空欄を生成した直後に選択肢を入れたい場合，
```LaTeX
〜は\f{}（
\begin{enumerate*}[label=\Maru*, itemjoin=\quad]
  \item a
  \item b
  \item c
\end{enumerate*}
）となる．
```
とします．次の様な使い方もアリです．
```LaTeX
\begin{description}
  \item[\f{7}の選択肢]
  \begin{enumerate*}[label=\Maru*, itemjoin=\quad]
    \item a
    \item b
    \item c
  \end{enumerate*}
  \item[\f{11}の選択肢]\

  \begin{enumerate*}[label=\Maru*, itemjoin=\quad]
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
とし，`\ref{q2A.1}`と打てば，実験iと出力されます（enumerateのタグは実験i：となっています）．**校内模試のように，何人かで集める場合は問題文の中で参照する時にこれを使ってください．大問ごとに区別できるようにも心がけてください．**`\ref{q2A.2}`と打てば，実験iiiが出力されます．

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
