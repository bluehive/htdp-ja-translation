# III 抽象化 (Abstraction)

## 導入：抽象化の必要性

多くのデータ定義や関数定義は、互いによく似ています。たとえば、String のリストの定義は、Number のリストの定義と、2か所しか違いません。データのクラスの名前と、「String」「Number」という語です。同様に、String のリストから特定の文字列を探す関数は、Number のリストから特定の数を探す関数と、ほとんど見分けがつきません。

経験から、こうした類似性は問題を引き起こすことがわかっています。類似性が生じるのは、プログラマがコードを（物理的にであれ、頭の中でであれ）コピーするからです。ある問題が別の問題とだいたい同じだとわかると、プログラマは解をコピーして、新しいコピーを新しい問題に合うように修正します。この行動は、「本物の」プログラミングの場面でも、表計算や数理モデリングの世界でも見られます。しかし、コードをコピーするということは、間違いもコピーするということであり、同じ修正を多くのコピーに適用しなければならないかもしれません。また、もとのデータ定義が改訂されたり拡張されたりしたときには、コードのすべてのコピーを見つけ出して、それに対応する修正をしなければなりません。この過程は費用がかかる上に間違いも起こしやすく、プログラミングチームに不必要なコストを負わせます。

優れたプログラマは、プログラミング言語が許すかぎり、類似性をなくそうとします。

> **注 (Note):** プログラムは小論文のようなものです。最初の版は下書きであり、下書きには推敲が必要です。

「なくす」とは、プログラマがプログラムの最初の下書きを書き下し、類似性（とその他の問題）を見つけ、それを取り除くことを意味します。最後のステップでは、抽象化するか、既存の（抽象的な）関数を使います。プログラムを満足のいく形にするには、この過程を何度か繰り返す必要があることが少なくありません。

この部の前半では、関数とデータ定義の類似性を抽象化する方法を示します。プログラマは、この過程の結果も抽象化 (abstraction) と呼びます。過程の名前とその結果を混同しているわけです。後半は、既存の抽象化の使い方と、この過程を容易にする新しい言語要素についてです。この部の例はリストの世界から取っていますが、考え方は普遍的に当てはまります。

---

## 14 類似性はどこにでもある (Similarities Everywhere)

「Arbitrarily Large Data（任意サイズのデータ）」の練習問題の（いくつかを）解いたなら、多くの解が似ていることがわかっているでしょう。実際、その類似性のせいで、ある問題の解をコピーして、次の問題の解を作りたくなるかもしれません。しかし、コードを盗んではいけません。自分のコードであってもです。代わりに、似たコードの断片を抽象化しなければなりません。この章では、その抽象化の仕方を教えます。

類似性をなくす私たちの手段は、「Intermediate Student Language」、略して ISL に固有のものです。

> **注 (Note):** DrRacket で、「言語」メニューの「How to Design Programs」サブメニューから、「Intermediate Student」を選んでください。

ほとんどすべてのほかのプログラミング言語にも、同様の手段があります。オブジェクト指向言語には、さらに別の抽象化の仕組みがあるかもしれません。いずれにせよ、これらの仕組みは、この章で述べる基本的な特徴を共有しているので、ここで説明する設計の考え方はほかの文脈にも当てはまります。

### 14.1 関数における類似性 (Similarities in Functions)

設計レシピは、関数の基本的な構成を決めます。テンプレートは、関数の目的とは無関係に、データ定義から作られるからです。したがって、同じ種類のデータを消費する関数が似ているのは、当然のことです。

```racket
; Los -> Boolean
; does l contain "dog"
(define (contains-dog? l)
  (cond
    [(empty? l) #false]
    [else
     (or
       (string=? (first l)
                 "dog")
       (contains-dog?
         (rest l)))]))
```

```racket
; Los -> Boolean
; does l contain "cat"
(define (contains-cat? l)
  (cond
    [(empty? l) #false]
    [else
     (or
       (string=? (first l)
                 "cat")
       (contains-cat?
         (rest l)))]))
```

図86: 2つの似た関数

図86の2つの関数を考えましょう。どちらも文字列のリストを消費し、特定の文字列を探します。前者は `"dog"` を、後者は `"cat"` を探します。この2つの関数は、ほとんど見分けがつきません。どちらも文字列のリストを消費し、どちらの関数本体も2つの節をもつ `cond` 式から成ります。どちらも入力が `'()` なら `#false` を生成し、どちらも `or` 式を使って最初の項目が探している項目かどうかを判定し、そうでなければ再帰を使ってリストの残りを探します。入れ子になった `cond` 式の比較に使う文字列だけが違います。`contains-dog?` は `"dog"` を、`contains-cat?` は `"cat"` を使います。違いを際立たせるため、この2つの文字列には網掛けがしてあります。

優れたプログラマは、密接に関連する関数をいくつも定義するほど、律儀ではありません。代わりに、リストから `"dog"` も `"cat"` も探せる、ひとつの関数を定義します。この一般的な関数は、探す文字列という追加のデータを消費しますが、それ以外は、もとの2つの関数とまったく同じです。

```racket
; String Los -> Boolean
; determines whether l contains the string s
(define (contains? s l)
  (cond
    [(empty? l) #false]
    [else (or (string=? (first l) s)
              (contains? s (rest l)))]))
```

もし本当に `contains-dog?` のような関数が必要なら、1行の関数として定義できますし、`contains-cat?` についても同じです。図87はまさにそれを行っています。図86と簡単に見比べて、そこからここへどう至ったかを理解してください。何より、`contains?` があれば、文字列のリストから任意の文字列を探すのは簡単で、`contains-dog?` のような特殊な関数を二度と定義する必要はありません。

```racket
; Los -> Boolean
; does l contain "dog"
(define (contains-dog? l)
  (contains? "dog" l))

; Los -> Boolean
; does l contain "cat"
(define (contains-cat? l)
  (contains? "cat" l))
```

図87: 2つの似た関数、再考

