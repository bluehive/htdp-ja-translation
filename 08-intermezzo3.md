<!-- 個人学習用 AI 意訳（非公式）。原文: extracted/original_markdown_08_i3-4.md -->
<!-- コードフェンスは英語原本と一致。ただし、抽出で改行や空白が崩れた箇所は公式 HTML に合わせて復元。 -->

## Intermezzo 3: Scope and Abstraction（スコープと抽象化）

### 目次 (Contents)

- スコープ (Scope)
- ISL の for ループ (ISL for Loops)
- パターンマッチング (Pattern Matching)

前の部では、`local` と `lambda` を非公式な形で説明するだけで済ませました。しかし、このような抽象化の仕組みを導入するには、議論を円滑にするための用語がもっと必要です。特に、プログラムの中の領域を区切り、変数の特定の使われ方を指し示すための言葉が必要になります。

この Intermezzo は、新しい用語、つまりスコープ、束縛変数、被束縛変数を定義する節から始まります。そして、この新しい道具立てをすぐに使って、プログラミング言語によく見られる2つの抽象化の仕組み、`for` ループとパターンマッチングを紹介します。前者は `map`、`build-list`、`andmap` などの関数の代わりになるものです。後者は、本書の最初の3つの部の関数に出てくる条件式を抽象化するものです。どちらも、関数を定義するだけでなく、まったく新しい言語の構文要素を作ることが必要で、プログラマが普通は自分で設計して語彙に加えられるものではありません。

## スコープ (Scope)

次の2つの定義を考えましょう。

```racket
(define (f x) (+ (* x x) 25))
(define (g x) (+ (f (+ x 1)) (f (- x 1))))
```

`f` の中の `x` の出現は、`g` の定義の中の `x` の出現とはまったく無関係であることは明らかです。色付きの出現を `y` にそろえて置き換えても、関数はまったく同じ結果を計算します。要するに、色付きの `x` の出現は `f` の定義の内側でだけ意味をもち、それ以外の場所では意味をもちません。

同時に、`f` の中の最初の `x` の出現は、ほかの出現とは違います。`(f n)` を評価すると、`f` の出現はまるごと消え、`x` の出現は `n` に置き換えられます。この2種類の変数の出現を区別するために、関数ヘッダにある `x` を **束縛出現 (binding occurrence)**、関数本体にある `x` を **被束縛出現 (bound occurrence)** と呼びます。また、`x` の束縛出現は `f` の本体にある `x` のすべての出現を束縛する、とも言います。実際、プログラミング言語を研究する人たちは、束縛出現が有効な領域に名前までつけていて、それを **レキシカルスコープ (lexical scope)** と呼びます。

`f` と `g` の定義は、`f` と `g` という2つの名前も束縛します。そのスコープは **トップレベルスコープ (top-level scope)** と呼ばれます。スコープは入れ子になるものと考えるからです（下を見てください）。

**自由出現 (free occurrence)** という用語は、束縛出現をもたない変数に当てはまります。これは定義のない名前、つまり、言語もそのティーチパックもプログラムも、何の値とも結びつけていない名前です。たとえば、上のプログラムだけを定義領域に置いて実行し、対話領域のプロンプトで `f`、`g`、`x` を入力すると、最初の2つは定義されていて、最後のひとつは定義されていないことがわかります。

```racket
> f
f
> g
g
> x
x:this variable is not defined
```

レキシカルスコープの説明からは、`f` の定義を次のように図で表すことが思い浮かびます。

> **注 (Note):** DrRacket の「Check Syntax」機能は、このような図を描きます。

> [image: pict_129.png]

トップレベルスコープの矢印の図は次のようになります。

> [image: pict_130.png]

`f` のスコープには、その定義の上にあるものも下にあるものも、すべての定義が含まれることに注意してください。最初の出現の上にある黒丸は、それが束縛出現であることを示します。束縛出現から被束縛出現へ向かう矢印は、値の流れを表します。束縛出現の値がわかると、被束縛出現はそこから値を受け取ります。

同じように、これらの図は名前の付け替えがどう働くかも説明します。関数のパラメータの名前を変えたいときは、スコープ内のすべての被束縛出現を探して置き換えます。たとえば、上のプログラムで `f` の `x` を `y` に付け替えるなら、

```racket
(define (f x) (+ (* x x) 25))
(define (g x) (+ (f (+ x 1)) (f (- x 1))))
```

のうち変わるのは `x` の2か所だけで、

```racket
(define (f y) (+ (* y y) 25))
(define (g x) (+ (f (+ x 1)) (f (- x 1))))
```

になります。

**練習問題 300 (Exercise 300).** 次は、単純な ISL+ のプログラムです。

```racket
(define (p1 x y)
  (+ (* x y)
     (+ (* 2 x)
        (+ (* 2 y) 22))))

(define (p2 x)
  (+ (* 55 x) (+ x 11)))

(define (p3 x)
  (+ (p1 x 0)
     (+ (p1 x 1) (p2 x))))
```

