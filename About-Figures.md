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
Inkscapeで.svgの図を作ります．
図が描けたら，
```
ctrl+s
```
で保存して（描いてる途中もこまめに保存しましょう），
```
ctrl+shift+d
```
でオプションを開き，「ページサイズをコンテンツに合わせて変更→ページサイズを描画全体または選択オブジェクトに合わせる」を選択して，余白をカットします．
そのあとで，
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
選択肢にする場合は，`\marufigcaption`を使います．選択肢が終わったら，`\normalfigcaption`で元に戻します．
```LaTeX
\marufigcaption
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