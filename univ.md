大学別講習用のstyファイルとか．
1. [東京大学](#東京大学)
2. [京都大学](#京都大学)
3. [大阪大学](#大阪大学)

# 東京大学
## 問題
`todai_p.sty`です．
デフォルトでは，１階層の`enumerate`環境はインデントが入らない．
`\item`の後に**文章が入る場合**は
```LaTeX
\begin{enumerate}[label=\Roman*, itemindent=1zw]
  \item ほげほげほげほげほげほげほげほげ...
\end{enumerate}
```
とする．

逆に，問題番号（ネストしたリストアップ）が続く場合は
```LaTeX
\begin{enumerate}[label=\Roman*]
  \item
  \begin{enumerate}[label=\Kakko*]
    \item ほげほげほげほげほげほげほげほげ...
  \end{enumerate}
\end{enumerate}
```
とする．

## 解答用紙
[解答用紙](https://github.com/tetsu-osaka-physics/samples/tree/master/todai_asheet)

# 京都大学
## 問題
`kyodai_p.sty`です．
`\figref`で図を参照する．

## 解答用紙
`kyodai_a.sty`です．

# 大阪大学
## 問題
`handai_p.sty`です．

## 解答用紙
`handi_a.sty`です．
春夏用の`h3_kosyu_test_a.sty`もある．
