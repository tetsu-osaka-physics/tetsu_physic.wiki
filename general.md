<!-- # ラベルと参照
labelとref
ラベルの付け方のルールとか． -->

# コマンド類
## macOS
先ず，対象の`tex`ファイルがあるディレクトリに移動：
```sh
cd [directory]
```
（対象のフォルダをターミナルにドラッグ・ドロップしたら`[directory]`が勝手に入る）

- 年度変える：
  ```sh
  find . -type f -name '*.tex' -exec sed -i '' -e's/2019年度/2020年度/g' {} \;
  ```

- 全ての`tex`ファイルをコンパイル：
  ```sh
  find . -type f -name '*.tex' -exec latexmk -cd -latex=platex {} \;
  ```

- 全ての（`tex`ファイルと名前が一致する）pdfファイルを印刷：
  ```sh
  find . -type f -name '*.tex' | sed 's/tex/pdf/g' | sort | while read line; do; lpr -o sides=one-sided $line; done
  ```

- 解答用紙だけB4で印刷する：
  ```sh
  find . -type f -name '*.tex' | sed 's/tex/pdf/g' | sort | while read line; do; if [ `echo $line | grep 'asheet'` ]; then; lpr -o sides=one-sided -o media=B4 $line; else; lpr -o sides=one-sided -o media=B5 $line; fi; done
  ```

- サブディレクトリにある`3_asheet`を`4_scoring`にコピペする：
  ```sh
  ls | sort | while read line; do; cp -r $line/3_asheet $line/4_scoring; done
  ```

- `4_scoring`にある`asheet_*.tex`を`scr_*.tex`に変える：
  ```sh
  brew install rename
  find . -type d -name "4_scoring" | sort | while read line; do; rename 's/asheet/scr/g' $line/*.tex; done
  ```

- `4_scoring`にある`asheet_*.pdf`を削除：
  ```sh
  find . -type d -name "4_scoring" | sort | while read line; do; rm $line/asheet_*.pdf; done
  ```

- `scr_*.tex`で置換：
  ```sh
  find . -name "scr_*.tex" -exec sed -i '' -e's/putlabel/putscorelabel/g' {} \;
  find . -name "scr_*.tex" -exec sed -i '' -e's/singleframe/singlescoreframe/g' {} \;
  find . -name "scr_*.tex" -exec sed -i '' -e's/el\*/el/g' {} \;
  find . -name "scr_*.tex" -exec sed -i '' -e's/me\*/me/g' {} \;
  ```

- プリンター名の取得：
  ```sh
  lpstat -e
  ```

- プリンターの設定を表示（DocuCentre_V_7080__OsakaKoushiR_の場合）：
  ```sh
  lpoptions -p DocuCentre_V_7080__OsakaKoushiR_ -l
  ```

- 両面デフォルトの解除（DocuCentre_V_7080__OsakaKoushiR_の場合）：
  ```sh
  lpadmin -p DocuCentre_V_7080__OsakaKoushiR_ -o sides=one-sided
  ```
  一気にやりたければ：
  ```sh
  lpstat -e | while read line; do; lpadmin -p $line -o sides=one-sided; done
  ```

## Inkscape
- `pop.pdf`を`pop.svg`で保存：
  ```sh
  inkscape --export-type=svg -D pop.pdf
  ```

## PDF
### pdfjam
- `asheet.pdf`を90°回転したやつを`asheet_rotated.pdf`として保存（同じ名前にしたら上書きになる）：
  ```sh
  pdfjam --angle 90 --landscape asheet.pdf --outfile asheet_rotated.pdf
  ```
  （`--landscape`で長辺が横，`--no-landscape`で長辺が縦になる）

- `cover.pdf`の１枚目を抜き出して`cover_q.pdf`として保存：
  ```sh
  pdfjam cover.pdf '1' --outfile cover_q.pdf
  ```
  （1〜5, 7枚目の場合は`'1-5, 7'`にする）

- `cover.pdf`を逆順`cover_inv.pdf`として保存：
  ```sh
  pdfjam cover.pdf 'last-1' --outfile cover_inv.pdf
  ```
  （1〜5, 7枚目の場合は`'1-5, 7'`にする）

- `question.pdf`を２枚ずつ並べたレイアウト（２アップ）にする：
  ```sh
  pdfjam --landscape --nup 2x1 question.pdf --outfile question.pdf
  ```
  １枚だけのpdfを２アップすると，２枚目に白紙が入る