あなたがいま目にしたものは、抽象化 (abstraction)、もっと正確には関数的抽象化 (functional abstraction) と呼ばれます。関数のさまざまな版を抽象化することは、プログラムから類似性をなくす方法のひとつです。これからわかるように、類似性をなくすと、プログラムを長期にわたって健全に保つのが簡単になります。

> **注 (Note):** 計算機科学者は、「抽象 (abstract)」という語を数学から借りています。数学では、「6」は抽象的な概念です。6つのものを数えるあらゆる方法を表すからです。これに対して、「6インチ」や「6個の卵」は、具体的な使い方です。

**練習問題 235 (Exercise 235).** `contains?` 関数を使って、`"atom"`、`"basic"`、`"zoo"` をそれぞれ探す関数を定義しなさい。

**練習問題 236 (Exercise 236).** 次の2つの関数のテストスイートを作りなさい。

```racket
; Lon -> Lon
; adds 1 to each item on l
(define (add1* l)
  (cond
    [(empty? l) '()]
    [else
     (cons
       (add1 (first l))
       (add1* (rest l)))]))
```

```racket
; Lon -> Lon
; adds 5 to each item on l
(define (plus5 l)
  (cond
    [(empty? l) '()]
    [else
     (cons
       (+ (first l) 5)
       (plus5 (rest l)))]))
```

そして、それらを抽象化しなさい。上の2つの関数を、抽象化したものを使って1行で定義し直し、既存のテストスイートを使って、書き直した定義が正しく動くことを確かめなさい。最後に、与えられたリストの各数から 2 を引く関数を設計しなさい。

### 14.2 異なる類似性 (Different Similarities)

`contains-dog?` と `contains-cat?` の場合、抽象化は簡単に見えます。2つの関数定義を比較し、文字列リテラルを関数のパラメータで置き換え、古い関数を抽象関数で簡単に定義できることをさっと確かめるだけです。この種の抽象化はとても自然なので、この本の前の2つの部でも、とくに断ることなく出てきました。

この節では、まったく同じ原理が、強力な形の抽象化をどのようにもたらすかを示します。図88を見てください。どちらの関数も、数のリストとしきい値を消費します。前者はしきい値より小さい数をすべて集めたリストを生成し、後者はしきい値より大きい数をすべて集めたリストを生成します。

```racket
; Lon Number -> Lon
; select those numbers on l
; that are below t
(define (small l t)
  (cond
    [(empty? l) '()]
    [else
     (cond
       [(< (first l) t)
        (cons (first l)
          (small
            (rest l) t))]
       [else
        (small
          (rest l) t)])]))
```

```racket
; Lon Number -> Lon
; select those numbers on l
; that are above t
(define (large l t)
  (cond
    [(empty? l) '()]
    [else
     (cond
       [(> (first l) t)
        (cons (first l)
          (large
            (rest l) t))]
       [else
        (large
          (rest l) t)])]))
```

図88: さらに2つの似た関数

2つの関数は、1か所だけが違います。与えられたリストの数を結果に含めるかどうかを決める比較演算子です。前者は `<` を、後者は `>` を使います。それ以外は、関数名を除いて、2つの関数はまったく同じに見えます。

最初の例にならって、追加のパラメータを使って、この2つの関数を抽象化しましょう。今回の追加のパラメータは、文字列ではなく、比較演算子を表します。

```racket
(define (extract R l t)
  (cond
    [(empty? l) '()]
    [else (cond
            [(R (first l) t)
             (cons (first l)
                   (extract R (rest l) t))]
            [else
             (extract R (rest l) t)])]))
```

この新しい関数を適用するには、3つの引数を渡す必要があります。2つの数を比較する関数 `R`、数のリスト `l`、しきい値 `t` です。この関数は、`(R i t)` が `#true` に評価される項目 `i` を、`l` からすべて取り出します。

ストップ！ ここで、この定義に意味があるのかを問うべきです。何の説明もなしに、私たちは、関数を消費する関数、おそらくこれまで見たことのないものを作りました。

> **注 (Note):** 微積分の講義を受けたことがあれば、微分演算子と不定積分に出会っているでしょう。どちらも、関数を消費して関数を生成する関数です。しかし、この本は、あなたが微積分の講義を受けていることを前提にしていません。

しかし、あなたの小さな教育用言語 ISL が、この種の関数をサポートしていること、そして、そのような関数を定義することが、優れたプログラマの最も強力な道具のひとつであることがわかります。関数を消費する関数が使えるようには見えない言語であっても、そうです。

テストすると、`(extract < l t)` が `(small l t)` と同じ結果を計算することがわかります。

```racket
(check-expect (extract < '() 5) (small '() 5))
(check-expect (extract < '(3) 5) (small '(3) 5))
(check-expect (extract < '(1 6 4) 5)
              (small '(1 6 4) 5))
```

同様に、`(extract > l t)` は `(large l t)` と同じ結果を生成します。つまり、もとの2つの関数を次のように定義できます。

```racket
; Lon Number -> Lon
(define (small-1 l t)
  (extract < l t))

; Lon Number -> Lon
(define (large-1 l t)
  (extract > l t))
```

重要な洞察は、`small-1` と `large-1` が1行の定義であることではありません。`extract` のような抽象関数があれば、それをほかの場所でうまく使えることです。

- `(extract = l t)`：この式は、`l` の中で `t` に等しい数をすべて取り出します。
- `(extract <= l t)`：この式は、`l` の中で `t` 以下の数のリストを生成します。
- `(extract >= l t)`：この最後の式は、しきい値以上の数のリストを計算します。

実際、`extract` の最初の引数は、ISL の定義済みの演算である必要はありません。代わりに、2つの引数を消費してブール値を生成する関数なら、何でも使えます。次の例を考えてみましょう。

```racket
; Number Number -> Boolean
; is the area of a square with side x larger than c
(define (squared>? x c)
  (> (* x x) c))
```