`p1` のパラメータ `x` から、そのすべての被束縛出現へ矢印を引きなさい。`p1` から、`p1` のすべての被束縛出現へ矢印を引きなさい。結果を DrRacket の *CHECK SYNTAX* 機能で確かめなさい。

トップレベルの関数定義とは対照的に、`local` の中の定義のスコープは限られています。具体的には、`local` の定義のスコープは、その `local` 式そのものです。`local` 式の中にある補助関数 `f` の定義を考えてみましょう。この定義は、`local` 式の内側にあるすべての出現を束縛しますが、外側にある出現は束縛しません。

> [image: pict_131.png]

`local` の外側にある2つの出現は、`local` の中の `f` の定義に束縛されません。いつもと同じく、関数定義のパラメータは、ローカルであってもなくても、その関数の本体の中でだけ束縛されます。

関数名や関数パラメータのスコープはテキスト上の領域なので、スコープを示すのに箱の図を描く人もいます。より正確には、パラメータについては、関数の本体のまわりに箱を描きます。

> [image: pict_132.png]

`local` の場合は、式全体のまわりに箱を描きます。

> [image: pict_133.png]

この例では、箱は `f` と `g` の定義のスコープを表しています。

スコープのまわりに箱を描けば、`local` 式の中で関数名を再利用するとはどういうことかも、簡単に理解できます。

> [image: pict_134.png]

灰色の箱は `f` の内側の定義のスコープを表し、白い箱は `f` の外側の定義のスコープです。したがって、灰色の箱の中にある `f` の出現はすべて内側の `local` を指し、白い箱の中から灰色の箱を除いた部分にある出現はすべて、外側の `local` の定義を指します。言い換えれば、灰色の箱は、外側の `f` の定義のスコープに空いた穴です。

パラメータの定義のスコープにも、穴ができることがあります。

> [image: pict_135.png]

この関数では、パラメータ `x` が `f` と `g` の2か所で使われています。そのため、後者のスコープは、前者のスコープの穴になります。

一般に、同じ名前が関数の中に複数回現れるとき、対応するスコープを表す箱が重なることはありません。箱が互いの内側に入れ子になる場合もあり、そこから穴が生まれます。それでも、図はいつも、小さくなっていく箱の入れ子の階層になります。

**図105 (Figure 105): 練習問題 301 のためのレキシカルスコープの輪郭の描画**

```
+-------------------------------------------------------------+
| Figure 105: Drawing lexical scope contours for exercise 301 |
|                                                             |
| (define (insertion-sort alon)                               |
|   (local ((define (sort alon)                               |
|             (cond                                           |
|               [(empty? alon) '()]                           |
|               [else                                         |
|                (add (first alon) (sort (rest alon)))]))     |
|           (define (add an alon)                             |
|             (cond                                           |
|               [(empty? alon) (list an)]                     |
|               [else                                         |
|                (cond                                        |
|                  [(> an (first alon)) (cons an alon)]       |
|                  [else (cons (first alon)                   |
|                              (add an (rest alon)))])])))    |
|     (sort alon)))                                           |
+-------------------------------------------------------------+
```

**練習問題 301 (Exercise 301).** 図105の `sort` と `alon` の各束縛出現について、そのスコープのまわりに箱を描きなさい。次に、`sort` の各出現から、対応する束縛出現へ矢印を引きなさい。そのうえで、図106の変種についても同じ作業を繰り返しなさい。2つの関数は、名前以外に違いがあるでしょうか。

**図106 (Figure 106): 練習問題 301 のためのレキシカルスコープの輪郭の描画（バージョン2）**

```
+-------------------------------------------------------------------------+
| Figure 106: Drawing lexical scope contours for exercise 301 (version 2) |
|                                                                         |
| (define (sort alon)                                                     |
|   (local ((define (sort alon)                                           |
|             (cond                                                       |
|               [(empty? alon) '()]                                       |
|               [else                                                     |
|                (add (first alon) (sort (rest alon)))]))                 |
|           (define (add an alon)                                         |
|             (cond                                                       |
|               [(empty? alon) (list an)]                                 |
|               [else                                                     |
|                 (cond                                                   |
|                   [(> an (first alon)) (cons an alon)]                  |
|                   [else (cons (first alon)                              |
|                               (add an (rest alon)))])])))               |
|     (sort alon)))                                                       |
+-------------------------------------------------------------------------+
```

**練習問題 302 (Exercise 302).** 変数の各出現は、その束縛出現から値を受け取るということを思い出してください。次の定義を考えます。

```racket
(define x (cons 1 x))
```

色付きの `x` の出現は、どこで束縛されているでしょうか。この定義は関数定義ではなく定数定義なので、右辺をすぐに評価する必要があります。私たちの規則に従うと、右辺の値は何になるべきでしょうか。

