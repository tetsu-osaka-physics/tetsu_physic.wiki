# Inkscape
ver 1.xx以降は`ctrl+...`でなく`commmand+...`．
## オブジェクトの複製
オブジェクトを複製するには，複製したいものを選択して，
```
ctrl+d
```

## グループ化と解除
オブジェクトをグループ化するには，グループにしたいオブジェクトを選択して，
```
ctrl+g
```
グループ化の解除は，
```
ctrl+u
```
複数回やることが必要な場合もある．

## 文字の入れ方
tex2imgを開き，入れたい数式とかを打ち込む．pdfに変換出来たら，Inkscapeで
```
ctrl+i
```
を押して，pdfを挿入．挿入したpdfはグループ化されているので，グループ化を解除する．

## 図が描けたら
図が描けたら，
```
ctrl+s
```
で保存して（描いてる途中もこまめに保存する），
```
ctrl+shift+d
```
でオプションを開き，「ページサイズをコンテンツに合わせて変更→ページサイズを描画全体または選択オブジェクトに合わせる」を選択して，余白をカット．
その後で，
```
ctrl+shift+s
```
で，pdfとして保存．

## svg以外を編集する場合
pdfしか無い場合とかは，pdfをinkscapeで開いた後に，
```
ctrl+shift+s
```
でsvgで保存する．

# LaTeX
## 普通の入れ方
LaTeXで図を挿入する．例えば，`fig2A_1.pdf`を入れる場合は，
```LaTeX
\begin{figure}[ht]
  \centering
  \includegraphics[height=4cm]{fig2A_1.pdf}
  \caption{}
  \label{2A.1}
\end{figure}
```
`\capiton{}`を入れると，図の番号が自動で出力される．
引数に何かを入れると，図番号の横に出力される．
本文中で，`図\ref{2A.1}`のようにすれば，図番号を参照出来る．

## 複数並べる
図を複数並べる場合は，minipage環境を使う．
```LaTeX
\begin{figure}[ht]
  \centering
  \begin{minipage}{0.49\hsize}
    \includegraphics[height=4cm]{fig2A_1.pdf}
    \caption{}
    \label{2A.1}
  \end{minipage}
  \begin{minipage}{0.49\hsize}
    \includegraphics[height=4cm]{fig2A_2.pdf}
    \caption{}
    \label{2A.2}
  \end{minipage}
\end{figure}
```

## 選択肢にする
選択肢にする場合は，`\setfigcapstyle`を使います．選択肢が終わったら，`\normalfigcaption`で元に戻します．`\setfigcapstyle`の引数は`fstyle`と同じです．

|setfigcapstyleの引数|ラベル|
|:--:|:--:|
|arabic|半角数字|
|Carabic|縦長の丸数字（マークシート）|
|Alph|アルファベット大文字|
|alph|アルファベット小文字|
|Roman|ローマ数字大文字|
|roman|ローマ数字大文字|
|Kakko|括弧附数字|
|KAlpha|括弧附アルファベット大文字|
|Kalpha|括弧附アルファベット小文字|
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

```LaTeX
\setfigcapstyle{Kakko}
\begin{figure}[ht]
  \centering
  \begin{minipage}{0.24\hsize}
    \includegraphics[height=4cm]{fig2A_1.pdf}
    \caption{}
    \label{2A.1}
  \end{minipage}
  \begin{minipage}{0.24\hsize}
    \includegraphics[height=4cm]{fig2A_2.pdf}
    \caption{}
    \label{2A.2}
  \end{minipage}
  \begin{minipage}{0.24\hsize}
    \includegraphics[height=4cm]{fig2A_3.pdf}
    \caption{}
    \label{2A.3}
  \end{minipage}
  \begin{minipage}{0.24\hsize}
    \includegraphics[height=4cm]{fig2A_4.pdf}
    \caption{}
    \label{2A.4}
  \end{minipage}
\end{figure}
\normalfigcaption
```
`\ref{2A.1}`〜`\ref{2A.4}`の中から適切なものを選べみたいに，`\setfigcapstyle`で指定したスタイルで参照出来ます．
