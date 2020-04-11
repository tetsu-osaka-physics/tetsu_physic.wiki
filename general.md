# グローバルオプションとか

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
`\section`と`\subsection`で大問と小問構成．`align`環境，`table`環境なら`\choice`で選択肢を出す．`enumerate`環境の場合は`label=\Carabic*`．`\item`に移行中...．

# ラベルと参照
labelとref
ラベルの付け方のルールとか．

# その他細かい話
`,\,`（これはクソローカルルール），`\,[]` `\ ()`，とか．
積分も．
`operatorname`と`\mid`は使うことある？
絶対値は||はダメ．`\mathopen` `\left`にするか`\lvert`．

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
  find . -type f -name '*.tex' | sed 's/tex/pdf/g' | sort | while read line; do; lpr $line; done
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

- プリンターの設定を表示：
  ```sh
  lpoptions -p DocuCentre_V_7080__1a_fa_aa_ -l
  ```
（excelのアレとか解決できそう）

## Inkscape
- `pop.pdf`を`pop.svg`で保存：
  ```sh
  inkscape --export-type=svg -D pop.pdf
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