「Functions from lambda（lambda から生まれる関数）」で説明したとおり、`lambda` 式は `local` 式の略記にすぎません。つまり、`a-new-name` が `exp` の中に現れないなら、

```racket
(lambda (x-1 ...  x-n) exp)
```

は、

```racket
(local ((define (a-new-name x-1 ... x-n) exp))
  a-new-name)
```

の略記です。この略記の説明から、

```racket
(lambda (x-1 ...  x-n) exp)
```

は `x-1`, ..., `x-n` を束縛出現として導入し、パラメータのスコープは `exp` であることがわかります。たとえば次のとおりです。

> [image: pict_136.png]

もちろん、`exp` がさらに別の束縛構文（たとえば入れ子の `local` 式）を含んでいれば、変数のスコープに穴ができることがあります。

**練習問題 303 (Exercise 303).** 次の3つの `lambda` 式のそれぞれについて、色付きの `x` の出現から、その束縛出現へ矢印を引きなさい。

1. `(lambda (x y) (+ x (* x y)))`
2. `(lambda (x y) (+ x (local ((define x (* y y))) (+ (* 3 x) (/ 1 x)))))`
3. `(lambda (x y) (+ x ((lambda (x) (+ (* 3 x) (/ 1 x))) (* y y))))`

また、色付きの各 `x` のスコープに箱を描き、必要に応じてスコープの穴も描きなさい。

## ISL の for ループ (ISL for Loops)

「Abstraction（抽象化）」はその言葉こそ使っていませんが、ループを導入しています。抽象的に言えば、ループは複合データをたどり、一度にひとつずつ要素を処理します。その過程で、ループはデータを合成もします。たとえば、`map` はリストをたどり、各項目に関数を適用し、結果をリストに集めます。同様に、`build-list` は自然数の先行者の列（0 から `(- n 1)` まで）を列挙し、そのそれぞれを何らかの値に写像し、やはり結果をリストに集めます。

> **注 (Note):** 定義領域に `(require 2htdp/abstraction)` を加えるか、「言語」メニューから「ティーチパックを追加」を選び、「インストール済み HtDP/2e ティーチパック」メニューから abstraction を選んでください。

ISL+ のループは、従来の言語のループとは2つの点で違います。第一に、従来のループは新しいデータを直接作りません。これに対して、`map` や `build-list` のような抽象化は、たどった結果から新しいデータを計算することが主眼です。第二に、従来の言語はしばしば決まった数のループしか提供しませんが、ISL+ のプログラマは必要に応じて新しいループを定義します。別の言い方をすると、従来の言語は、ループを `local` や `cond` に似た構文要素として捉えており、それを導入するには、語彙、文法、スコープ、意味についての詳しい説明が必要です。

構文要素としてのループには、前の部の関数によるループに比べて、2つの利点があります。一方では、ループの形が、関数の合成よりも意図を直接的に示す傾向があります。他方では、言語の実装は、構文的なループを、関数によるループよりも高速なコンピュータ向けの命令に翻訳するのが普通です。そのため、関数や関数合成を重視する関数型プログラミング言語でも、構文的なループを提供することはよくあります。

この節では、ISL+ のいわゆる `for` ループを紹介します。目的は、従来のループを言語の構成要素としてどう考えるかを示し、抽象化を使って作ったプログラムがループを使ってどう書けるかを示すことです。図107は、選んだ `for` ループの文法を、「Intermezzo 1: Beginning Student Language」の BSL の文法の拡張として書き出したものです。ループはすべて式であり、あらゆる複合構文と同じようにキーワードが付きます。キーワードのあとに、括弧で囲まれた、いわゆる内包節 (comprehension clause) の並びと、ひとつの式が続きます。節は、いわゆるループ変数 (loop variable) を導入し、最後の式がループ本体 (loop body) です。

**図107 (Figure 107): for ループで拡張した ISL+**

```
+-------------------------------------------------------------+
| Figure 107: ISL+ extended with for loops                    |
|                                                             |
| +--------+--+---+--+--------------------------------------+ |
| | expr   |  | = |  |...                                  | |
| +--------+--+---+--+--------------------------------------+ |
| |        |  | | |  | (for/list (clause clause...) expr)  | |
| |        |  | | |  | (for*/list (clause clause...) expr) | |
| |        |  | | |  | (for/and (clause clause...) expr)   | |
| |        |  | | |  | (for*/and (clause clause...) expr)  | |
| |        |  | | |  | (for/or (clause clause...) expr)    | |
| |        |  | | |  | (for*/or (clause clause...) expr)   | |
| |        |  | | |  | (for/sum (clause clause...) expr)   | |
| |        |  | | |  | (for*/sum (clause clause...) expr)  | |
| |        |  | | |  | (for/product (clause clause...) ex… | |
| |        |  | | |  | (for*/product (clause clause...) e… | |
| |        |  | | |  | (for/string (clause clause...) exp… | |
| |        |  | | |  | (for*/string (clause clause...) ex… | |
| | clause |  | = |  | [variable expr]                      | |
| +--------+--+---+--+--------------------------------------+ |
+-------------------------------------------------------------+
```

