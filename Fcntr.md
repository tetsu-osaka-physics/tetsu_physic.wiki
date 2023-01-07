# fstyle
まずは四角の中に表示するものを選びます．基本的に`\section{}`で大問を定めた次に書けばいいでしょう．
```LaTeX
\fstyle{<str>}
```
`enumitem_extended.sty`でのラベルと名前は同じです．

|fstyleの引数|ラベル|
|:--:|:--:|
|`arabic`|半角数字|
|`Carabic`|縦長の丸数字（マークシート）|
|`Alph`|アルファベット大文字|
|`alph`|アルファベット小文字|
|`Roman`|ローマ数字大文字|
|`roman`|ローマ数字小文字|
|`Kakko`|括弧附数字|
|`KAlph`|括弧附アルファベット大文字|
|`Kalph`|括弧附アルファベット小文字|
|`KRoman`|括弧附ローマ数字大文字|
|`Kroman`|括弧附ローマ数字小文字|
|`Maru`|丸数字|
|`KHira`|括弧附50音順ひらがな|
|`KKata`|括弧附50音順カタカナ|
|`ksuji`|漢数字|
|`Combarabic`|全角半角数字（９以下は全角）|
|`iHira`|伊呂波ひらがな|
|`iKata`|伊呂波カタカナ|
|`Hira`|50音順ひらがな|
|`Kata`|50音順カタカナ|
|`KHiroha`|括弧附伊呂波ひらがな|
|`KKiroha`|括弧附伊呂波カタカナ|
|`Wdate`|毎週日付|

新しいスタイルを作りたい場合は`\defstyle`を使う．
```LaTeX
\defstyle{<command name>}{<command>}
```
`<command name>`にスタイルの名前，`<command>`に中身を書く（`enumerate`環境での`label`と同じ）．

例えば，`qCombarabic`って名前で問１みたいなのを作りたければ
```LaTeX
\defstyle{qCombarabic}{問\Combarabic*}
```

問（太字）を書く場合は
```LaTeX
\fstyle{\endcsname\bfseries 問\csname Combarabic}
```
とする．

# f
`\f{}`と打てば`fstyle`の形式で自動的に番号が出ます．今回は`fstyle`を`Maru`にしているので，
```LaTeX
\f{}\f{}\f{}
```
だと，①，②，③を四角で囲んだものが出力されます．また，全角スペースを引数にとる場合
```LaTeX
\f{　}
```
だと何も入っていない四角が出ます．「`\f{　}`に当てはまるものを答えよ」みたいに使います．さらに，
```LaTeX
\f{4}
```
などのように引数が数字ならば，fstyleの形式で引数を出力をします．「`\f{4}`は後ろの選択肢から選べ」みたいに使います．

```LaTeX
\f*{1}
```
とすれば箱と前後のスペース無しになります．

## noboxオプション
`\documentclass[nobox]`にすれば`\f{}`系コマンドは箱がつかないようになります．
例えば`\fstyle{Kakko}`で`\f{}\f{}\f{}`とすれば⑴⑵⑶となります．主に校内模試の解答用の表組みなど．

## 別のカウントを開始する場合
例えば，新しく`Kakko`でカウントを始めたい場合は開始時に
```LaTeX
\fnest{Kakko}
```
とする．ネストの番号を引き継ぎたい時は
```LaTeX
\fnest*{Kakko}
```
終わる時は
```LaTeX
\funnest
```

# ff
解答が既出の場合は`\ff`コマンドを使うのは従来と同じです．まず，
```LaTeX
\ff{5}
```
のように引数が数字ならば`fstyle`の形式で出力されます．「`\ff{5}`を代入して，」みたいに使います．また，先程と同様に
```LaTeX
\ff{　}
```
引数が全角スペースの場合は何も入っていない二重四角ができます．「ただし，`\ff{　}`は既出のものを表す．」みたいに使います．