つまり、`squared>?` は、x² > c という主張が成り立つかどうかを調べ、`extract` で使えます。

```racket
(extract squared>? (list 3 4 5) 10)
```

この適用は、`(list 3 4 5)` の中で、2乗が 10 より大きい数を取り出します。

**練習問題 237 (Exercise 237).** DrRacket で `(squared>? 3 10)` と `(squared>? 4 10)` を評価しなさい。`(squared>? 5 10)` はどうなるでしょうか。

ここまでで、抽象化した関数定義が、もとの関数よりも役に立ちうることを見てきました。たとえば、`contains?` は `contains-dog?` や `contains-cat?` より役に立ち、`extract` は `small` や `large` より役に立ちます。

> **注 (Note):** 抽象化のこうした利点は、プログラミングのあらゆる段階で得られます。ワープロ文書、表計算、小さなアプリ、大規模な産業プロジェクトのいずれでもです。後者のための抽象化を作ることが、プログラミング言語とソフトウェア工学の研究を推し進めています。

抽象化のもうひとつの重要な側面は、これらすべての関数に対する単一の制御点 (single point of control) ができることです。抽象関数に間違いがあると判明したら、その定義を直すだけで、ほかのすべての定義が直ります。同様に、抽象関数の計算を高速化する方法や、消費エネルギーを減らす方法を見つけたら、この関数を使って定義したすべての関数が、何の余分な手間もなく改善されます。次の練習問題は、この単一の制御点による改善がどう働くかを示します。

```racket
; Nelon -> Number
; determines the smallest
; number on l
(define (inf l)
  (cond
    [(empty? (rest l))
     (first l)]
    [else
     (if (< (first l)
            (inf (rest l)))
         (first l)
         (inf (rest l)))]))
```

```racket
; Nelon -> Number
; determines the largest
; number on l
(define (sup l)
  (cond
    [(empty? (rest l))
     (first l)]
    [else
     (if (> (first l)
            (sup (rest l)))
         (first l)
         (sup (rest l)))]))
```

図89: 数のリストの `inf` と `sup` を求める

**練習問題 238 (Exercise 238).** 図89の2つの関数を、ひとつの関数に抽象化しなさい。どちらも空でない数のリスト (Nelon) を消費し、ひとつの数を生成します。前者はリストの最小の数を、後者は最大の数を生成します。

抽象化した関数を使って `inf-1` と `sup-1` を定義しなさい。次の2つのリストでテストしなさい。

```racket
(list 25 24 23 22 21 20 19 18 17 16 15 14 13
      12 11 10 9 8 7 6 5 4 3 2 1)

(list 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16
      17 18 19 20 21 22 23 24 25)
```

これらの関数が、長いリストによっては遅いのはなぜでしょうか。

2つの数の大きいほうを選ぶ `max` と、小さいほうを選ぶ `min` を使って、もとの関数を修正しなさい。次に、もう一度抽象化し、`inf-2` と `sup-2` を定義して、同じ入力でもう一度テストしなさい。これらの版がずっと速いのはなぜでしょうか。

これらの問いへの別の答えについては、「Local Definitions（ローカル定義）」を見てください。

### 14.3 データ定義における類似性 (Similarities in Data Definitions)

次の2つのデータ定義をよく見てください。

```racket
; An Lon (List-of-numbers)
; is one of:
; – '()
; – (cons Number Lon)
```

```racket
; An Los (List-of-String)
; is one of:
; – '()
; – (cons String Los)
```

前者は数のリストを導入し、後者は文字列のリストを記述しています。この2つのデータ定義は似ています。似た関数と同じく、2つのデータ定義は2つの異なる名前を使っていますが、どんな名前でもかまわないので、これは無関係です。本当の違いは、2番目の節の `cons` の最初の位置だけで、そこはリストが含む項目の種類を指定しています。

この唯一の違いを抽象化するために、データ定義が関数であるかのように進めます。パラメータを導入して、データ定義を関数のように見せ、これまで異なる参照があった場所で、そのパラメータを使います。

```racket
; A [List-of ITEM] is one of:
; – '()
; – (cons ITEM [List-of ITEM])
```

このような抽象的なデータ定義を、パラメータをもつことから、パラメータ化されたデータ定義 (parametric data definition) と呼びます。大まかに言えば、パラメータ化されたデータ定義は、関数が特定の値を抽象化するのと同じ方法で、データの特定の集まりへの参照を抽象化します。

問題は、もちろん、これらのパラメータが何を範囲とするかです。関数では、パラメータは未知の値を表し、関数が適用されると、その値がわかります。パラメータ化されたデータ定義では、パラメータは値のクラス全体を表します。データの集まりの名前をパラメータ化されたデータ定義に与える過程を、具体化 (instantiation) と呼びます。`List-of` の抽象化の具体化の例を、いくつか挙げます。

- `[List-of Number]` と書くとき、`ITEM` はすべての数を表すと言っているので、これは `List-of-numbers` の別名にすぎません。
- 同様に、`[List-of String]` は、`List-of-String` と同じデータのクラスを定義します。
- 次のように在庫レコードのクラスを定義したとすると、

  ```racket
  (define-struct IR [name price])
  ; An IR is a structure:
  ;   (make-IR String Number)
  ```

  `[List-of IR]` は在庫レコードのリストの名前になります。

慣例として、データ定義のパラメータには、すべて大文字の名前を使い、引数は必要に応じて書き表します。

これらの略記が、言っているとおりの意味をもつことを確かめる方法は、データ定義のパラメータ `ITEM` を実際のデータ定義の名前、たとえば `Number` で置き換え、データ定義に普通の名前を使うことです。

```racket
; A List-of-numbers-again is one of:
; – '()
; – (cons Number List-of-numbers-again)
```

データ定義は自己参照的なので、データ定義全体をコピーしました。できあがった定義は、数のリストの従来の定義とまったく同じに見え、本当に同じデータのクラスを指します。

2番目の例も簡単に見てみましょう。構造体型の定義から始めます。