文法をざっと見ただけでも、12 個のループ構文が6組のペアになっていることがわかります。`list`、`and`、`or`、`sum`、`product`、`string` のそれぞれに、`for` と `for*` の版があります。すべての `for` ループは、節の変数を本体の中で束縛します。`for*` の版は、あとに続く節の中でも変数を束縛します。次の、ほとんど同じ2つのコード片は、この2つのスコープの規則の違いを示します。

> **注 (Note):** Racket のこれらのループの版には、ここで紹介するよりも多くの機能があり、言語にはこれ以外にもはるかに多くのループがあります。

> [image: pict_137.png] [image: pict_138.png]

構文上の違いは、左が `for/list`、右が `for*/list` を使っていることです。スコープの面では、矢印が示すように、2つは大きく異なります。どちらのコード片もループ変数 `width` と `height` を導入しますが、左は `height` の初期値に外部で定義された変数を使い、右は最初のループ変数を使っています。

意味の面では、`for/list` 式は、節の中の式を評価して値の列を生成します。節の式が評価されて

- リストになるなら、その項目が列の値になります。
- 自然数 n になるなら、列は 0, 1, ..., `(- n 1)` になります。
- 文字列になるなら、その1文字の文字列が列の項目になります。

次に、`for/list` は、ループ変数を、生成された列の値に順に束縛しながら、ループ本体を評価します。最後に、本体の値をリストに集めます。`for/list` 式の評価は、最も短い列が尽きたところで止まります。

**用語 (Terminology)** ループ本体の1回の評価を、**反復 (iteration)** と呼びます。同様に、ループはループ変数の値に対して反復する (iterate) と言います。

この説明に基づけば、0 から 9 までのリストは簡単に生成できます。

```racket
> (for/list ([i 10])
    i)
(list 0 1 2 3 4 5 6 7 8 9)
```

これは、`build-list` によるループに相当します。

```racket
> (build-list 10 (lambda (i) i))
(list 0 1 2 3 4 5 6 7 8 9)
```

2つ目の例は、2つの列を「ジッパーで閉じる」ように組み合わせます。

```racket
> (for/list ([i 2] [j '(a b)])
    (list i j))
(list (list 0 'a) (list 1 'b))
```

もう一度比べるために、同じ式を素の ISL+ で書くと次のようになります。

```racket
> (local ((define i-s (build-list 2 (lambda (i) i)))
          (define j-s '(a b)))
    (map list i-s j-s))
(list (list 0 'a) (list 1 'b))
```

最後の例では、`for/list` を使った設計を強調します。

> **サンプル問題 (Sample Problem)** `enumerate` を設計しなさい。この関数はリストを消費し、同じ項目に、その相対的な添字を組にしたリストを生成します。

ストップ！ ISL+ の抽象化を使って、この関数を体系的に設計してください。

`for/list` を使えば、この問題には簡単な解があります。

```racket
; [List-of X] -> [List-of [List N X]]
; pairs each item in lx with its index

(check-expect
  (enumerate '(a b c)) '((1 a) (2 b) (3 c)))

(define (enumerate lx)
  (for/list ([x lx] [ith (length lx)])
    (list (+ ith 1) x)))
```

この関数の本体は、`for/list` を使って、与えられたリストと、0 から `(length lx)`（マイナス 1）までの数のリストを反復します。ループ本体は、（1を足した）添字とリストの項目を組み合わせます。

意味の面では、`for*/list` は列を入れ子の形で反復し、`for/list` は並行してたどります。つまり、`for*/list` 式は、基本的にループの入れ子に展開されます。

```racket
(for*/list ([i 2] [j '(a b)])
  ...)
```

は、

```racket
(for/list ([i 2])
  (for/list ([j '(a b)])
     ...))
```

の略記です。さらに、`for*/list` は、入れ子のリストを、`foldl` と `append` で連結して、ひとつのリストに集めます。

**練習問題 304 (Exercise 304).** 次の式を評価しなさい。

```racket
(for/list ([i 2] [j '(a b)]) (list i j))
```

そして

```racket
(for*/list ([i 2] [j '(a b)]) (list i j))
```

を、DrRacket の対話領域で評価しなさい。

`for/list` と `for*/list` のスコープの違いを、意味の違いに変えて、調査を続けましょう。

```racket
> (define width 2)
> (for/list ([width 3][height width])
    (list width height))
(list (list 0 0) (list 1 1))
> (for*/list ([width 3][height width])
    (list width height))
(list (list 1 0) (list 2 0) (list 2 1))
```

