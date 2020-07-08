# 校内模試の作成について
丸尾さんブチギレのアレ。そのうち体裁整えます．

## サンプル
- [問題](https://github.com/tetsu-osaka-physics/samples/blob/master/exam_p/exam_p.tex)のサンプル
- [解答](https://github.com/tetsu-osaka-physics/samples/blob/master/exam_s/exam_s.tex)のサンプル

## 番号付け
以下のように指定します：

| 大問 | ラベル |
| :------------- | :------------- |
| 第１問 | `Kalpha`と`Kakko` |
| 第２問 | `KHira` |
| 第３問 | `KKata` |

## 図について
- svgも保存する（pdfだと文字化けの危険性があるため）
- 図の名前は`fig1A_1.pdf`という形で統一（にします，校内模試では）
- 図中の文字は，個別に大きさを変更しない。まとめて大きさをいじってください。
- figure環境を使う
  ```LaTeX
  \begin{figure}[ht]
    \centering
    \includegraphics[scale=1]{fig2A_1.pdf}
    \caption{}
    \label{2A.1}
  \end{figure}
  ```
- 問題文中の「図１」などは`図\ref{2A.1}`のようにかく
- 図に文字を入れる際は，文字の大きさは変えずに**図の大きさを変更**する．
- 詳しくは[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/About-Figures#LaTeX)見て．

## 数式について
- **数式はデフォルトで丸数字が出る！**
  [これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/eqnum_extended)見て．
  `align*`環境にして`\quad\cdots\maru{1}`とか書くのはクソ．
- 別行立て数式`\[...\]`は，連続させない．`align`環境か，`gather`環境を使う
- `align`環境は，基本的に頭を揃える：
  ```LaTeX
  \begin{align}
    & ... \\
    & ...
  \end{align}
  ```
  講評の時とかもなんか怒られる。`=`で揃えたい気持ちもわかる
- `\Delta`じゃなくて，`\varDelta`．こっちをよく使います。打つのがめんどくさければ，後で置換でもいいです。
- 下付き文字に，本文中でローマン体のアルファベット（物体Aとか）を添字にする場合（物体Aの速度`v_A`とか）は`$_\text{A}$`にする．
  逆に，本文中で斜体の場合は，添字にするときも斜体．
- 文字指定「`$m,g,l$`を用いて」など，半角文字が続く時には`$m,\,g,\,l$`とする。全角の「，」を使うとやたら開くのと，打つのもしんどい。
- `$x_1^2$`など，下付き文字のn乗は，`${x_1}^2$`もしくは`x_1{}^2`とする．n乗の位置がずれます。
- 細かい話は[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/general#その他細かい話)見て

## 問題文と解答の打ち方について
- `\noindent`は基本使わない．`enumerate`環境にいれましょう．
- `\item`の後ろに全角空白入れるか問題．個人的にはいれたい。
  （校内模試では開ける方針でいきます．空白開ける方法は[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/enumitem_extended#インデントについて)）
- 答えは基本的に`\dfrac`を使う．答えとしてまとめた時に，`\frac`のままだと小さくなる．
- 「(1)より」などの形では，`\ref{}`を使う
  ```LaTeX
  \begin{enumerate}[label=実験\roman*：, \ref=実験\roman*]
    \item a\label{q2A.1}
    \item b
    \item c\label{q2A.3}
  \end{enumerate}
  ```
  詳しくは[これ](https://github.com/tetsu-osaka-physics/tetsu_physic/wiki/enumitem_extended#ラベル付けと参照)
- ヘッダーの第１問20点みたいなやつを消したい時には，
  ```LaTeX
  \lhead{}\rhead{}
  ```
  をページの初めにつけてください。
- 解答で`\ajMaru{1}`に波線引く場合は，`\uw{\protect\ajMaru{1}...}`みたいにする必要があります．
