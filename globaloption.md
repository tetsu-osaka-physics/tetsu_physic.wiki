グローバルオプションも書く．

# 高２のスタイルファイル
## 高２共通
### 演習冊子問題（h2_ensyu_p.sty）
`\section{hoge}`とすると，目次が作られます．
### 演習冊子解答（h2_ensyu_s.sty）
特になし
### 校内模試問題（exam_p.sty）
`\section{[dist]}`とすると，左ヘッダに大問，右ヘッダに配点が表示されます（[dist]は数字）．
### 校内模試解答（exam_s.sty）
解答一覧のテーブル用に，`\f{}`コマンドを変えてあります．
## 高２A
### 復習テスト問題（h2a_rt_p.sty）
`\section{[dist]}`とすると，本文中に大問と配点が表示されます（[dist]は数字）．
### 復習テスト解答（h2a_rt_s.sty）
特になし
## 高２B
### 復習テスト問題（h2b_rt_p.sty）
高２Aと同じ．
### 復習テスト解答（h2b_rt_s.sty）
高２Aと同じ．
### 確認問題問題（h2b_c_p.sty）
`maketitle`です．
### 確認問題確認（h2b_c_s.sty）
`maketitle`です．

# 高３のスタイルファイル
## 高３共通
### センター演習問題（h3_center_p.sty）
`\section`と`\subsection`で大問と小問構成．`align`環境，`table`環境なら`\choice`で選択肢を出す．`enumerate`環境の場合は`label=\Carabic*`．`\item`に移行中...．
## 高３A
把握しないです．
## 高３B
準備中
