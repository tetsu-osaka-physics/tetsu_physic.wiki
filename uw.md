# 使い方
一部で使われていた`\uw`を定義し直したものです．ざっくり言えば，`\uwave`の拡張．
## オプションなし
基本的にはオプションなしです．`\uw{[answer]}`の[answer]の長さが1em未満なら，波線を1emまで広げます（lみたいに細いと波線が出ない）．
## fオプション
`\uw{[answer]}`とした時に，`_{\f{}}`を自動で出力します．今の所は，校内模試の解答でだけ使っています．
もし，復習テストの解答などの途中だけこの機能を使う場合は，始める時に
```LaTeX
\makeatletter
\f@true
\makeatother
```
として，最後に
```LaTeX
\makeatletter
\f@false
\makeatother
```
とします．