- `cover_q.pdf`と`question.pdf`を結合して，`question_comb.pdf`とする：
  ```sh
  pdfjam cover_q.pdf question.pdf --outfile question_comb.pdf
  ```

### gs
サイズが違うpdfの場合は`pdfjam`だと変な感じになったりするので，`gs`使う．
- `cover_q.pdf`と`question.pdf`を結合して，`question_comb.pdf`とする：
  ```sh
  gs -q -dNOPAUSE -dBATCH -sDEVICE=pdfwrite -dAutoRotatePages=/None -sOutputFile=question_comb.pdf cover_q.pdf question.pdf
  ```

### mutool
まずは`mutool`のインストール：
```sh
brew  install mupdf-tools
```
- B4サイズの`comb_b4.pdf`を裁断して，B5サイズの`comb_b5.pdf`にする：
  ```sh
  mutool poster -x 2 comb_b4.pdf comb_b5.pdf
  ```

## Windows
Linux系コマンドを入れたいので，ChocolateyGetあたりを入れる．
PowerShellを管理者で実行：
```ps1
Set-ExecutionPolicy RemoteSigned
Install-PackageProvider ChocolateyGet
```
sed入れとく：
```ps1
Install-Package sed
```

- 置換：
  ```Batchfile
  dir /s /b | find ".tex" | sort > temp_texs.txt
  for /f "usebackq" %a in ("temp_texs.txt") do (sed -i s/2019年度/2020年度/g %a)
  ```

- 全コンパイル：
  ```Batchfile
  dir /s /b | find ".tex" | sort > temp_texs.txt
  for /f "usebackq" %a in ("temp_texs.txt") do (latexmk -cd -latex=platex %a)
  ```

# ちょっとしたやつ
## n-upする
```LaTeX
\documentclass[b4paper, papersize, landscape, dvipdfmx]{jsarticle}
\usepackage{pdfpages}
\begin{document}
\includepdf[nup=2x1,pages=-]{./1_problem/problem.pdf}
\newpage
\includepdf[nup=2x1,pages=-]{./2_answer/answer.pdf}
\end{document}
```
みたいなのを`1_problem`とか`2_answer`があるディレクトリに作る．

<!-- # グローバルオプションとか

## 高２
### 演習冊子問題
（h2_ensyu_p.sty）
`\section{hoge}`とすると，目次が作られます．
### 演習冊子解答
（h2_ensyu_s.sty）
特になし
### 校内模試問題
（exam_p.sty）
`\section{[dist]}`とすると，左ヘッダに大問，右ヘッダに配点が表示されます（[dist]は数字）．
### 校内模試解答
（exam_s.sty）
解答一覧のテーブル用に，`\f{}`コマンドを変えてあります．
### 復習テスト問題
（h2a_rt_p.sty）
`\section{[dist]}`とすると，本文中に大問と配点が表示されます（[dist]は数字）．
### 復習テスト解答
（h2a_rt_s.sty）
特になし
### 確認問題問題
（h2b_c_p.sty）
`maketitle`です．
### 確認問題確認
（h2b_c_s.sty）
`maketitle`です．

## 高３
### センター演習問題（h3_center_p.sty）
`\section`と`\subsection`で大問と小問構成．`align`環境，`table`環境なら`\choice`で選択肢を出す．`enumerate`環境の場合は`label=\Carabic*`．`\item`に移行中...． -->

# その他細かい話
`,\,`（これはクソローカルルール），`\,[]` `\ ()`，とか．
積分も．
`operatorname`と`\mid`は使うことある？
絶対値は||はダメ．`\mathopen` `\left`にするか`\lvert`．

[参考](http://www.math.kobe-u.ac.jp/HOME/kodama/tips-latex-math-margin.html)

普通の文字：`\mathord{}`
単項演算子：`\mathop{}`
二項演算子：`\mathbin{}`
関係演算子：`\mathrel{}`
開き括弧：`\mathopen{}` `\mathclose{}`
句読点：`\mathpunct{}`
部分数式：`{}`

```LaTeX
$A=B$
$A{=}B$
$A\mathord{=}B$
$A\mathrel{=}B$
```
例えば，p-V図．$p-V$だと，pからVを引く演算だと解釈されるので，p, -, Vの間に空白が入る．-は演算子ではなく，ただの文字なので，`$p\mathord{-}V$`にすると見栄えが良い．