```racket
(define-struct point [hori veri])
```

この構造体型を使う、2つの異なるデータ定義があります。

```racket
; A Pair-boolean-string is a structure:
;   (make-point Boolean String)

; A Pair-number-image is a structure:
;   (make-point Number Image)
```

この場合、データ定義は2か所で違っていて、どちらも強調表示してあります。`hori` フィールドの違い同士が対応し、`veri` フィールドの違い同士も対応しています。したがって、抽象的なデータ定義を作るには、2つのパラメータを導入する必要があります。

```racket
; A [CP H V] is a structure:
;   (make-point H V)
```

ここで、`H` は `hori` フィールドのデータの集まりのパラメータで、`V` は `veri` フィールドに現れうるデータの集まりを表します。

2つのパラメータをもつデータ定義を具体化するには、データの集まりの名前が2つ必要です。`CP` のパラメータに `Number` と `Image` を使うと、`[CP Number Image]` が得られ、これは数と画像を組み合わせる点の集まりを記述します。これに対して、`[CP Boolean String]` は、ブール値と文字列を `point` 構造体で組み合わせます。

**練習問題 239 (Exercise 239).** 2つの項目のリストは、ISL のプログラミングで頻繁に使われる、もうひとつの形のデータです。次は、2つのパラメータをもつデータ定義です。

```racket
; A [List X Y] is a list:
;   (cons X (cons Y '()))
```

この定義を具体化して、次のデータのクラスを記述しなさい。

- `Number` の対
- `Number` と `1String` の対
- `String` と `Boolean` の対

また、これら3つのデータ定義のそれぞれについて、具体例をひとつずつ作りなさい。

パラメータ化されたデータ定義があれば、それらを組み合わせて、大きな効果を得られます。次の例を考えてみましょう。

```racket
; [List-of [CP Boolean Image]]
```

最も外側の記法は `[List-of ...]` で、リストを扱っていることを意味します。問題は、そのリストがどんな種類のデータを含むかです。それに答えるには、`List-of` 式の内側を調べる必要があります。

```racket
; [CP Boolean Image]
```

この内側の部分は、`Boolean` と `Image` を点に組み合わせます。したがって、

```racket
; [List-of [CP Boolean Image]]
```

は、`Boolean` と `Image` を組み合わせた点のリストです。同様に、

```racket
; [CP Number [List-of Image]]
```

は、ひとつの `Number` と `Image` のリストを組み合わせる `CP` の具体化です。

**練習問題 240 (Exercise 240).** 奇妙ですが似た、次の2つのデータ定義があります。

```racket
; An LStr is one of:
; – String
; – (make-layer LStr)
```

```racket
; An LNum is one of:
; – Number
; – (make-layer LNum)
```

どちらのデータ定義も、次の構造体型の定義に依存しています。

```racket
(define-struct layer [stuff])
```

どちらも入れ子の形のデータを定義しています。一方は数に、他方は文字列に関するものです。両方の例を作りなさい。2つを抽象化しなさい。次に、抽象化した定義を具体化して、もとの定義に戻しなさい。

**練習問題 241 (Exercise 241).** `NEList-of-temperatures` と `NEList-of-Booleans` の定義を比較しなさい。そして、抽象的なデータ定義 `NEList-of` を作りなさい。

**練習問題 242 (Exercise 242).** もうひとつ、パラメータ化されたデータ定義を挙げます。

```racket
; A [Maybe X] is one of:
; – #false
; – X
```

次のデータ定義を解釈しなさい。`[Maybe String]`、`[Maybe [List-of String]]`、`[List-of [Maybe String]]`。

次の関数のシグネチャは何を意味するでしょうか。

```racket
; String [List-of String] -> [Maybe [List-of String]]
; returns the remainder of los starting with s
; #false otherwise
(check-expect (occurs "a" (list "b" "a" "d" "e"))
              (list "d" "e"))
(check-expect (occurs "a" (list "b" "c" "d")) #false)
(define (occurs s los)
  los)
```

設計レシピの残りのステップを実行しなさい。

### 14.4 関数は値である (Functions Are Values)

この部の関数は、プログラムの評価についての私たちの理解を押し広げます。関数が数以外のもの、たとえば文字列や画像を消費する様子は、簡単に理解できます。構造体とリストは少し難しくなりますが、それでも結局は有限の「もの」です。しかし、関数を消費する関数は奇妙です。実際、この考え方は、最初の Intermezzo（「Intermezzo 1: Beginning Student Language」）に2つの点で反しています。(1) プリミティブや関数の名前が、関数適用の引数として使われていること、(2) パラメータが、関数適用の関数の位置で使われていることです。

問題を書き出すと、ISL の文法が BSL とどう違うかがわかります。第一に、式の言語の定義に、関数とプリミティブ演算の名前を含めなければなりません。第二に、関数適用の最初の位置には、関数名とプリミティブ演算以外のものも許す必要があります。少なくとも、変数と関数のパラメータは許さなければなりません。

文法の変更は評価規則の変更を求めているように見えますが、変わるのは値の集合だけです。具体的には、関数を関数の引数にできるようにするための最も簡単な変更は、関数とプリミティブ演算を値と言うことです。

**練習問題 243 (Exercise 243).** DrRacket の定義領域に、次が含まれているとします。

```racket
(define (f x) x)
```

次の式のうち、値であるものを見分けなさい。

- `(cons f '())`
- `(f f)`
- `(cons f (cons 10 (cons (f 10) '())))`

それらがなぜ値であるのか（値でないのか）を説明しなさい。

**練習問題 244 (Exercise 244).** 次の文がなぜ正しい（合法な）ものになったのか、論じなさい。

```racket
(define (f x) (x 10))
(define (f x) (x f))
(define (f x y) (x 'a y 'b))
```

理由を説明しなさい。

**練習問題 245 (Exercise 245).** `function=at-1.2-3-and-5.775?` 関数を作りなさい。数から数への2つの関数が与えられたとき、この関数は、2つの関数が 1.2、3、-5.775 に対して同じ結果を生成するかどうかを判定します。

