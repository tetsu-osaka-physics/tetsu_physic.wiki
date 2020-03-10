# Inkscape
## オブジェクトの複製
オブジェクトを複製するには，複製したいものを選択して，
```
ctrl+d
```
で出来ます．
## グループ化と解除
オブジェクトをグループ化するには，グループにしたいオブジェクトを選択して，
```
ctrl+g
```
すれば出来ます．グループ化の解除は，
```
ctrl+u
```
です．複数回やることが必要な場合もあります．
## 文字の入れ方
tex2imgを開き，入れたい数式とかを打ち込みます．pdfに変換出来たら，Inkscapeで
```
ctrl+i
```
で，出来上がったpdfを挿入します．また，この挿入したものはグループ化されているので，グループ化を解除する必要があります．
## 図が描けたら
Inkscapeで.svgの図を作ります．図が描けたら，
```
ctrl+s
```
で保存して（描いてる途中もこまめに保存しましょう），
```
ctrl+shift+d
```
でオプションを開き，「ページサイズをコンテンツに合わせて変更→ページサイズを描画全体または選択オブジェクトに合わせる」を選択して，余白をカットします．そのあとで，
```
ctrl+shift+s
```
で，.pdfとして保存します．

# LaTeX
## 普通の入れ方
LaTeXで図を挿入する，例えば，`fig2A_1.pdf`を入れる場合は，
```LaTeX
\begin{figure}[ht]
  \centering
  \includegraphics[height=4cm]{fig2A_1.pdf}
  \caption{}
  \label{2A.1}
\end{figure}
```
とします．`\capiton{}`を入れると，図の番号が自動でつきます．引数に何かを入れると，図番号の横に入ります．本文中で，`図\ref{2A.1}`のようにすれば，図番号を参照出来ます．
## 複数並べる
図を複数並べる場合は，minipage環境を使います．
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

***重要***
以前使用していた`\marufigcaption`は廃止しました．`\setfigcapstyle`に変更してください．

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
`\ref{2A.1}`〜`\ref{2A.4}`の中から適切なものを選べみたいに，丸数字で参照することも出来ます．
