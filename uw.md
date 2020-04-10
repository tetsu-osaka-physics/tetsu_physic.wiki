`\uw{[answer]}`の[answer]の長さが1em未満なら，波線を1emまで広げます（lみたいに細いと波線が出ない）．
# fオプション
プリアンブルで
```LaTeX
\documentclass[..., f, nobox,...]{jsarticle}
```
とすれば`\uw{[answer]}`とした時に，`_{\f{}}`を自動で出力します．

途中だけこの機能を使う場合は，開始時に
```LaTeX
\ftrue
```
として，終了時に
```LaTeX
\ffalse
```
とします．