数学者は、同じ入力を与えたとき、可能なすべての入力について同じ結果を計算する2つの関数は、等しいと言います。

数から数への2つの関数が等しいかどうかを判定する `function=?` を定義することは望めるでしょうか。できるなら、その関数を定義しなさい。できないなら、その理由を説明し、簡単に定義できる考え方なのに、それを関数として定義できない最初の例に出会ったことの意味を考えなさい。

### 14.5 関数を使った計算 (Computing with Functions)

BSL+ から ISL に切り替えると、関数を引数として使うことと、関数適用の最初の位置に名前を使うことができます。DrRacket は、これらの位置の名前を、ほかの場所と同じように扱いますが、当然、その結果として関数を期待します。驚くことに、代数の法則を単純に適応させるだけで、ISL のプログラムを評価できます。

「Different Similarities（異なる類似性）」の `extract` で、これがどう働くか見てみましょう。明らかに、

```racket
(extract < '() 5) == '()
```

が成り立ちます。「Intermezzo 1: Beginning Student Language」の代入の法則を使って、関数の本体で計算を続けられます。これまで何度もしてきたように、パラメータ `R`、`l`、`t` を、それぞれ引数 `<`、`'()`、`5` で置き換えます。ここからは、条件式から始まる単純な算術です。

```racket
==
(cond
 [(empty? '()) '()]
 [else (cond
        [(< (first '()) t)
         (cons (first '()) (extract < (rest '()) 5))]
        [else (extract < (rest '()) 5)])])
==
(cond
 [#true '()]
 [else (cond
        [(< (first '()) t)
         (cons (first '()) (extract < (rest '()) 5))]
        [else (extract < (rest '()) 5)])])
== '()
```

次に、項目がひとつのリストを見ます。

```racket
(extract < (cons 4 '()) 5)
```

このリストの唯一の項目は 4 で、`(< 4 5)` は真なので、結果は `(cons 4 '())` になるはずです。評価の最初のステップは次のとおりです。

```racket
(extract < (cons 4 '()) 5)
==
(cond
  [(empty? (cons 4 '())) '()]
  [else (cond
          [(< (first (cons 4 '())) 5)
           (cons (first (cons 4 '()))
                 (extract < (rest (cons 4 '())) 5))]
          [else (extract < (rest (cons 4 '())) 5)])])
```

ここでも、`R` のすべての出現が `<` で、`l` が `(cons 4 '())` で、`t` が `5` で置き換えられます。残りは簡単です。

```racket
(cond
  [(empty? (cons 4 '())) '()]
  [else (cond
          [(< (first (cons 4 '())) 5)
           (cons (first (cons 4 '()))
                 (extract < (rest (cons 4 '())) 5))]
          [else (extract < (rest (cons 4 '())) 5)])])
==
(cond
  [#false '()]
  [else (cond
          [(< (first (cons 4 '())) 5)
           (cons (first (cons 4 '()))
                 (extract < (rest (cons 4 '())) 5))]
          [else (extract < (rest (cons 4 '())) 5)])])
==
(cond
  [(< (first (cons 4 '())) 5)
   (cons (first (cons 4 '()))
         (extract < (rest (cons 4 '())) 5))]
  [else (extract < (rest (cons 4 '())) 5)])
==
(cond
  [(< 4 5)
   (cons (first (cons 4 '()))
         (extract < (rest (cons 4 '())) 5))]
  [else (extract < (rest (cons 4 '())) 5)])
```

ここが重要なステップで、代入された `<` が、この位置で使われています。そして、算術が続きます。

```racket
==
(cond
  [#true
   (cons (first (cons 4 '()))
         (extract < (rest (cons 4 '())) 5))]
  [else (extract < (rest (cons 4 '())) 5)])
==
(cons 4 (extract < (rest (cons 4 '())) 5))
==
(cons 4 (extract < '() 5))
==
(cons 4 '())
```

最後のステップは、上の等式から得られます。つまり、等しいものを等しいもので置き換える法則を適用できます。

最後の例は、項目が2つのリストへの `extract` の適用です。

```racket
(extract < (cons 6 (cons 4 '())) 5)
== (extract < (cons 4 '()) 5)
== (cons 4 (extract < '() 5))
== (cons 4 '())
```

ステップ1は新しいものです。これは、最初の項目がしきい値より小さくない場合に、`extract` がそれをリストから取り除くケースを扱っています。

**練習問題 246 (Exercise 246).** 最後の計算のステップ1を、DrRacket のステッパーを使って確かめなさい。

```racket
(extract < (cons 6 (cons 4 '())) 5)
==
(extract < (cons 4 '()) 5)
```

**練習問題 247 (Exercise 247).** DrRacket のステッパーで `(extract < (cons 8 (cons 4 '())) 5)` を評価しなさい。

**練習問題 248 (Exercise 248).** DrRacket のステッパーで `(squared>? 3 10)` と `(squared>? 4 10)` を評価しなさい。

次のインタラクションを考えましょう。

```racket
> (extract squared>? (list 3 4 5) 10)
(list 4 5)
```

ステッパーが示すステップのいくつかを挙げます。

```racket
(extract squared>? (list 3 4 5) 10)                        (1)
==
(cond
  [(empty? (list 3 4 5)) '()]
  [else
    (cond
      [(squared>? (first (list 3 4 5)) 10)
       (cons (first (list 3 4 5))
             (extract squared>?
                      (rest (list 3 4 5))
                      10))]
      [else (extract squared>?
                     (rest (list 3 4 5))
                     10)])])                               (2)
== ... ==
(cond
  [(squared>? 3 10)
   (cons (first (list 3 4 5))
         (extract squared>?
                  (rest (list 3 4 5))
                  10))]
  [else (extract squared>?
                 (rest (list 3 4 5))
                 10)])                                     (3)
```

