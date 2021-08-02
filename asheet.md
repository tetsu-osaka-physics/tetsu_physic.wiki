1. [H2](#H2)
2. [H3](#H3)
3. [Score](#Score)
4. [Samples](#Samples)

# H2
`\usepackage{h2_rt_asheet}`を使う．

## スタイルの指定
`\fstyle{}`若しくは`\defstyle{}`を使う．`\section{}`の後に指定する．

|fstyleの型|ラベル|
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

## コマンド類
得点以外のコマンドは全て`tikzpicture`環境の中で使います！
### 解答欄を１つ描く
幅が`<width>`，高さが`<height>`の解答欄を描く：
```LaTeX
\singleframe[<height>]{<width>}
```
#### 高さ
高さはデフォルトで60ptなので次の記述でも可：
```LaTeX
\singleframe{<width>}
```
- この場合，60ptの解答欄ができます．
- 以下のコマンドでも，`[<height>]`を省略した場合は高さが60ptになります！

#### 幅
- `<width>`を`/<int>`にすれば，`<int>`で分割した長さになります．
- `\singleframe{/2}`だと，`\ansframes{2}`と同じ長さの枠が１つできます．
- `\singleframe*`とか`\singlescoreframe`でも同じ．

### 解答欄の中に文字を入れる
`$x=$`みたいな文字列`<str>`を入れたい時：
```LaTeX
\singleframe*[<height>]{<width>}{<str>}
```
文字を右側に出す場合（単位とか）は`\singleframe**`にする：
```LaTeX
\singleframe**[<height>]{<width>}{<str>}
```
図を入れる場合も似た様な感じ：
```LaTeX
\singleframe*[<height>]{<width>}{\includegraphics[height=...]{hoge.pdf}}
```

### 改行
```LaTeX
\flushframe
```

### 複数の解答欄を一気に作る
```LaTeX
\ansframes[<height>]{<int>}
```
- `<int>`の数だけ，紙幅全部使って解答欄が作られる．
- `\ansframes`の後は自動で改行されるので`\flushframe`は不要．

### 解答欄を均等分割する
１つの解答欄を均等分割する場合は
```LaTeX
\divideframes[<height>]{<int>}{<width>}
```
- `<width>`を`<int>`で割った値が一つの解答欄の幅になります．
- `<width>`は`/<int>`でも可（`\singleframe`とかと同じ）．

### 解答欄を分割する
```LaTeX
\setputparam[<height>]{<int>}{<width>}
\putlabel{<width>}{<str>}
```
- `\setputparam`で（高さ：`<height>`），分割個数：`<int>`，全体の幅：`<width>`を指定．
- `\setputparam`の`<width>`は`/<int>`でも可（`\singleframe`と同じ挙動）
- `\putlabel`で分割した部分の幅，分割した部分の左上に入れる文字を指定（`<int>`の数だけ入れること！）．
- `\putlabel`の`<width>`は`/<int>`でも可（`\setputparam`で指定した長さを`<int>`で分割する．）

`<str2>`を左側に出す場合（`$x=$`とか）：
```LaTeX
\putlabel*{<width>}{<str1>}{<str2>}
```
`<str2>`を右側に出す場合（単位とか）：
```LaTeX
\putlabel**{<width>}{<str1>}{<str2>}
```

解答欄の番号を出さない場合は：
```LaTeX
\setputparam*[<height>]{<int>}{<width>}
```

### 解答欄の別カウントを開始する
例えば，(1)で(a)(b)(c)みたいに答える物が複数ある場合．

別カウントを開始する：
```LaTeX
\ansfnest[<height>]{<str>}
```
`<str>`は`\fstyle`と同じ．前述の例だと`\ansfnest{Kalpha}`．
カウントを引き継ぎたい時は
```LaTeX
\ansfnest*[<height>]{<str>}
```

カウントを終了する：
```LaTeX
\ansfunnest
```

### 得点
```LaTeX
\score{<int>}
\score*{<int>}
\inscore{<int>}
```
`\score*`は`\vfill`しない．
`\inscore`は`tikzpicture`環境中で使える．

## デフォルト値
いくつかのデフォルト値はユーザー変更が可能．
- `\defaultheight`：デフォルトの高さ．
- `\indexlen`：解答欄の番号がでる部分の長さ
- `\frameXinterval`：解答欄の横方向の間隔
- `\frameYinterval`：解答欄の縦方向の間隔

# H3
`\usepackage{h3_rt_asheet}`を使う．

## tokenの指定
```LaTeX
\testnum{1}
\acyear{2020}
\classname{B}
\testname{復習テスト}
```

## コマンド類
コマンドは全て`tikzpicture`環境の中で使います！

### 解答欄の描画
第`<str>`問の解答欄を作る：
```LaTeX
\fullframe{<str>}
```
`<str>`は全角数字．

### 図の挿入
```LaTeX
\putfig[<int>]{<str>}{\includegraphics[height=...]{hoge.pdf}}
```
- `<str`は問題番号（`\ajKakko{1}`とか）．
- `<int>`の部分は，次のような感じ：

<table>
  <tr>
    <td>1</td>
    <td>2</td>
  </tr>
  <tr>
    <td>3</td>
    <td>4</td>
  </tr>
  <tr>
    <td>5</td>
    <td>6</td>
  </tr>
</table>

`[<int>]`を省略すれば`[6]`（つまり右下）になる．

# Score
高２復テの講師用配点．
## コマンド類
### 解答・配点
```LaTeX
\singlescoreframe[<height>]{<width>}{<answer>}{<score>}
```
- `{<answer>}`が中央に，`{<score>}`が右下に出力される．
- `<width>`は`/<int>`でも可．
- `\ansframes`は使えません．`singlescoreframe`を並べてください．
- 改行する場合は`\shortstack[l]{hoge\\fuga}`．
- `\singlescoreframe*`にすると得点が白黒反転になる．

### 分割の場合
```LaTeX
\setputparam[<height>]{<int>}{<width>}
\putscorelabel{<width>}{<str>}{<answer>}{<score>}
```
- `\setputparam`の後に使う．`{<answer>}`が中央に，`{<score>}`が右下に出力される．
- `<width>`は`/<int>`でも可（解答用紙と同じ挙動）．
- `\putscorelabel*`にすると得点が白黒反転になる．

# Smaples
## 高２
```LaTeX
\begin{tikzpicture}
  \singleframe{60pt} % {枠の幅}
  \singleframe[20pt]{/2} % [枠の高さ]{枠の幅：2分割の長さ}
  \flushframe % 改行
  \singleframe*{60pt}{$x=$} % [枠の高さ]{枠の幅}{メッセージ}；メッセージ入り
  \singleframe**{60pt}{[N]} % [枠の高さ]{枠の幅}{メッセージ}；メッセージ入り（右側出力）
  \flushframe
  \singleframe*[6cm]{11cm}{\includegraphics[height=5.5cm]{asheet-fig3-1.pdf}}
  \flushframe
  \ansframes{3} % {枠の数}；複数の同じ幅のやつを出力（自動改行）
  \ansframes[50pt]{3} % [枠の高さ]{枠の数}
  % 回答欄を均等分割
  \divideframes{2}{120pt} %[枠の高さ]{分割数}{全体の幅}
  % ここまで
  \flushframe
  % 回答欄を分割してラベル付
  \setputparam[50pt]{3}{200pt} % [枠の高さ]{分割個数}{全体の幅}
  \putlabel{40pt}{向き} %{枠の幅}{ラベル}
  \putlabel*{100pt}{運動方程式}{$ma=$} %{枠の幅}{ラベル}{メッセージ}；メッセージ入り（左側出力）
  \putlabel**{60pt}{大きさ}{[N]} %{枠の幅}{ラベル}{メッセージ}；メッセージ入り（右側出力）
  % ここまで
  \flushframe
  % 回答欄を分割してラベル付
  \setputparam[50pt]{3}{/1} % [枠の高さ]{分割個数}{全体の幅}
  \putlabel{/4}{向き} %{枠の幅}{ラベル}
  \putlabel*{/2}{運動方程式}{$ma=$} %{枠の幅}{ラベル}{メッセージ}；メッセージ入り（左側出力）
  \putlabel**{/4}{大きさ}{[N]} %{枠の幅}{ラベル}{メッセージ}；メッセージ入り（右側出力）
  % ここまで
\end{tikzpicture}

\score{25}

\newpage

\section{}

\fstyle{Kakko}

\begin{tikzpicture}
  % 解答欄を分割してラベル付，改行
  \setputparam[50pt]{3}{350pt}
  \putlabel{70pt}{向き}
  \putlabel*{180pt}{運動方程式}{$m\dfrac{d^2x}{dt^2}=$}
  \putlabel**{100pt}{大きさ}{[N]}
  \flushframe
  \setputparam*[50pt]{1}{350pt} % [枠の高さ]{分割個数}{全体の幅}（番号なし）
  \putlabel*{350pt}{力学的エネルギー保存則}{}
  % ここまで
  \flushframe
  \ansfnest{Maru} % ラベル変更（\fstyleと同じ形式）
  \ansframes{3}
  \ansframes{3}
  \funnest % これで戻る
  \ansframes{3}
  \ansframes{3}
\end{tikzpicture}

\score{25}
```

## 高３
```LaTeX
\testnum{1}
\acyear{2020}
\classname{B}
\testname{復習テスト}

\begin{tikzpicture}
  \fullframe{１}
\end{tikzpicture}

\newpage

\begin{tikzpicture}
  \fullframe{２}
  \putfig[3]{\ajMaru{1}}{\includegraphics[height=6cm]{fig.pdf}}
\end{tikzpicture}
```