最初の対話を理解するには、`for/list` は2つの列を並行してたどり、短いほうが尽きたところで止まることを思い出してください。ここで、2つの列は次のとおりです。

| | | | |
| --- | --- | --- | --- |
| `width` | = | 0, 1, 2 | |
| `height` | = | 0, 1 | |
| `body` | = | `(list 0 0)` | `(list 1 1)` |

最初の2行は、2つのループ変数の値を示しており、これらは連動して変わります。最後の行は、各反復の結果を示しており、これが最初の結果の説明になり、2を含む組が出てこない理由にもなっています。

では、この状況を `for*/list` と対比してみましょう。

| | | | | |
| --- | --- | --- | --- | --- |
| `width` | = | 0 | 1 | 2 |
| `height` | = | (空) | 0 | 0, 1 |
| `body` | = | (空) | `(list 1 0)` | `(list 2 0)` `(list 2 1)` |

最初の行は `for/list` の場合と同じですが、2行目では、セルの中に数の列が並んでいます。`for*/list` が暗黙のうちに入れ子になっているので、各反復は、`width` の特定の値に対して `height` を再計算し、その結果、別々の `height` の値の列ができます。このため、`height` の値の最初のセルは空になります。0 以上 0 未満の自然数は存在しないからです。最後に、入れ子になった各 `for` ループは組の列を生み、それらがひとつの組のリストに集められます。

この `for*/list` の使い方を文脈の中で示す問題を見てみましょう。

> **サンプル問題 (Sample Problem)** `cross` を設計しなさい。この関数は2つのリスト `l1` と `l2` を消費し、これらのリストの項目のすべての組を生成します。

ストップ！ 少し時間をとって、既存の抽象化を使ってこの関数を設計してください。

`cross` を設計するときは、次のような表を使って考えます。

| `cross` | `'a` | `'b` | `'c` |
| --- | --- | --- | --- |
| 1 | `(list 'a 1)` | `(list 'b 1)` | `(list 'c 1)` |
| 2 | `(list 'a 2)` | `(list 'b 2)` | `(list 'c 2)` |

最初の行には、与えられた `l1` が並び、左端の列には `l2` が並びます。表の各セルは、生成すべき組のひとつに対応します。

`for*/list` の目的は、そのようなすべての組の列挙なので、`for*/list` を使った `cross` の定義は簡単です。

```racket
; [List-of X] [List-of Y] -> [List-of [List X Y]]
; generates all pairs of items from l1 and l2

(check-satisfied (cross '(a b c) '(1 2))
                 (lambda (c) (= (length c) 6)))

(define (cross l1 l2)
   (for*/list ([x1 l1][x2 l2])
      (list x1 x2)))
```

ここでは `check-expect` ではなく `check-satisfied` を使っています。`for*/list` が組を生成する正確な順序を予測したくないからです。

**図108 (Figure 108): for*/list による arrangements のコンパクトな定義**

```
+-----------------------------------------------------------------+
| Figure 108: A compact definition of arrangements with for*/list |
|                                                                 |
|; [List-of X] -> [List-of [List-of X]]                          |
|; creates a list of all rearrangements of the items in w        |
| (define (arrangements w)                                        |
|   (cond                                                         |
|     [(empty? w) '(())]                                          |
|     [else (for*/list ([item w]                                  |
|                       [arrangement-without-item                 |
|                        (arrangements (remove item w))])         |
|             (cons item arrangement-without-item))]))            |
|                                                                 |
|; [List-of X] -> Boolean                                        |
| (define (all-words-from-rat? w)                                 |
|   (and (member? (explode "rat") w)                              |
|        (member? (explode "art") w)                              |
|        (member? (explode "tar") w)))                            |
|                                                                 |
| (check-satisfied (arrangements '("r" "a" "t"))                  |
|                  all-words-from-rat?)                           |
+-----------------------------------------------------------------+
```

**注 (Note)** 図108は、`for*/list` を文脈の中で使うもうひとつの例を示しています。これは、与えられたリストの文字のすべての並べ替えを作るという、拡張された設計問題のコンパクトな解を示しています。「Word Games, the Heart of the Problem（単語ゲーム、問題の核心）」はこの複雑なプログラムの適切な設計を概説していますが、図108は `for*/list` と変わった形の再帰を組み合わせた力を使って、同じプログラムを、5行の関数定義ひとつで定義しています。この図は、これらの抽象化の力を示すだけのものです。もとになる設計については、特に練習問題 477 を見てください。**終わり (End)**

> **注 (Note):** 表現力のこのような見本を提案してくれた Mark Engelberg に感謝します。

接尾辞 `.../list` は、そのループ式がリストを作ることをはっきり示します。このほかにも、ティーチパックには、同じようにわかりやすい接尾辞をもつ `for` と `for*` のループがあります。