ステッパーを使って、(1) 行から (2) 行へのステップを確かめなさい。ステッピングを続けて、(2) と (3) のステップの間の隙間を埋めなさい。それぞれのステップを、法則の適用として説明しなさい。

**練習問題 249 (Exercise 249).** 関数は値であり、引数にも、結果にも、リストの項目にもなれます。次の定義と式を DrRacket の定義領域に置き、ステッパーを使って、このプログラムの実行がどう働くかを調べなさい。

```racket
(define (f x) x)
(cons f '())
(f f)
(cons f (cons 10 (cons (f 10) '())))
```

ステッパーは、関数を `lambda` 式として表示します。「Nameless Functions（無名関数）」を見てください。

---

## 15 抽象化の設計 (Designing Abstractions)

本質的に、抽象化とは「具体的なものをパラメータに変換すること」です。前章でもこれを行いました。類似した関数定義を抽象化するには、定義内の具体的な値を置き換えるパラメータを追加します。類似したデータ定義を抽象化するには、パラメータ化されたデータ定義を作成します。他のプログラミング言語に触れると、その抽象化メカニズムもパラメータの導入を必要とすることを目にするでしょう（それが関数の引数であるとは限りませんが）。

### 15.1 例からの抽象化 (Abstractions from Examples)

あなたが足し算を初めて学んだとき、具体的な例を使って作業しました。親はおそらく指を使って小さな2つの数を足すことを教えたでしょう。後になって、任意の2つの数を足す方法を学びました。そこで初めてある種の抽象化に触れました。さらに後で、摂氏から華氏への温度変換や、与えられた速度と時間で車が移動する距離を計算する式を定式化することを学びました。要するに、非常に具体的な例から抽象的な関係へと移行したのです。

```racket
; List-of-numbers -> List-of-numbers
; converts a list of Celsius temperatures to Fahrenheit
(define (cf* l)
  (cond
    [(empty? l) '()]
    [else
     (cons (C2F (first l)) (cf* (rest l)))]))
```

```racket
; Inventory -> List-of-strings
; extracts the names of toys from an inventory
(define (names i)
  (cond
    [(empty? i) '()]
    [else
     (cons (IR-name (first i)) (names (rest i)))]))
```

```racket
; Number -> Number
; converts one Celsius temperature to Fahrenheit
(define (C2F c)
  (+ (* 9/5 c) 32))
```

```racket
(define-struct IR [name price])
; An IR is a structure: (make-IR String Number)
; An Inventory is one of:
; – '()
; – (cons IR Inventory)
```

図90: 似た2つの関数

本節では、例から抽象化を作成するための設計レシピを紹介します。抽象化を作成すること自体は簡単ですが、既存の抽象化を見つけて利用するという「難しい部分」は次の節に譲ります。

「類似性はどこにでもある」のエッセンスを思い出してください。2つの具体的な定義から始め、それらを比較し、違いをマークし、そして抽象化します。抽象化を作成する手順は、ほとんどこれだけです：
1.  **類似点と相違点の比較 (Compare)**
    ほぼ同じで、名前と特定の位置にある具体的な値だけが異なる2つの関数定義を見つけたら、それらを比較して相違点をマークします。もし違いが複数箇所にある場合は、対応する違い同士を結びつけます。
    図90は、類似した関数定義のペアを示しています。2つの関数はリストを処理し、各要素に関数を適用しています。違いは「どの関数を要素に適用するか」という点だけです。
2.  **パラメータ化 (Parameterize)**
    相違点としてマークした部分を新しいパラメータ名（引数）に置き換え、パラメータリストに追加します。図90の例では、相違点を `g` という名前に置き換えます。これにより本質的な違いが排除されます。
    次に、非本質的な違い（関数名やリスト引数の名前など）を統一します。関数名を `map1`、リストパラメータを `k` と呼ぶことにすると、図91のように、完全に同一の関数定義が得られます。
    ```racket
    (define (map1 k g)
      (cond
        [(empty? k) '()]
        [else
         (cons (g (first k)) (map1 (rest k) g))]))
    ```
    図91: 抽象化された同一の関数定義

    違いが複数ある場合は、対応する違いのラインごとに1つの追加パラメータを導入します。そして、すべての再帰呼び出し部分にも追加パラメータを忘れずに引き渡すように変更します。
3.  **検証と再定義 (Validate)**
    新しい抽象関数が、元の関数の正しい抽象化であることを検証します。これは、元の関数を抽象関数を使って定義し直し、既存のテストスイートが正常に通るか確認することを意味します。
    元の関数が `f-original` で引数を1つ消費し、抽象関数が `abstract` であるとします。`f-original` が他方と `val` という値の使用において異なる場合、次の定義を行います：
    ```racket
    (define (f-from-abstract x)
      (abstract x val))
    ```
    この `f-from-abstract` が `f-original` と同等であることをテストします。
    先ほどの例に戻ると：
    ```racket
    (define (cf*-from-map1 l) (map1 l C2F))
    (define (names-from-map1 i) (map1 i IR-name))
    ```
    元のテストケースが以下のように定義されていたとします：
    ```racket
    (check-expect (cf* (list 100 0 -40)) (list 212 32 -40))
    (check-expect (names (list (make-IR "doll" 21.0) (make-IR "bear" 13.0)))
                  (list "doll" "bear"))
    ```
    これらを次のように書き換えて実行し、成功を確認します：
    ```racket
    (check-expect (cf*-from-map1 (list 100 0 -40)) (list 212 32 -40))
    (check-expect (names-from-map1 (list (make-IR "doll" 21.0) (make-IR "bear" 13.0)))
                  (list "doll" "bear"))
    ```
4.  **署名の定式化 (Signature)**
    新しい抽象関数に署名（Signature）を与えます。これについては 15.2 で詳しく扱います。

新しい抽象化を行ったら、他に使える用途がないか確認します。用途が多ければ、その抽象化は本当に有用です。たとえば、`map1` を使って数値リストの各要素に 1 を加える関数は以下のように定義できます：

```racket
; List-of-numbers -> List-of-numbers
(define (add1-to-each l)
  (map1 l add1))
```

このような汎用的な関数がすでに言語の一部として提供されていることもよくあります（Chapter 16を参照）。

```racket
; Number -> [List-of Number]
; tabulates sin between n and 0 (incl.) in a list
(define (tab-sin n)
  (cond
    [(= n 0) (list (sin 0))]
    [else (cons (sin n) (tab-sin (sub1 n)))]))
```

```racket
; Number -> [List-of Number]
; tabulates sqrt between n and 0 (incl.) in a list
(define (tab-sqrt n)
  (cond
    [(= n 0) (list (sqrt 0))]
    [else (cons (sqrt n) (tab-sqrt (sub1 n)))]))
```

図92: 演習250のための類似した関数

```racket
; [List-of Number] -> Number
; computes the sum of the numbers on l
(define (sum l)
  (cond
    [(empty? l) 0]
    [else (+ (first l) (sum (rest l)))]))
```

```racket
; [List-of Number] -> Number
; computes the product of the numbers on l
(define (product l)
  (cond
    [(empty? l) 1]
    [else (* (first l) (product (rest l)))]))
```

図93: 演習251のための類似した関数

**Exercise 250.** 図92の2つの関数の抽象化である `tabulate` を設計せよ。設計が完了したら、それを使って `sqr`（平方）と `tan` の表を作成する関数を定義せよ。

**Exercise 251.** 図93の2つの関数の抽象化である `fold1` を設計せよ。

**Exercise 252.** 図94の2つの関数の抽象化である `fold2` を設計せよ。この演習と演習251を比較せよ。どちらも `product` 関数を含んでいますが、この演習は2番目の関数 `image*` が `Posn` のリストを消費して `Image` を生成するため、難易度が高くなっています。得られた設計と前演習の設計を比較し、署名の抽象化についての洞察を得よ。

```racket
; [List-of Number] -> Number
(define (product l)
  (cond
    [(empty? l) 1]
    [else (* (first l) (product (rest l)))]))

; [List-of Posn] -> Image
(define (image* l)
  (cond
    [(empty? l) emt]
    [else (place-dot (first l) (image* (rest l)))]))

; Posn Image -> Image
(define (place-dot p img)
  (place-image dot (posn-x p) (posn-y p) img))

; 描画用定数
(define emt (empty-scene 100 100))
(define dot (circle 3 "solid" "red"))
```

図94: 演習252のための類似した関数

### 15.2 署名における類似性 (Similarities in Signatures)

関数の署名（Signature）は、その再利用の鍵となります。したがって、抽象化された関数を表現するのに十分な「最も一般的な署名」を記述する方法を学ぶ必要があります。

基本的に、署名はデータ定義と同じです。どちらもデータのクラスを指定しますが、データ定義はクラスに名前を付けるのに対し、署名はそうしません。それでも、以下のコード：

```racket
; Number Boolean -> String
(define (f n b) "hello world")
```

の最初の行は、`Number` と `Boolean` を消費して `String` を生成するすべての関数のクラスを表しています。

したがって、抽象化の設計レシピは署名にも適用できます。類似した署名を比較し、相違点を強調し、それらをパラメータで置き換えます。

`cf*` と `names` の元の署名を比較してみましょう：
*   `cf*` : `[List-of Number] -> [List-of Number]`
*   `names` : `[List-of IR] -> [List-of String]`

比較すると、矢印の左側で `Number` と `IR` が異なり、右側で `Number` と `String` が異なります。
これら2つの相違点をパラメータ `X` と `Y` に置き換えると、次のようになります：

```racket
; [List-of X] -> [List-of Y]
```

このシグネチャに現れる変数 `X` と `Y` は、データ定義のパラメータ（ Chapter 14.3 ）と同じようにデータのクラス全体を表します。
これらをインスタンス化（代入）すると、元の署名が得られます：
*   `X` と `Y` に `Number` を代入すると、`cf*` の署名になります。
*   `X` に `IR`、`Y` に `String` を代入すると、`names` の署名になります。

次に、追加の関数引数を受け取る `map1` の署名を考えます。`map1` の署名は次のようになります：

```racket
; [X Y] [List-of X] [X -> Y] -> [List-of Y]
```

具体的には、`map1` は `X` という型に属する要素のリストを消費します。また、`X` の要素を消費して `Y` という（また別の）型の要素を生成する関数を消費します。そして、結果として `Y` のリストを返します。

もう1つの例として、演習252の `product` と `image*` の署名を抽象化します：
*   `product` の署名： `[List-of Number] Number [Number Number -> Number] -> Number`
*   `image*` の署名： `[List-of Posn] Image [Posn Image -> Image] -> Image`

これらを比較すると、すべての `Number` が一様に対応しているわけではなく：
1.  ある `Number` は `Posn` に対応している（リストの要素）。
2.  別の `Number` は `Image` に対応している（ベースケースと結果の型）。

したがって、2つのパラメータ `X` と `Y` を導入し、`fold2` の署名は次のようになります：

```racket
; [X Y] [List-of X] Y [X Y -> Y] -> Y
```

`X` と `Y` の両方に `Number` を代入すると `product` の署名が得られ、`X` に `Posn`、`Y` に `Image` を代入すると `image*` の署名が得られることを確認してください。

署名を抽象化するためのステップを以下にまとめます：
1.  **シグネチャの比較**: 2つの類似した関数の具体的な署名を比較し、相違点をマークします。
2.  **パラメータの抽出**: 抽象化によって追加されたパラメータが何を表しているかを特定し、対応するプレースホルダーを割り当てます。
3.  **変数の置き換え**: 相違点を表す型パラメータ（`X`, `Y`など）を導入し、統一された汎用的な署名を作成します。
4.  **検証**: 型パラメータに具体的な型を代入し、元の個々の署名が正しく復元されることを確認します。