- `.../and` は、すべての反復の値を `and` で集めます。

```racket
> (for/and ([i 10]) (> (- 9 i) 0))
#false
> (for/and ([i 10]) (if (>= i 0) i #false))
9
```

  実用上の理由から、このループは最後に生成された値か `#false` を返します。
- `.../or` は `.../and` と似ていますが、`and` の代わりに `or` を使います。

```racket
> (for/or ([i 10]) (if (= (- 9 i) 0) i #false))
9
> (for/or ([i 10]) (if (< i 0) i #false))
#false
```

  これらのループは、`#false` でない最初の値を返します。
- `.../sum` は、反復が生成する数を足し合わせます。

```racket
> (for/sum ([c "abc"]) (string->int c))
294
```

- `.../product` は、反復が生成する数を掛け合わせます。

```racket
> (for/product ([c "abc"]) (+ (string->int c) 1))
970200
```

- `.../string` は、1String の列から文字列を作ります。

```racket
> (define a (string->int "a"))
> (for/string ([j 10]) (int->string (+ a j)))
"abcdefghij"
```

ストップ！ `for/fold` ループがどう働くかを想像してください。

もうひとつ、ストップ！ 上の例をすべて、ISL+ の既存の抽象化を使って書き直してみるのは、勉強になる練習です。そうすれば、抽象関数の代わりに `for` ループで関数を設計する方法もわかります。**ヒント (Hint)** `andmap` と `ormap` のように働くが、`#false` でない適切な値を返す `and-map` と `or-map` を設計しなさい。

**図109 (Figure 109): 自然数の列の構築**

```
+----------------------------------------------------------------+
| Figure 109: Constructing sequences of natural numbers          |
|                                                                |
|; N -> sequence?                                               |
|; constructs the infinite sequence of natural numbers,         |
|; starting from n                                              |
| (define (in-naturals n)...)                                   |
|                                                                |
|; N N N -> sequence?                                           |
|; constructs the following finite sequence of natural numbers: |
|; start                                                        |
|; (+ start step)                                               |
|; (+ start step step)                                          |
|;...                                                          |
|; until the number exceeds end                                 |
| (define (in-range start end step)...)                         |
+----------------------------------------------------------------+
```

数を巡るループは、0 から `(- n 1)` までを列挙するだけとは限りません。プログラムが、連続していない数の列をたどる必要がある場合も、無制限に数が供給される必要がある場合もあります。この形のプログラミングに対応するために、Racket には列を生成する関数が付いており、図109は、ISL+ の abstraction ティーチパックが提供するそのうちの2つを挙げています。

1つ目を使えば、`enumerate` 関数を少し簡単にできます。

```racket
(define (enumerate.v2 lx)
  (for/list ([item lx] [ith (in-naturals 1)])
    (list ith item)))
```

ここでは、`in-naturals` を使って、1 から始まる自然数の無限の列を生成しています。`for` ループは、`lx` が尽きたところで止まります。

2つ目を使えば、たとえば最初の n 個の中の偶数をたどることができます。

```racket
; N -> Number
; adds the even numbers between 0 and n (exclusive)
(check-expect (sum-evens 2) 0)
(check-expect (sum-evens 4) 2)
(define (sum-evens n)
  (for/sum ([i (in-range 0 n 2)]) i))
```

この使い方は些細に見えるかもしれませんが、数学に由来する多くの問題が、まさにこのようなループを必要とします。`in-range` のような概念が多くのプログラミング言語にあるのは、そのためです。

**練習問題 305 (Exercise 305).** ループを使って `convert-euro` を定義しなさい。練習問題 267 を見てください。

**練習問題 306 (Exercise 306).** ループを使って、次のことをする関数を定義しなさい。

1. 任意の自然数 n について、リスト `(list 0 ... (- n 1))` を作る。
2. 任意の自然数 n について、リスト `(list 1 ... n)` を作る。
3. 任意の自然数 n について、リスト `(list 1 1/2 ... 1/n)` を作る。
4. 最初の n 個の偶数のリストを作る。
5. 0 と 1 の対角の正方形を作る。練習問題 262 を見てください。

最後に、ループを使って、練習問題 250 の `tabulate` を定義しなさい。

**練習問題 307 (Exercise 307).** `find-name` を定義しなさい。この関数は、名前と名前のリストを消費します。後者の中から、前者に等しい、または前者を拡張した最初の名前を取り出します。

名前のリストのどの名前も、与えられた幅を超えないことを保証する関数を定義しなさい。練習問題 271 と比べなさい。

## パターンマッチング (Pattern Matching)

6つの節があるデータ定義に対して関数を設計するときは、6つの枝をもつ `cond` 式を使います。`cond` の節のひとつを書くときは、その節が与えられた値を処理すべきかどうかを判定するために述語を使い、処理すべきなら、複合値を分解するためにセレクタを使います。本書の最初の3つの部では、この考え方を何度も何度も説明しています。