**Exercise 253.** 以下のそれぞれの署名は関数のクラスを表しています：
1.  `[Number -> Boolean]`
2.  `[Boolean String -> Boolean]`
3.  `[Number Number Number -> Number]`
4.  `[Number -> [List-of Number]]`
5.  `[[List-of Number] -> Boolean]`

それぞれのクラスに属する具体的な関数の例を ISL で記述せよ。

**Exercise 254.** 以下の関数の署名を策定せよ：
*   `sort-n`: 数値のリストと、2つの数値を比較して真偽値を返す関数を消費し、ソートされた数値のリストを生成する。
*   `sort-s`: 文字列のリストと、2つの文字列を比較して真偽値を返す関数を消費し、ソートされた文字列のリストを生成する。

その後、2つの署名を抽象化せよ。さらに、一般化された署名が、在庫レコード（`IR`）のリストをソートする関数の署名としてインスタンス化できることを示せ。

**Exercise 255.** 以下の関数の署名を策定せよ：
*   `map-n`: 数値のリストと、数値から数値への関数を消費し、数値のリストを生成する。
*   `map-s`: 文字列のリストと、文字列から文字列への関数を消費し、文字列のリストを生成する。

その後、2つの署名を抽象化せよ。また、一般化された署名が上記 `map1` の署名としてインスタンス化できることを示せ。

### 15.3 単一の制御点 (Single Point of Control)

プログラムは文章の下書き（ドラフト）のようなものです。誤字の修正、文法エラーの修正、文章の一貫性の確保、そして重複の排除などの編集作業は、文章を良くするために不可欠です。誰も同じことを何度も繰り返す文章を読みたくはありませんし、そのようなプログラムも読みたくはありません。

重複を排除して抽象化を作成することには、多くの利点があります。定義がシンプルになり、既存の関数の潜在的な不具合（境界の不一致など）が明らかになります。しかし、最も重要な利点は、共通の機能に対して**単一の制御点 (Single Point of Control)** を作ることです。

機能の定義を1箇所にまとめることで、プログラムのメンテナンスが非常に容易になります：
*   バグ（間違い）を発見したとき、1箇所だけを修正すればよくなります。
*   新しいデータ形式に対応する必要が生じたとき、1箇所にコードを追加するだけで済みます。
*   アルゴリズムを改善したり高速化したりしたとき、1箇所の変更ですべての利用箇所が恩恵を受けます。

もしコードをコピー＆ペーストしていた場合、すべてのコピー箇所を探し出して修正しなければならず、ミスの修正漏れが発生する危険性が非常に高くなります。

したがって、次のガイドラインを強く推奨します：

> [!IMPORTANT]
> **コードをコピーして修正する代わりに、抽象化を作成せよ。**

抽象化の構築はプログラミングスキルを高めるための最も強力な練習の1つです。優れたプログラマは、重複を見つけると積極的にプログラムをリファクタリング（編集）し、新しい抽象化を構築して制御点を1箇所に集中させます。

### 15.4 テンプレートからの抽象化 (Abstractions from Templates)

リストを処理する多くの関数は、データ定義から自動的に導かれる共通のテンプレートに従っています。したがって、関数が互いに似通った形になるのは必然です。

実は、私たちは個々の関数からだけでなく、**テンプレートそのものから直接抽象化を作成する**ことができます。リストを走査する関数の基本テンプレートを思い出してください：

```racket
(define (fun-for-l l)
  (cond
    [(empty? l) ...]
    [else (... (first l) ... (fun-for-l (rest l)) ...)]))
```

このテンプレートには、各節に1つずつ、合計2つの「空欄 (gap)」があります。リスト処理関数を定義するとき、最初の節の空欄をベース値で埋め、2番目の節の空欄を「組み合わせる（結合する）関数」で埋めます。この結合関数は、リストの最初の要素と、残りのリストに対する再帰呼び出しの結果を組み合わせます。

この仕組みをパラメータ化して抽象関数を定義すると、次のようになります：

```racket
; [X Y] [List-of X] Y [X Y -> Y] -> Y
(define (reduce l base combine)
  (cond
    [(empty? l) base]
    [else
     (combine (first l)
              (reduce (rest l) base combine))]))
```

この `reduce` を使うと、リスト処理関数の多くを1行で定義できるようになります。たとえば、数値のリストの総和 `sum` と総乗 `product` は次のように再定義できます：

```racket
; [List-of Number] -> Number
(define (sum lon) (reduce lon 0 +))

; [List-of Number] -> Number
(define (product lon) (reduce lon 1 *))
```

`sum` では、空リストの場合のベース値は 0 であり、組み合わせる関数は `+` です。`product` では、ベース値は 1 であり、組み合わせる関数は `*` です。このように、多くのリスト処理関数が `reduce` を使って簡潔に再定義できます。

---

## 17 無名関数 (Nameless Functions)

### 17.1 lambda から生まれる関数 (Functions from lambda)

`lambda` の構文は次のとおりです：

```racket
(lambda (variable-1 ... variable-N) expression)
```

特徴はキーワード `lambda` です。続いて括弧で囲まれた変数列、そして結果を計算する式があります。

例（1引数）：

```racket
(lambda (x) (expt 10 x))
(lambda (x) (if (> x 0) x (- 0 x)))
(lambda (x) (string-append "hello " x))
```

これらは無名関数です。インタラクションエリアで直接使用できます。

### 17.2 lambda を使った計算 (Computing with lambda)

`lambda` 式は関数値として評価されます。

### 17.3 lambda を使った抽象化 (Abstracting with lambda)

`lambda` を使ってその場で関数を作成し、`map` や `filter` と組み合わせます。

```racket
(map (lambda (x) (* x x)) (list 1 2 3))
```

### 17.4 lambda を使った仕様 (Specifying with lambda)

テストケースや目的文で `lambda` を使って動作を指定できます。

### 17.5 lambda を使った表現 (Representing with lambda)

`lambda` は関数を値として表現するための強力な手段です。