> **注 (Note):** 興味のある教員は、代数的データ型を定義するために、2htdp/abstraction ティーチパックの機能を調べるとよいでしょう。

繰り返しは抽象化を求めます。「Abstraction（抽象化）」では、プログラマがこうした抽象化のいくつかを作る方法を説明しましたが、述語とセレクタのパターンに対処できるのは、言語の設計者だけです。特に、関数型プログラミング言語の設計者たちは、述語とセレクタのこのような繰り返しの使い方を抽象化する必要性に気づいていました。そのため、これらの言語は、こうした `cond` の節をまとめて単純にする言語の構成要素として、パターンマッチングを提供しています。

この節では、Racket のパターンマッチャを単純化したものを紹介します。図110はその文法です。`match` は、明らかに構文的に複雑な構成要素です。概観は `cond` に似ていますが、条件の代わりにパターンをもち、パターンには独自の規則があります。

**図110 (Figure 110): ISL+ の match 式**

```
+---------------------------------------------------------+
| Figure 110: ISL+ match expressions                      |
|                                                         |
| +---------+--+---+--+---------------------------------+ |
| | expr    |  | = |  |...                             | |
| +---------+--+---+--+---------------------------------+ |
| |         |  | | |  | (match expr [pattern expr]...) | |
| | pattern |  | = |  | variable                        | |
| |         |  | | |  | literal-constant                | |
| |         |  | | |  | (cons pattern pattern)          | |
| |         |  | | |  | (structure-name pattern...)    | |
| |         |  | | |  | (? predicate-name)              | |
| +---------+--+---+--+---------------------------------+ |
+---------------------------------------------------------+
```

大まかに言えば、

```racket
(match expr
  [pattern1 expr1]
  [pattern2 expr2]
  ...)
```

は、`cond` 式と同じように進みます。まず `expr` を評価し、その結果を `pattern1`, `pattern2`, ... と順に照合しようとして、`patterni` で成功するまで続けます。そこで `expri` の値を求め、それが `match` 式全体の結果になります。

`cond` と違う重要な点は、`match` が新しいスコープを導入することです。これは DrRacket のスクリーンショットで示すのがいちばんわかりやすいでしょう。

> [image: pict_139.png]

画像が示すとおり、この関数の各パターン節は変数を束縛します。さらに、変数のスコープは節の本体なので、上のコード片のように2つのパターンが同じ変数の束縛を導入していても、それらの束縛が互いに干渉することはありません。

構文的には、パターンは入れ子の構造的なデータに似ており、その葉は、リテラル定数、変数、または次の形の述語パターンです。

```racket
(? predicate-name)
```

後者では、`predicate-name` は、スコープ内にある述語関数、つまり1つの値を消費してブール値を生成する関数を指していなければなりません。

意味の面では、パターンは値 v と照合されます。パターンが

- リテラル定数なら、そのリテラル定数にだけ一致します。

```racket
> (match 4
    ['four  1]
    ["four" 2]
    [#true  3]
    [4      "hello world"])
"hello world"
```

- 変数なら、任意の値に一致し、対応する `match` 節の本体を評価するあいだ、その値と結びつけられます。

```racket
> (match 2
    [3 "one"]
    [x (+ x 3)])
5
```

  2 は最初のパターン（リテラル定数 3）と等しくないので、`match` は 2 を2番目のパターンと照合します。これは単なる変数なので、任意の値に一致します。したがって `match` は2番目の節を選び、`x` を 2 として本体を評価します。
- `(cons pattern1 pattern2)` なら、`cons` のインスタンスにだけ一致します。その最初のフィールドが `pattern1` に一致し、`rest` が `pattern2` に一致する場合です。

```racket
> (match (cons 1 '())
    [(cons 1 tail) tail]
    [(cons head tail) head])
'()
> (match (cons 2 '())
    [(cons 1 tail) tail]
    [(cons head tail) head])
2
```

  これらの対話は、`match` がまず `cons` を分解し、次に、与えられたリストの葉にリテラル定数と変数を使うことを示しています。
- `(structure-name pattern1 ... patternn)` なら、`structure-name` 構造体にだけ一致します。そのフィールドの値が `pattern1`, ..., `patternn` に一致する場合です。

```racket
> (define p (make-posn 3 4))
> (match p
    [(posn x y) (sqrt (+ (sqr x) (sqr y)))])
5
```

  `posn` のインスタンスをパターンと照合するのは、`cons` のパターンと照合するのとまったく同じです。ただし、パターンには、コンストラクタの名前ではなく `posn` を使っている点に注意してください。照合は、私たち自身の構造体型定義にも使えます。

```racket
> (define-struct phone [area switch four])
> (match (make-phone 713 664 9993)
    [(phone x y z) (+ x y z)])
11370
```

  この場合も、パターンには構造体の名前 `phone` を使います。最後に、照合は、何層にもなった構築にも使えます。

```racket
> (match (cons (make-phone 713 664 9993) '())
    [(cons (phone area-code 664 9993) tail)
     area-code])
713
```

  この `match` 式は、リストの中の電話番号から、交換局番号が 664 で下4桁が 9993 のときに市外局番を取り出します。
- `(? predicate-name)` なら、`(predicate-name v)` が `#true` を生成するときに一致します。

```racket
> (match (cons 1 '())
    [(cons (? symbol?) tail) tail]
    [(cons head tail) head])
1
```

  この式は 1 を生成します。1 はシンボルではないので、2番目の節の結果になるからです。

ストップ！ 先を読む前に、`match` で実験してみてください。

ここで、`match` の有用さを示すときが来ました。

> **サンプル問題 (Sample Problem)** 空でないリストの最後の項目を取り出す関数 `last-item` を設計しなさい。空でないリストは次のように定義されていたことを思い出してください。

```racket
; A [Non-empty-list X] is one of:
; – (cons X '())
; – (cons X [Non-empty-list X])
```

ストップ！ 「Arbitrarily Large Data（任意の大きさのデータ）」でこの問題を扱いました。その解を探してください。

`match` を使えば、設計者は、`cond` を使った解から、セレクタ3つと述語2つを取り除けます。

```racket
; [Non-empty-list X] -> X
; retrieves the last item of ne-l
(check-expect (last-item '(a b c)) 'c)
(check-error (last-item '()))
(define (last-item ne-l)
  (match ne-l
    [(cons lst '()) lst]
    [(cons fst rst) (last-item rst)]))
```

この解は、述語とセレクタの代わりに、データ定義にあるものとそっくりのパターンを使っています。データ定義の自己参照や集合パラメータの出現のそれぞれに対して、パターンはプログラムレベルの変数を使います。`match` 節の本体は、もはやセレクタでリストから必要な部分を取り出すのではなく、これらの名前を単に参照します。これまでと同じく、関数は与えられた `cons` の `rest` フィールドに対して再帰します。データ定義がこの位置で自分自身を参照しているからです。基底のケースでは、答えはリストの最後の項目を表す変数 `lst` です。

「Arbitrarily Large Data（任意の大きさのデータ）」の2つ目の問題も見てみましょう。

> **サンプル問題 (Sample Problem)** ロシア人形を囲む層の数を測る関数 `depth` を設計しなさい。データ定義をもう一度示します。

```racket
(define-struct layer [color doll])
; An RD.v2 (short for Russian doll) is one of:
; – "doll"
; – (make-layer String RD.v2)
```

`match` を使った `depth` の定義は次のとおりです。

```racket
; RD.v2 -> N
; how many dolls are a part of an-rd
(check-expect (depth (make-layer "red" "doll")) 1)
(define (depth a-doll)
  (match a-doll
    ["doll" 0]
    [(layer c inside) (+ (depth inside) 1)]))
```

最初の `match` 節のパターンは `"doll"` を探し、2番目の節は任意の `layer` 構造体に一致して、`c` を `color` フィールドの値に、`inside` を `doll` フィールドの値に結びつけます。要するに、ここでも `match` は関数定義を簡潔にします。

最後の問題は、一般化した UFO ゲームからの抜粋です。

> **サンプル問題 (Sample Problem)** 関数 `move-right` を設計しなさい。この関数は、キャンバス上のオブジェクトの位置を表す `Posn` のリストと、数をひとつ消費します。関数は、各 x 座標に後者を足し、これはオブジェクトの右への移動を表します。

ISL+ の力をフルに使った私たちの解は次のとおりです。

```racket
; [List-of Posn] -> [List-of Posn]
; moves each object right by delta-x pixels

(define input  `(,(make-posn 1 1) ,(make-posn 10 14)))
(define expect `(,(make-posn 4 1) ,(make-posn 13 14)))

(check-expect (move-right input 3) expect)

(define (move-right lop delta-x)
  (for/list ((p lop))
    (match p
     [(posn x y) (make-posn (+ x delta-x) y)])))
```

ストップ！ テストを書くのに `define` を使っていることに気づきましたか。データの例に `define` で良い名前をつけ、その隣に関数が生成すべき期待される結果を書いておけば、定数をそのまま書き並べただけの場合よりも、あとでコードがずっと読みやすくなります。

ストップ！ `cond` とセレクタを使った解と比べてどうでしょうか。書き出して、2つを比べてください。どちらが好みですか。

**練習問題 308 (Exercise 308).** 電話の記録のリストの中の市外局番 713 を 281 に置き換える関数 `replace` を設計しなさい。

**練習問題 309 (Exercise 309).** 文字列のリストのリストの、各項目の文字列の数を求める関数 `words-on-line` を設計しなさい。
