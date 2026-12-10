# III 抽象化 (Abstraction)

## 導入：抽象化の必要性

多くのデータ定義と関数定義は似ています。例えば、Stringのリストの定義はNumberのリストの定義と、データクラスの名前と「String」「Number」という単語の2箇所しか異なりませ。同様に、Stringのリストから特定の文字列を探す関数は、Number of listsから特定の数を探す関数とほとんど区別がつきません。

経験から、このような類似性は問題を引き起こすことがわかっています。類似性は、プログラマがコードを（物理的または精神的に）コピーすることから生じます。プログラマが別の問題に直面したとき、既存の解決策をコピーして新しい問題に合わせて修正します。この行動は「本物の」プログラミングだけでなく、スプレッドシートや数学的モデリングの世界でも見られます。

しかし、コードのコピーは以下のような問題を引き起こします：
- ミスのコピー
- 同じ修正を多くのコピーに適用する必要性
- 基礎データ定義が変更されたときにすべてのコピーを探して修正するコスト

このプロセスは高価でエラーが発生しやすく、プログラミングチームに不必要なコストを課します。

良いプログラマは、プログラミング言語が許す限り類似性を排除しようとします。

> 「プログラムはエッセイのようなものです。最初のバージョンは下書きであり、下書きには編集が必要です。」

「排除する」とは、プログラマがプログラムの最初のドラフトを書き留め、類似性（および他の問題）を見つけ、それらを取り除くことを意味します。最後のステップでは、**抽象化**を行うか、既存の（抽象化された）関数を使用します。このプロセスを何度か繰り返すことで、プログラムを満足のいく形にすることがよくあります。

このパートの前半では、関数とデータ定義の類似性を抽象化する方法を示します。プログラマはこのプロセスの結果も「抽象化」と呼びます。後半は、既存の抽象化の使用と、このプロセスを容易にする新しい言語要素についてです。このパートの例はリストの領域から取られていますが、考え方は普遍的に適用可能です。

---

## 14 類似性はどこにでもある (Similarities Everywhere)

Arbitrarily Large Data の演習（の一部）を解いた人は、多くの解決策が似ていることを知っているでしょう。実際、類似性は、ある問題の解決策をコピーして次の問題の解決策を作成する誘惑に駆られるかもしれません。

しかし、**thou shall not steal code**（コードを盗んてはならない）、たとえ自分のコードであってもです。代わりに、類似したコード片を**抽象化**しなければなりません。この章では、その抽象化の方法を教えます。

私たちの手段は「Intermediate Student Language」（ISL）に特有のものです。

DrRacket で、「Language」メニューの「How to Design Programs」サブメニューから「Intermediate Student」を選択してください。

ほとんどすべての他のプログラミング言語も同様の手段を提供しています。オブジェクト指向言語では、追加の抽象化メカニズムが見つかるかもしれません。いずれにせよ、これらのメカニズムは本章で述べる基本的な特性を共有しており、ここで説明する設計の考え方は他の文脈でも適用されます。

### 14.1 関数における類似性 (Similarities in Functions)

設計レシピは、関数の基本的な組織を決定します。なぜなら、テンプレートは関数の目的に関係なくデータ定義から作成されるからです。したがって、同じ種類のデータを消費する関数は似ているのは当然です。

以下は2つの非常に似た関数です（図86）：

```racket
; Los -> Boolean
; does l contain "dog"
(define (contains-dog? l)
  (cond
    [(empty? l) #false]
    [else
     (or
      (string=? (first l) "dog")
      (contains-dog? (rest l)))]))
```

```racket
; Los -> Boolean
; does l contain "cat"
(define (contains-cat? l)
  (cond
    [(empty? l) #false]
    [else
     (or
      (string=? (first l) "cat")
      (contains-cat? (rest l)))]))
```

図86: 2つの類似した関数

これらの関数はほぼ区別がつきません。各々は文字列のリストを消費し、本体は2つの節を持つ cond 式で構成されます。入力が空リストなら #false を返し、or を使って最初の要素が目的の文字列かどうかを調べ、そうでなければ再帰的に残りを調べます。唯一の違いは比較する文字列です（図86の "dog" と "cat"）。

良いプログラマは、このような密接に関連する関数を複数定義するのを避けます。代わりに、探す文字列を追加の引数として受け取る1つの汎用関数を定義します：

```racket
; String Los -> Boolean
; determines whether l contains the string s
(define (contains? s l)
  (cond
    [(empty? l) #false]
    [else
     (or (string=? (first l) s)
         (contains? s (rest l)))]))
```

これで contains-dog? と contains-cat? は1行で定義できます：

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

図87: 2つの類似した関数、再考

これが**関数的抽象化 (Functional Abstraction)** です。異なるバージョンの関数を抽象化することは、プログラムから類似性を排除する一つの方法であり、類似性を排除することで、長期にわたってプログラムを健全に維持することが容易になります。

**Exercise 235.** `contains?` を使って "atom", "basic", "zoo" を探す関数を定義せよ。

**Exercise 236.** 次の2つの関数のテストスイートを作成せよ：

```racket
; Lon -> Lon
; adds 1 to each item on l
(define (add1* l)
  (cond
    [(empty? l) '()]
    [else
     (cons (add1 (first l)) (add1* (rest l)))]))
```

```racket
; Lon -> Lon
; adds 5 to each item on l
(define (plus5 l)
  (cond
    [(empty? l) '()]
    [else
     (cons (+ (first l) 5) (plus5 (rest l)))]))
```

これらを抽象化せよ。抽象化した関数を使って上記2つを1行で再定義し、テストで確認せよ。最後に、各数から2を引く関数を設計せよ。

### 14.2 異なる類似性 (Different Similarities)

`contains-dog?` と `contains-cat?` のケースでは抽象化は簡単に見えました。2つの関数定義を比較し、リテラル文字列を関数パラメータに置き換え、元の関数が抽象関数を使って簡単に定義できることを確認するだけでした。この種の抽象化は非常に自然なため、本書の前半2つのパートでも特に断ることなく登場していました。

本節では、これと同じ原理が、より強力な抽象化の形態をどのように生み出すかを示します。図88を見てください。どちらの関数も数値のリストと閾値を消費します。左側は閾値未満のすべての数値のリストを生成し、右側は閾値を超えるすべての数値のリストを生成します。

```racket
; Lon Number -> Lon
; select those numbers on l
; that are below t
(define (small l t)
  (cond
    [(empty? l) '()]
    [else
     (cond
       [(< (first l) t) (cons (first l) (small (rest l) t))]
       [else (small (rest l) t)])]))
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
       [(> (first l) t) (cons (first l) (large (rest l) t))]
       [else (large (rest l) t)])]))
```

図88: さらに2つの類似した関数

この2つの関数は、与えられたリストの数値が結果の一部になるべきかどうかを決定する「比較演算子」の1箇所だけが異なります。左側の関数は `<` を使用し、右側は `>` を使用しています。それ以外は、関数名を除いて2つの関数は同一です。

最初の例に従って、追加のパラメータを使ってこれら2つの関数を抽象化しましょう。今回は、追加のパラメータは文字列ではなく、比較演算子（関数）を表します：

```racket
(define (extract R l t)
  (cond
    [(empty? l) '()]
    [else
     (cond
       [(R (first l) t)
        (cons (first l) (extract R (rest l) t))]
       [else
        (extract R (rest l) t)])]))
```

この新しい関数を適用するには、3つの引数を指定する必要があります：2つの数値を比較する関数 `R`、数値のリスト `l`、そして閾値 `t` です。この関数は、`(R i t)` が `#true` に評価される `l` 内のすべての要素 `i` を抽出します。

> [!NOTE]
> ここで、この定義が意味をなすのか疑問に思うかもしれません。私たちは何の苦労もなく、「関数を消費する関数」を作成しました。微分演算や不定積分を学んだことがあるなら、これらが関数を消費して関数を生成する関数であることを知っているでしょう。しかし、本コースではその知識を仮定しません。私たちの単純な学習言語 ISL はこのような関数をサポートしており、このような関数を定義することは優れたプログラマの最も強力なツールの1つです。

テストを実行すると、`(extract < l t)` が `(small l t)` と同じ結果を計算することがわかります：

```racket
(check-expect (extract < '() 5) (small '() 5))
(check-expect (extract < '(3) 5) (small '(3) 5))
(check-expect (extract < '(1 6 4) 5) (small '(1 6 4) 5))
```

同様に、`(extract > l t)` は `(large l t)` と同じ結果を生成します。つまり、元の2つの関数を次のように再定義できます：

```racket
; Lon Number -> Lon
(define (small-1 l t) (extract < l t))

; Lon Number -> Lon
(define (large-1 l t) (extract > l t))
```

重要な洞察は、`small-1` と `large-1` が1行で定義できることだけではありません。`extract` のような抽象関数があれば、他の場所でも有効に活用できます：
*   `(extract = l t)`: `l` 内の `t` と等しい数値をすべて抽出します。
*   `(extract <= l t)`: `l` 内の `t` 以下の数値をすべて抽出します。
*   `(extract >= l t)`: `l` 内の `t` 以上の数値をすべて抽出します。

実際、`extract` の第1引数は ISL の定義済み演算である必要はありません。2つの引数を消費して真偽値を生成する任意の関数を使用できます。次の例を考えてみましょう：

```racket
; Number Number -> Boolean
; is the area of a square with side x larger than c
(define (squared>? x c)
  (> (* x x) c))
```

すなわち、`squared>?` は平方 $x^2 > c$ が成り立つかどうかを検査し、`extract` で使用できます：

```racket
(extract squared>? (list 3 4 5) 10)
```

この適用により、`(list 3 4 5)` の中で平方した値が 10 より大きい数値（この場合は 4 と 5）が抽出されます。

**Exercise 237.** DrRacket で `(squared>? 3 10)` と `(squared>? 4 10)` を評価せよ。`(squared>? 5 10)` はどうなるか。

抽象化された関数定義は、元の関数よりも便利になり得ることがわかりました。たとえば、`contains?` は `contains-dog?` や `contains-cat?` よりも便利であり、`extract` は `small` や `large` よりも便利です。抽象化のこれらの利点は、文書作成、スプレッドシート、小さなアプリ、大規模な産業プロジェクトなど、あらゆるレベルのプログラミングで得られます。

また、抽象化のもう1つの重要な側面は、これらの関数に対して**単一の制御点 (Single Point of Control)** を持てることです。抽象関数に間違いがあることが判明した場合、その定義を修正するだけで、他のすべての定義も修正されます。同様に、抽象関数の計算を高速化する方法を見つければ、この関数を使用して定義されたすべての関数が追加の労力なしに改善されます。

```racket
; Nelon -> Number
; determines the smallest number on l
(define (inf l)
  (cond
    [(empty? (rest l)) (first l)]
    [else
     (if (< (first l) (inf (rest l)))
         (first l)
         (inf (rest l)))]))
```

```racket
; Nelon -> Number
; determines the largest number on l
(define (sup l)
  (cond
    [(empty? (rest l)) (first l)]
    [else
     (if (> (first l) (sup (rest l)))
         (first l)
         (sup (rest l)))]))
```

図89: リスト内の最小値（inf）と最大値（sup）の探索

**Exercise 238.** 図89の2つの関数を1つの関数に抽象化せよ。どちらも空でない数値のリスト（Nelon）を消費し、1つの数値を生成します。左側はリスト内の最小値を生成し、右側は最大値を生成します。

抽象関数を用いて `inf-1` と `sup-1` を定義せよ。以下の2つのリストでテストせよ：

```racket
(list 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1)
(list 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25)
```

なぜこれらの関数は長いリストの一部で遅くなるのか。
元の関数を `min`（2つの数値から小さい方を選択）および `max`（大きい方を選択）を使って修正せよ。その後、再度抽象化し、`inf-2` と `sup-2` を定義して、同じ入力でテストせよ。なぜこれらのバージョンははるかに高速になるのか。

### 14.3 データ定義における類似性 (Similarities in Data Definitions)

ここで、次の2つのデータ定義を詳しく見てみましょう：

```racket
; An Lon (List-of-numbers) is one of:
; – '()
; – (cons Number Lon)
```

```racket
; An Los (List-of-strings) is one of:
; – '()
; – (cons String Los)
```

左側は数値のリストを導入し、右側は文字列のリストを記述しています。そして、これら2つのデータ定義は非常に似ています。類似した関数と同様に、2つのデータ定義は異なる名前を使用していますが、名前は任意であるためこれは重要ではありません。唯一の本当の違いは、2番目の節の `cons` の最初の位置にあり、リストがどのような種類の要素を含むかを指定している点です。

この1つの違いを抽象化するために、データ定義を関数であるかのように扱います。パラメータを導入し、異なる型（要素）を参照していた場所にこのパラメータを使用します：

```racket
; A [List-of ITEM] is one of:
; – '()
; – (cons ITEM [List-of ITEM])
```

このような抽象的なデータ定義を**パラメータ化されたデータ定義 (Parametric Data Definitions)** と呼びます。大雑把に言えば、パラメータ化されたデータ定義は、関数が特定の値から抽象化するのと同様に、特定のデータコレクションへの参照から抽象化します。

問題は、もちろん、これらのパラメータがどのような範囲をとるかです。関数のパラメータが「未知の値」を表すのに対し、データ定義のパラメータは「データのクラス全体（型）」を表します。パラメータ化されたデータ定義に具体的なデータコレクションの名前を割り当てるプロセスを**インスタンス化 (Instantiation)** と呼びます。以下は `List-of` 抽象化のサンプルインスタンス化です：
*   `[List-of Number]` と書くとき、`ITEM` が `Number` を表すため、これは `List-of-numbers` の別名になります。
*   同様に、`[List-of String]` は `List-of-strings` と同じデータクラスを定義します。
*   以下のような在庫レコード `IR` のクラスを定義した場合：
    ```racket
    (define-struct IR [name price])
    ; An IR is a structure: (make-IR String Number)
    ```
    `[List-of IR]` は在庫レコードのリストの名前になります。

慣例として、データ定義のパラメータには大文字の名前（例：`ITEM`, `X`, `Y`）を使用します。

この抽象データ定義が正当であることを確認するには、パラメータ `ITEM` に実際のデータ定義名（たとえば `Number`）を代入し、自己参照（再帰）を展開してみます。得られる定義は従来の数値リストの定義と完全に一致します。

2番目の例として、次の構造体定義から始めましょう：

```racket
(define-struct point [hori veri])
```

この構造体タイプを使用する2つの異なるデータ定義を示します：

```racket
; A Pair-boolean-string is a structure:
;    (make-point Boolean String)

; A Pair-number-image is a structure:
;    (make-point Number Image)
```

この場合、データ定義は2箇所で異なります。`hori` フィールドに対応する違いと、`veri` フィールドに対応する違いです。したがって、抽象データ定義を作成するには2つのパラメータを導入する必要があります：

```racket
; A [CP H V] is a structure:
;    (make-point H V)
```

ここで、`H` は `hori` フィールドのデータコレクション用のパラメータであり、`V` は `veri` フィールドに表示されるデータコレクション用のパラメータです。

2つのパラメータを持つデータ定義をインスタンス化するには、データコレクションの2つの名前が必要です。パラメータに `Number` と `Image` を使用すると、数値と画像を組み合わせたポイント構造体のコレクションを記述する `[CP Number Image]` が得られます。対照的に、`[CP Boolean String]` は真偽値と文字列をポイント構造体で組み合わせます。

**Exercise 239.** 2つの要素のリストは、ISLプログラミングで頻繁に使用されるもう1つのデータ形式です。以下は、2つのパラメータを持つデータ定義です：

```racket
; A [List X Y] is a list:
;    (cons X (cons Y '()))
```

この定義をインスタンス化して、以下のデータクラスを記述せよ：
1.  数値のペア（`Number` と `Number`）
2.  数値と1Stringのペア
3.  文字列と真偽値のペア

また、これら3つのデータ定義のそれぞれについて、具体的な例を1つずつ作成せよ。

パラメータ化されたデータ定義が得られたら、それらを組み合わせて大きな効果を得ることができます。次の定義を考えてみましょう：

```racket
; [List-of [CP Boolean Image]]
```

最も外側の表記は `[List-of ...]` であり、これはリストを扱っていることを意味します。このリストがどのようなデータを含むかという問いに答えるには、内部の式を調べる必要があります：`[CP Boolean Image]`。これは真偽値と画像をポイント内で組み合わせたものです。含意として、上記は真偽値と画像を組み合わせたポイントのリストです。同様に、

```racket
; [CP Number [List-of Image]]
```

は、1つの数値と画像のリストを組み合わせた `CP` のインスタンス化です。

**Exercise 240.** 奇妙ですが類似した次の2つのデータ定義があります：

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

どちらのデータ定義も、次の構造体定義に依存しています：

```racket
(define-struct layer [stuff])
```

両者について具体例を作成せよ。2つを抽象化したデータ定義を作成せよ。そして、抽象定義をインスタンス化して元の定義を復元せよ。

**Exercise 241.** `NEList-of-temperatures` と `NEList-of-Booleans` の定義を比較せよ。そして、空でないリストを表す抽象データ定義 `NEList-of` を策定せよ。

**Exercise 242.** 以下は、もう1つのパラメータ化されたデータ定義です：

```racket
; A [Maybe X] is one of:
; – #false
; – X
```

これらのデータ定義を解釈せよ：`[Maybe String]`, `[Maybe [List-of String]]`, `[List-of [Maybe String]]`。

次の関数署名は何を意味するか：

```racket
; String [List-of String] -> [Maybe [List-of String]]
; returns the remainder of los starting with s
; #false otherwise
(check-expect (occurs "a" (list "b" "a" "d" "e")) (list "d" "e"))
(check-expect (occurs "a" (list "b" "c" "d")) #false)
(define (occurs s los) los)
```

設計レシピの残りのステップを実行せよ。

### 14.4 関数は値である (Functions Are Values)

本パートの関数は、プログラムの評価に関する私たちの理解を拡張します。関数が数値だけでなく、文字列や画像を消費することは理解しやすいでしょう。構造体やリストは少し拡張が必要ですが、結局のところ有限の「もの」です。しかし、関数を消費する関数は奇妙に思えます。実際、このアイデア自体が最初のインターメッツォ（BSL）の規則に2つの方法で違反しています：
1.  プリミティブや関数の名前が、適用式の引数として使用されている。
2.  パラメータが、適用式の「関数位置」で使用されている。

問題を詳しく説明すると、ISLの文法がBSLとどのように異なるかがわかります。第1に、式言語は定義内の関数名とプリミティブ演算の名前を含めるべきです。第2に、適用式の最初の位置は、関数名やプリミティブ演算以外のもの（変数や関数のパラメータなど）を許容しなければなりません。

文法への変更は評価規則への変更を要求するように見えますが、変更されるのは「値の集合」だけです。具体的には、関数を関数の引数として受け入れるために、最も単純な変更は「関数やプリミティブ演算もまた値である」とすることです。

**Exercise 243.** DrRacket の定義領域に以下が含まれていると仮定します：

```racket
(define (f x) x)
```

以下の式のうち、値（値の定義を満たすもの）を特定せよ：
1.  `(cons f '())`
2.  `(f f)`
3.  `(cons f (cons 10 (cons (f 10) '())))`

なぜそれらが値である（または値でない）のかを説明せよ。

**Exercise 244.** 次の記述がISLにおいて合法（文法的に正しい）である理由を論じよ：
1.  `(define (f x) (x 10))`
2.  `(define (f x) (x f))`
3.  `(define (f x y) (x 'a y 'b))`

あなたの推論を説明せよ。

**Exercise 245.** `function=at-1.2-3-and-5.775?` 関数を設計せよ。数値から数値への2つの関数が与えられたとき、この関数は、1.2、3、および -5.775 に対して2つの関数が同じ結果を生成するかどうかを判定します。

数学者は、同じ入力が与えられたときに同じ結果を計算する場合、2つの関数は等しいと言います。数値から数値への2つの関数が等しいかどうかを判定する一般関数 `function=?` を定義することは可能でしょうか。もし可能なら定義せよ。不可能なら、その理由を説明し、これが「簡単に定義できるアイデアであるにもかかわらず、その関数を定義できない最初の例」に遭遇したことを意味するインプリケーションを考慮せよ。

### 14.5 関数を使った計算 (Computing with Functions)

BSL+ から ISL への移行により、関数を引数として使用し、適用式の最初の位置にパラメータ名を使用できるようになりました。DrRacket はこれらの位置にある名前を他の場所と同様に処理しますが、当然ながら結果として関数を期待します。驚くべきことに、代数の法則を単純に適用するだけで、ISL プログラムを評価することができます。

`extract` の評価がどのように機能するかを見てみましょう。明らかに、

```racket
(extract < '() 5) == '()
```

が成り立ちます。「Intermezzo 1」の代入モデルを使用して、関数の本体で計算を続けることができます。パラメータ `R`, `l`, `t` が、引数 `<`, `'()`, `5` にそれぞれ置き換えられます。ここからは、条件式の評価から始まるプレーンな計算です：

```racket
==
(cond
  [(empty? '()) '()]
  [else
   (cond
     [(< (first '()) 5)
      (cons (first '()) (extract < (rest '()) 5))]
     [else (extract < (rest '()) 5)])])
==
(cond
  [#true '()]
  [else
   (cond
     [(< (first '()) 5)
      (cons (first '()) (extract < (rest '()) 5))]
     [else (extract < (rest '()) 5)])])
== '()
```

次に、要素が1つのリストを考えます：

```racket
(extract < (cons 4 '()) 5)
```

リストの唯一の要素は 4 であり、`(< 4 5)` は真であるため、結果は `(cons 4 '())` になるはずです。評価の最初のステップは次のようになります：

```racket
(extract < (cons 4 '()) 5)
==
(cond
  [(empty? (cons 4 '())) '()]
  [else
   (cond
     [(< (first (cons 4 '())) 5)
      (cons (first (cons 4 '()))
            (extract < (rest (cons 4 '())) 5))]
     [else (extract < (rest (cons 4 '())) 5)])])
```

やはり、`R` は `<`, `l` は `(cons 4 '())`, `t` は `5` に置き換えられます。残りは簡単です：

```racket
(cond
  [(empty? (cons 4 '())) '()]
  [else
   (cond
     [(< (first (cons 4 '())) 5)
      (cons (first (cons 4 '()))
            (extract < (rest (cons 4 '())) 5))]
     [else (extract < (rest (cons 4 '())) 5)])])
==
(cond
  [#false '()]
  [else
   (cond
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

ここが重要なステップであり、代入された位置で `<` が実際に使用されています。そして、計算が続きます：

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

最後の例は、2つの要素のリストへの適用です：

```racket
(extract < (cons 6 (cons 4 '())) 5)
== (extract < (cons 4 '()) 5)
== (cons 4 (extract < '() 5))
== (cons 4 '())
```

ステップ 1 は、閾値未満でない場合に `extract` がリストの最初の要素を除外するケースを扱っています。

**Exercise 246.** DrRacket の Stepper（ステップ実行）を使用して、最後の計算のステップ 1 を確認せよ。

**Exercise 247.** DrRacket の Stepper を使用して `(extract < (cons 8 (cons 4 '())) 5)` を評価せよ。

**Exercise 248.** DrRacket の Stepper で `(squared>? 3 10)` と `(squared>? 4 10)` を評価せよ。

次の対話を考えてみます：
```racket
> (extract squared>? (list 3 4 5) 10)
(list 4 5)
```
Stepper が示すステップの一部を以下に示します：
```racket
(extract squared>? (list 3 4 5) 10)
; (1) ==
(cond
  [(empty? (list 3 4 5)) '()]
  [else
   (cond
     [(squared>? (first (list 3 4 5)) 10)
      (cons (first (list 3 4 5)) (extract squared>? (rest (list 3 4 5)) 10))]
     [else (extract squared>? (rest (list 3 4 5)) 10)])])

; (2) == ... ==
(cond
  [(squared>? 3 10)
   (cons (first (list 3 4 5)) (extract squared>? (rest (list 3 4 5)) 10))]
  [else (extract squared>? (rest (list 3 4 5)) 10)])
```
Stepper を使用して、行 (1) から (2) へのステップを確認せよ。さらにステップを進めて、ステップ (2) から最終結果までの隙間を埋めよ。各ステップを代入モデルや関数の評価ルールを用いて説明せよ。

**Exercise 249.** 関数は「値」であり、引数、結果、リストの要素になり得ます。以下の定義と式を DrRacket の定義ウィンドウに入力し、Stepper を使ってこのプログラムがどのように動作するかを調べよ：

```racket
(define (f x) x)
(cons f '())
(f f)
(cons f (cons 10 (cons (f 10) '())))
```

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

抽象関数を使うには、引数として関数が必要です。それらは、既存のプリミティブ関数、ティーチパックの関数、あるいは自分で定義した関数であることがあります。

- `(build-list n add1)` は `(list 1 ... n)` を作ります。
- `(foldr cons another-list a-list)` は、`a-list` と `another-list` の項目をひとつのリストに連結します。
- `(foldr above empty-image images)` は、与えられた画像を縦に積み重ねます。

一方で、単純な補助関数を定義する必要が生じることもあります。その定義は、たいていたった1行です。次の `filter` の使い方を考えてみましょう。

```racket
; [List-of IR] Number -> Boolean
(define (find l th)
  (local (; IR -> Boolean
          (define (acceptable? ir)
            (<= (IR-price ir) th)))
    (filter acceptable? l)))
```

これは、在庫リストのうち、価格が `th` 以下の品物をすべて見つけます。補助関数はほとんど自明なのに、その定義に3行を使っています。

この状況は、言語の改良を必要としています。プログラマは、こうした小さくて取るに足らない関数を、たいした手間なしに作れるべきです。私たちの教育用言語の階層の次のレベルである「Intermediate Student Language with `lambda`」は、名前のない関数 (nameless function) という新しい概念でこの問題を解決します。この章では、その構文、意味、実践上の使い方を紹介します。`lambda` を使えば、上の定義は概念的には1行になります。

> **注 (Note):** まだなら、DrRacket の「言語」メニューにある「How to Design Programs」サブメニューから、「Intermediate Student with lambda」を選んでください。`lambda` の歴史は、プログラミングとプログラミング言語設計の初期の歴史と深く結びついています。

```racket
; [List-of IR] Number -> Boolean
(define (find l th)
  (filter (lambda (ir) (<= (IR-price ir) th)) l))
```

最初の2つの節は `lambda` の仕組みを扱います。残りの節では、`lambda` を抽象化の具体化、テストと仕様の記述、そして無限のデータの表現に使います。

### 17.1 lambda から生まれる関数 (Functions from lambda)

`lambda` の構文は単純です。

```racket
(lambda (variable-1 ... variable-N) expression)
```

特徴はキーワード `lambda` です。キーワードのあとに、括弧で囲まれた変数の並びが続きます。最後は任意の式で、パラメータに値が与えられたときの関数の結果を計算します。

いずれも引数を1つ消費する、単純な例を3つ挙げます。

- `(lambda (x) (expt 10 x))` は、引数が数であると仮定して、10 のその数乗を計算します。
- `(lambda (n) (string-append "To " n ","))` は、与えられた文字列から、`string-append` を使って宛名を合成します。
- `(lambda (ir) (<= (IR-price ir) th))` は `IR` 構造体に対する関数で、価格を取り出して `th` と比べます。

`lambda` の仕組みを理解するひとつの方法は、`local` 式の略記と見ることです。たとえば、

```racket
(lambda (x) (* 10 x))
```

は、次の式の省略形です。

```racket
(local ((define (some-name x) (* 10 x)))
  some-name)
```

> **注 (Note):** `lambda` をこのように捉えると、`local` を使った計算の規則がなぜ複雑なのかが、あらためてわかります。

この「トリック」は、`some-name` が関数の本体に現れないかぎり、一般に成り立ちます。つまり、`lambda` は誰も知らない名前をもつ関数を作る、ということです。誰も名前を知らないのなら、いっそ名前がないことにしてもかまいません。

`lambda` 式から作った関数を使うには、それを正しい数の引数に適用します。期待どおりに動きます。

```racket
> ((lambda (x) (expt 10 x)) 2)
100

> ((lambda (name rst) (string-append name ", " rst))
   "Robby"
   "etc.")
"Robby, etc."

> ((lambda (ir) (<= (IR-price ir) th))
   (make-IR "bear" 10))
#true
```

2番目のサンプル関数は2つの引数を必要とすること、そして最後の例は、定義領域に次のような `th` の定義があることを仮定していることに注意してください。

```racket
(define th 20)
```

最後の例の結果が `#true` なのは、在庫レコードの価格フィールドが 10 であり、10 は 20 より小さいからです。

重要なのは、これらの無名関数を、関数が必要な場所ならどこでも使えることです。図95の抽象化と組み合わせることもできます。

```racket
> (map (lambda (x) (expt 10 x))
       '(1 2 3))
(list 10 100 1000)

> (foldl (lambda (name rst)
           (string-append name ", " rst))
         "etc."
         '("Matthew" "Robby"))
"Robby, Matthew, etc."

> (filter (lambda (ir) (<= (IR-price ir) th))
          (list (make-IR "bear" 10)
                (make-IR "doll" 33)))
(list (make-IR ...))
```

> **注 (Note):** 点々は出力の一部ではありません。

ここでも、最後の例は `th` の定義を仮定しています。

**練習問題 279 (Exercise 279).** 次のうち、正しい `lambda` 式はどれか判定しなさい。

- `(lambda (x y) (x y y))`
- `(lambda () 10)`
- `(lambda (x) x)`
- `(lambda (x y) x)`
- `(lambda x 10)`

なぜ正しいのか、あるいは正しくないのかを説明しなさい。迷ったら、DrRacket のインタラクション領域で試してみなさい。

**練習問題 280 (Exercise 280).** 次の式の結果を計算しなさい。

```racket
((lambda (x y) (+ x (* x y)))
 1 2)

((lambda (x y)
   (+ x
      (local ((define z (* y y)))
        (+ (* 3 z) (/ 1 x)))))
 1 2)

((lambda (x y)
   (+ x
      ((lambda (z)
         (+ (* 3 z) (/ 1 z)))
       (* y y))))
 1 2)
```

結果は DrRacket で確かめなさい。

**練習問題 281 (Exercise 281).** 次のそれぞれについて `lambda` 式を書きなさい。

- 数を消費し、それが 10 より小さいかどうかを判定する。
- 2つの数を掛け合わせ、結果を文字列にする。
- 自然数を消費し、偶数なら 0、奇数なら 1 を返す。
- 2つの在庫レコードを消費し、価格で比較する。
- 与えられた `Image` の、与えられた `Posn` に赤い点を加える。

これらの関数をインタラクション領域でどう使うかを示しなさい。

### 17.2 lambda を使った計算 (Computing with lambda)

`lambda` がある種の `local` の略記であるという洞察は、定数定義と関数定義も結びつけます。関数定義をそのまま受け入れる代わりに、`lambda` をもうひとつの基本概念と見なして、関数定義は、右辺に `lambda` 式をもつ普通の定数定義の略記だ、と言うこともできます。

具体例で見るのがいちばんです。

```racket
(define (f x)
  (* 10 x))
```

は、次の省略形です。

```racket
(define f
  (lambda (x)
     (* 10 x)))
```

この1行が言っているのは、関数定義が2つのステップから成るということです。関数の作成と、その命名です。ここで、右辺の `lambda` は、[image: pict_124.png] を計算する、引数 `x` ひとつの関数を作ります。その `lambda` 式に `f` という名前をつけるのが `define` です。関数に名前をつけるのには、2つの別々の理由があります。一方で、関数はたいてい他の関数から複数回呼び出されるので、呼び出すたびに `lambda` で関数を書き下したくはありません。他方で、関数は再帰的な形のデータを処理するために再帰的であることが多く、名前をつければ再帰関数を簡単に作れます。

**練習問題 282 (Exercise 282).** 上の定義を DrRacket で試しなさい。

さらに、次を定義領域に加えなさい。ただし、左側の `f` は `f-plain` に、右側の `f` は `f-lambda` に名前を変えておきます。

```racket
; Number -> Boolean
(define (compare x)
  (= (f-plain x) (f-lambda x)))
```

そして、

```racket
(compare (random 100000))
```

を何度か実行して、2つの関数があらゆる入力で一致することを確かめなさい。

関数定義が定数定義の略記にすぎないなら、関数名をその `lambda` 式で置き換えられます。

```racket
(f (f 42))
==
((lambda (x) (* 10 x)) ((lambda (x) (* 10 x)) 42))
```

ところが奇妙なことに、この置き換えは、私たちが知っている文法に違反する式を作り出すように見えます。正確には、関数の位置に `lambda` 式がある関数適用式ができます。

要点は、ISL+ の文法が ISL の文法と2つの点で異なることです。ISL+ にはもちろん `lambda` 式がありますが、それに加えて、関数適用の関数の位置に任意の式を書けます。つまり、関数適用に進む前に、関数の位置を評価する必要があるかもしれません。しかし、たいていの式をどう評価するかは、もう知っています。もちろん本当の違いは、式の評価が `lambda` 式を生み出しうることです。関数は本当に値なのです。次の文法は、「Intermezzo 1: Beginning Student Language」の文法を改訂して、これらの違いをまとめたものです。

```
expr  = ...
      | (expr expr ...)

value = ...
      | (lambda (variable variable ...) expr)
```

> **注 (Note):** `lambda` を1920年代後半に考案したアロンゾ・チャーチ (Alonzo Church) は、関数の統一的な理論を作ることを望んでいました。彼はベータ公理を、おおよそ次のように述べています。その研究から、理論的には、`lambda` があれば言語に `local` は要らないことがわかっています。しかし、その考えを正しく説明するには、このページの余白は狭すぎます。興味があれば、Y コンビネータについて調べてみてください。

本当に知っておくべきなのは、`lambda` 式を引数に適用したときの評価の仕方で、これは驚くほど単純です。

```racket
((lambda (x-1 ... x-n) f-body) v-1 ... v-n) == f-body
; with all occurrences of x-1 ... x-n
; replaced with v-1 ... v-n, respectively [beta-v]
```

つまり、`lambda` 式の適用は、普通の関数の適用と同じように進みます。関数のパラメータを実際の引数の値で置き換え、関数の本体の値を計算します。

この章の最初の例にこの法則を使うと、次のようになります。

```racket
((lambda (x) (* 10 x)) 2)
==
(* 10 2)
==
20
```

2番目の例も、同様に進みます。

```racket
((lambda (name rst) (string-append name ", " rst))
 "Robby" "etc.")
==
(string-append "Robby" ", " "etc.")
==
"Robby, etc."
```

ストップ！ 自分の直観を使って、3番目の例を計算してみてください。

```racket
((lambda (ir) (<= (IR-price ir) th))
 (make-IR "bear" 10))
```

`th` は 10 以上であると仮定します。

**練習問題 283 (Exercise 283).** DrRacket のステッパが `lambda` を扱えることを確かめなさい。それを使って3番目の例を1ステップずつたどり、さらに次の式を DrRacket がどう評価するかも調べなさい。

```racket
(map (lambda (x) (* 10 x))
     '(1 2 3))

(foldl (lambda (name rst)
         (string-append name ", " rst))
       "etc."
       '("Matthew" "Robby"))

(filter (lambda (ir) (<= (IR-price ir) th))
        (list (make-IR "bear" 10)
              (make-IR "doll" 33)))
```

**練習問題 284 (Exercise 284).** 次の式の評価をステップごとにたどりなさい。

```racket
((lambda (x) x) (lambda (x) x))
```

次に、こちらもたどりなさい。

```racket
((lambda (x) (x x)) (lambda (x) x))
```

ストップ！ 次に何を試すべきだと思いますか。

そうです、次を評価してみてください。

```racket
((lambda (x) (x x)) (lambda (x) (x x)))
```

STOP を押す準備をしておいてください。

### 17.3 lambda を使った抽象化 (Abstracting with lambda)

`lambda` の記法に慣れるには少し時間がかかるかもしれませんが、すぐに、`lambda` が短い関数を `local` 定義よりずっと読みやすくすることに気づくでしょう。実際、「Designing with Abstractions（抽象化を使った設計）」の設計レシピのステップ4を、`local` の代わりに `lambda` を使うように変更できることがわかります。その節の例で考えましょう。`local` に基づくテンプレートは次のとおりでした。

```racket
(define (dots lop)
  (local (; Posn Image -> Image
          (define (add-one-dot p scene) ...))
    (foldr add-one-dot BACKGROUND lop)))
```

パラメータの名前にシグネチャの情報が含まれるように書き下せば、`local` の情報をすべてひとつの `lambda` にまとめられます。

```racket
(define (dots lop)
  (foldr (lambda (a-posn scene) ...) BACKGROUND lop))
```

ここからは、元のテンプレートからと同じように、定義を完成させられるはずです。

```racket
(define (dots lop)
  (foldr (lambda (a-posn scene)
           (place-image DOT
                        (posn-x a-posn)
                        (posn-y a-posn)
                        scene))
         BACKGROUND lop))
```

「Using Abstractions, by Example（例で見る抽象化の使い方）」から、`lambda` を使った例をさらにいくつか見てみましょう。

- 最初の関数の目的は、与えられた `Posn` のリストの x 座標のそれぞれに 3 を足すことです。

  ```racket
  ; [List-of Posn] -> [List-of Posn]
  (define (add-3-to-all lop)
    (map (lambda (p)
           (make-posn (+ (posn-x p) 3) (posn-y p)))
         lop))
  ```

  `map` は引数がひとつの関数を期待するので、明らかに `(lambda (p) ...)` が欲しいところです。この関数は `p` を分解し、x 座標に 3 を足して、データを `Posn` に組み直します。
- 2番目は、y 座標が 100 を超える `Posn` を取り除きます。

  ```racket
  ; [List-of Posn] -> [List-of Posn]
  (define (keep-good lop)
    (filter (lambda (p) (<= (posn-y p) 100)) lop))
  ```

  ここでは、`filter` が、引数がひとつでブール値を生成する関数を必要とすることがわかっています。まず、`lambda` 関数が、`filter` が関数を適用する `Posn` から y 座標を取り出します。次に、それが望みの上限である 100 以下かどうかを調べます。
- 3番目は、`lop` のどれかの `Posn` が、与えられた点に近いかどうかを判定します。

  ```racket
  ; [List-of Posn] Posn -> Boolean
  (define (close? lop pt)
    (ormap (lambda (p) (close-to p pt CLOSENESS))
           lop))
  ```

  前の2つの例と同じく、`ormap` は引数がひとつの関数を期待し、その関数引数を与えられたリストのすべての項目に適用する関数です。結果のどれかが `#true` なら `ormap` も `#true` を返し、すべてが `#false` なら `ormap` は `#false` を生成します。

「Using Abstractions, by Example（例で見る抽象化の使い方）」の定義と上の定義を、並べて比べるのがいちばんです。そうすれば、`local` から `lambda` への移行がいかに簡単か、そして `lambda` 版が `local` 版に比べていかに簡潔かに気づくはずです。ですから、迷ったときはまず `local` で設計し、テストを済ませたその版を `lambda` を使うものに変換しなさい。ただし、`lambda` は万能薬ではないことを忘れないでください。ローカルに定義した関数には、その目的を説明する名前があります。関数が長い場合、名前つきの関数を使う抽象化のほうが、大きな `lambda` を使うものよりずっと理解しやすいのです。

次の練習問題は、「Finger Exercises: Abstraction（指慣らしの練習: 抽象化）」の問題を、ISL+ の `lambda` を使って解くことを求めます。

**練習問題 285 (Exercise 285).** `map` を使って、米ドルの金額のリストを、1ユーロ = 1.06 米ドルの為替レートに基づいてユーロの金額のリストに変換する関数 `convert-euro` を定義しなさい。

また、`map` を使って、華氏の測定値のリストを摂氏の測定値のリストに変換する `convertFC` を定義しなさい。

最後に、`Posn` のリストを、数の組のリストのリストに変換する関数 `translate` にも挑戦してみなさい。

**練習問題 286 (Exercise 286).** 在庫レコードは、品物の名前、説明、仕入れ価格、推奨販売価格を指定します。

2つの価格の差によって在庫レコードのリストを並べ替える関数を定義しなさい。

**練習問題 287 (Exercise 287).** `filter` を使って `eliminate-exp` を定義しなさい。この関数は、数 `ua` と在庫レコード（名前と価格を含む）のリストを消費し、仕入れ価格が `ua` より低いすべての構造体のリストを生成します。

次に、`filter` を使って `recall` を定義しなさい。これは、`ty` と呼ぶ在庫品の名前と在庫レコードのリストを消費し、名前 `ty` を使っていない在庫レコードのリストを生成します。

さらに、名前のリストを2つ消費し、2つ目のリストから、1つ目のリストにもある名前をすべて選び出す `selection` を定義しなさい。

**練習問題 288 (Exercise 288).** `build-list` と `lambda` を使って、次のことをする関数を定義しなさい。

- 任意の自然数 n について、リスト `(list 0 ... (- n 1))` を作る。
- 任意の自然数 n について、リスト `(list 1 ... n)` を作る。
- 任意の自然数 n について、リスト `(list 1 1/2 ... 1/n)` を作る。
- 最初の n 個の偶数のリストを作る。
- 0 と 1 の対角の正方形を作る。練習問題 262 を見てください。

また、`lambda` を使って `tabulate` も定義しなさい。

**練習問題 289 (Exercise 289).** `ormap` を使って `find-name` を定義しなさい。この関数は、名前と名前のリストを消費します。後者の中のどれかの名前が、前者に等しいか、前者を拡張したものであるかを判定します。

`andmap` を使えば、名前のリストのすべての名前が文字 `"a"` で始まるかどうかを調べる関数を定義できます。

リストのどの名前も与えられた幅を超えないことを保証する関数を定義するには、`ormap` と `andmap` のどちらを使うべきでしょうか。

**練習問題 290 (Exercise 290).** ISL の `append` 関数は、2つのリストの項目を連結すること、言い換えれば、1つ目のリストの最後の `'()` を2つ目のリストで置き換えることを思い出してください。

```racket
(equal? (append (list 1 2 3) (list 4 5 6 7 8))
        (list 1 2 3 4 5 6 7 8))
```

`foldr` を使って `append-from-fold` を定義しなさい。`foldr` を `foldl` に置き換えると、何が起こるでしょうか。

次に、fold 関数のどちらかを使って、数のリストの合計と積をそれぞれ計算する関数を定義しなさい。

fold 関数のどちらかを使えば、`Image` のリストを横に並べて合成する関数を定義できます。**ヒント (Hints)** (1) `beside` と `empty-image` を調べてください。もう一方の fold 関数も使えるでしょうか。画像のリストを縦に積み重ねる関数も定義しなさい。(2) ティーチパックで `above` を調べてください。

**練習問題 291 (Exercise 291).** fold 関数はとても強力なので、ほとんどどんなリスト処理の関数でも定義できます。fold を使って、`map` を模倣する `map-via-fold` を定義しなさい。

### 17.4 lambda を使った仕様 (Specifying with lambda)

図99は、値のリストと、その値の比較関数を消費する、一般化されたソート関数を示しています。便宜のため、図103にその定義のエッセンスを再掲します。`sort-cmp` の本体は、2つのローカルな補助関数 `isort` と `insert` を導入します。

この図には、`sort-cmp` の働きを示す2つのテストケースも添えてあります。ひとつは文字列に対する動作を、もうひとつは数に対する動作を示しています。

```racket
; [X] [List-of X] [X X -> Boolean] -> [List-of X]
; sorts alon0 according to cmp

(check-expect (sort-cmp '("c" "b") string<?) '("b" "c"))
(check-expect (sort-cmp '(2 1 3 4 6 5) <) '(1 2 3 4 5 6))

(define (sort-cmp alon0 cmp)
  (local (; [List-of X] -> [List-of X]
          ; produces a variant of alon sorted by cmp
          (define (isort alon) ...)

          ; X [List-of X] -> [List-of X]
          ; inserts n into the sorted list of numbers alon
          (define (insert n alon) ...))
    (isort alon0)))
```

図103: 一般的なソート関数

ここで、練習問題 186 をざっと見直してみましょう。そこでは、`sorted>?` 述語を使って `sort>` の `check-satisfied` テストを書くことが求められていました。前者は数のリストを降順に並べ替える関数で、後者は数のリストが降順に並んでいるかを判定する関数です。したがって、この練習問題の解は次のとおりです。

```racket
(check-satisfied (sort> '()) sorted>?)
(check-satisfied (sort> '(12 20 -5)) sorted>?)
(check-satisfied (sort> '(3 2 1)) sorted>?)
(check-satisfied (sort> '(1 2 3)) sorted>?)
```

問題は、`sort-cmp` のテストを、これと同様にどう書き直すかです。

`sort-cmp` は比較関数とリストをあわせて消費するので、`sorted>?` を一般化したものも比較関数を消費しなければなりません。そうすると、続くテストケースは次のようになるでしょう。

```racket
(check-satisfied (sort-cmp '("c" "b") string<?)
                 (sorted string<?))
(check-satisfied (sort-cmp '(2 1 3 4 6 5) <)
                 (sorted <))
```

`(sorted string<?)` と `(sorted <)` は、どちらも述語を生成しなければなりません。前者は文字列のリストが `string<?` に従って並んでいるかを調べ、後者は数のリストが `<` に従って並んでいるかを調べます。

これで、`sorted` に望ましいシグネチャと目的が定まりました。

```racket
; [X] [X X -> Boolean] -> [[List-of X] -> Boolean]
; produces a function that determines whether
; some list is sorted according to cmp
(define (sorted cmp)
  ...)
```

次に、設計プロセスの残りを進める必要があります。まずヘッダを仕上げましょう。ヘッダは、シグネチャに合う値を生成し、たいていのテストや例を失敗させるものだったことを思い出してください。ここでは、`sorted` が、リストを消費してブール値を生成する関数を生成する必要があります。`lambda` を使えば、これは実に簡単です。

```racket
(define (sorted cmp)
  (lambda (l)
    #true))
```

ストップ！ これはあなたにとって、関数を生成する関数の最初の例です。この定義をもう一度読んでください。自分の言葉で説明できますか。

次は例が必要です。上の分析によれば、`sorted` は `string<?` や `<` のような述語を消費しますが、`>`、`<=`、自分で書いた比較関数も受け付けるべきなのは明らかです。一見すると、次の形のテストケースが思い浮かびます。

```racket
(check-expect (sorted string<?) ...)
(check-expect (sorted <) ...)
```

しかし `(sorted ...)` は関数を生成し、練習問題 245 によれば、関数を比較することはできません。したがって、妥当なテストケースを書くには、`(sorted ...)` の結果を適切なリストに適用する必要があります。この洞察に基づけば、テストケースはほとんどひとりでに書けます。実際、図103の `sort-cmp` のテストから簡単に導き出せます。

```racket
(check-expect [(sorted string<?) '("b" "c")] #true)
(check-expect [(sorted <) '(1 2 3 4 5 6)] #true)
```

> **注 (Note):** 丸括弧の代わりに角括弧を使うのは、最初の式が関数を生成し、それが引数に適用されることを際立たせるためです。

ここから先の設計は、ごく普通のものです。私たちが設計したいのは、基本的には「Non-empty Lists（空でないリスト）」の `sorted>?` を一般化した関数で、これを `sorted/l` と呼びましょう。`sorted/l` で変わっているのは、これが `sorted` の中の `lambda` の本体の中に「住んでいる」ことです。

```racket
(define (sorted cmp)
  (lambda (l0)
    (local ((define (sorted/l l) ... cmp ...))
      ...)))
```

`sorted/l` はローカルに定義されますが、`cmp` を参照しなければなりません。

**練習問題 292 (Exercise 292).** 次のシグネチャと目的文をもつ関数 `sorted?` を設計しなさい。

```racket
; [X X -> Boolean] [NEList-of X] -> Boolean
; determines whether l is sorted according to cmp

(check-expect (sorted? < '(1 2 3)) #true)
(check-expect (sorted? < '(2 1 3)) #false)

(define (sorted? cmp l)
  #false)
```

ウィッシュリストには、例まで含まれています。

図104は、設計プロセスの結果を示しています。`sorted` 関数は比較関数 `cmp` を消費して、述語を生成します。その述語はリスト `l0` を消費し、ローカルに定義された関数を使って、`l0` のすべての項目が `cmp` に従って並んでいるかを判定します。具体的には、ローカルに定義された関数は空でないリストを調べます。`local` の本体で `sorted` は、まず `l0` が空かどうかを調べ、空であれば、空リストは整列済みなので単に `#true` を生成します。

```racket
; [X X -> Boolean] -> [[List-of X] -> Boolean]
; is the given list l0 sorted according to cmp
(define (sorted cmp)
  (lambda (l0)
    (local (; [NEList-of X] -> Boolean
            ; is l sorted according to cmp
            (define (sorted/l l)
              (cond
                [(empty? (rest l)) #true]
                [else (and (cmp (first l) (second l))
                           (sorted/l (rest l)))])))
      (if (empty? l0) #true (sorted/l l0)))))
```

図104: リストの順序を調べる、カリー化された述語

ストップ！ `sorted` を、練習問題 292 の `sorted?` を使うように定義し直せますか。`sorted/l` が `cmp` を引数として消費しないのはなぜか、説明しなさい。

図104の `sorted` 関数は、2つの引数を消費する関数の **カリー化 (curried)** された版です。カリー化された関数は、`cmp` と `l0` の2つの引数を一度に消費する代わりに、まず1つの引数を消費し、2つ目の引数を消費する関数を返します。

> **注 (Note):** 「カリー化 (curry)」という動詞は、この考えを2番目に発明したハスケル・カリー (Haskell Curry) にちなみます。最初に発明したのはモーゼス・シェーンフィンケル (Moses Schönfinkel) でした。

練習問題 186 では、ソート関数の誤りをあぶり出すテストケースをどう書くかを問いました。次の定義を考えましょう。

```racket
; List-of-numbers -> List-of-numbers
; produces a sorted version of l
(define (sort-cmp/bad l)
 '(9 8 7 6 5 4 3 2 1 0))
```

`check-expect` でそのようなテストケースを書くのは簡単です。しかし、`sort-cmp/bad` が欠陥品であることをあぶり出す述語を設計するには、`sort-cmp`、あるいはソート一般の目的を理解する必要があります。与えられたリストを捨てて、代わりに別のリストを生成するのは、明らかに受け入れられません。だからこそ、`isort` の目的文は、この関数が与えられたリストの「変種 (variant)」を生成すると述べているのです。「変種」とは、この関数が与えられたリストの項目をひとつも捨てないことを意味します。

これらを踏まえて、結果が整列済みで、しかも与えられたリストの項目をすべて含んでいるかを調べる述語が欲しい、と言えます。

```racket
; [X] [List-of X] [X X -> Boolean] -> [[List-of X] -> Boolean]
; is l0 sorted according to cmp
; are all items in list k members of list l0
(define (sorted-variant-of k cmp)
   (lambda (l0) #false))
```

目的文の2行は、例を示唆します。

```racket
(check-expect [(sorted-variant-of '(3 2) <) '(2 3)]
              #true)
(check-expect [(sorted-variant-of '(3 2) <) '(3)]
              #false)
```

`sorted` と同じく、`sorted-variant-of` は引数を消費して関数を生成します。最初のケースで `sorted-variant-of` が `#true` を生成するのは、`'(2 3)` が整列済みで、`'(3 2)` のすべての数を含んでいるからです。これに対して、2つ目のケースで `#false` を生成するのは、`'(3)` には、最初に与えられたリストの 2 がないからです。

目的文が2行あるのは、2つの作業があるということで、2つの作業があるのは、関数自体が2つの関数の組み合わせだということです。

```racket
(define (sorted-variant-of k cmp)
  (lambda (l0)
    (and (sorted? cmp l0)
         (contains? l0 k))))
```

この関数の本体は、2つの関数呼び出しを組み合わせる `and` 式です。練習問題 292 の `sorted?` 関数の呼び出しが、目的文の1行目を実現します。2つ目の呼び出し `(contains? l0 k)` は、補助関数が欲しいという暗黙のウィッシュです。

その完全な定義をすぐに示します。

```racket
; [X] [List-of X] [List-of X] -> Boolean
; are all items in list k members of list l

(check-expect (contains? '(1 2 3) '(1 4 3)) #false)
(check-expect (contains? '(1 2 3 4) '(1 3)) #true)

(define (contains? l k)
  (andmap (lambda (in-k) (member? in-k l)) k))
```

一方で、2つのリストを消費する関数を体系的に設計する方法は、これまで説明していません。それには専用の章が必要で、「Simultaneous Processing（同時処理）」を見てください。他方で、この関数定義が目的文を満たすことは明らかです。`andmap` 式は `k` のすべての項目が `l` の `member?` であることを調べており、これは目的文が約束していることです。

残念ながら、`sorted-variant-of` はソート関数を適切に記述できていません。ソート関数の次の変種を考えましょう。

```racket
; [List-of Number] -> [List-of Number]
; produces a sorted version of l
(define (sort-cmp/worse l)
  (local ((define sorted (sort-cmp l <)))
    (cons (- (first sorted) 1) sorted)))
```

ここでも、この関数が通るはずなのに明らかに失敗する `check-expect` のテストで、欠陥を簡単にあぶり出せます。

```racket
(check-expect (sort-cmp/worse '(1 2 3)) '(1 2 3))
```

驚いたことに、`sorted-variant-of` に基づく `check-satisfied` のテストは成功します。

```racket
(check-satisfied (sort-cmp/worse '(1 2 3))
                 (sorted-variant-of '(1 2 3) <))
```

実際、このようなテストは `'(1 2 3)` だけでなく、任意の数のリストで成功します。この述語の生成関数は、元のリストのすべての項目が結果のリストのメンバーであることしか調べず、結果のリストのすべての項目が元のリストのメンバーでもあるかを調べないからです。

`sorted-variant-of` にこの3つ目の検査を加える最も簡単な方法は、`and` 式に3つ目の部分式を加えることです。

```racket
(define (sorted-variant-of.v2 k cmp)
  (lambda (l0)
    (and (sorted? cmp l0)
         (contains? l0 k)
         (contains? k l0))))
```

ここでは、`contains?` を、引数を入れ替えて再利用することにしました。

ここで、`check-expect` だけで悪いソート関数を排除できるのに、なぜこのような述語を作る手間をかけるのか、と思うかもしれません。違いは、`check-expect` が調べるのは、ソート関数が特定のリストでうまく動くことだけだという点です。`sorted-variant-of.v2` のような述語があれば、ソート関数があらゆる入力でうまく動く、という主張を表現できます。

```racket
(define a-list (build-list-of-random-numbers 500))

(check-satisfied (sort-cmp a-list <)
                 (sorted-variant-of.v2 a-list <))
```

この2行をじっくり見てみましょう。1行目は500個の数のリストを生成します。このテストを DrRacket に評価させるたびに、これまでに見たことのないリストが生成される可能性が高いでしょう。2行目は、生成したリストをソートすると、(1) 整列済みで、(2) 生成したリストのすべての数を含み、(3) それ以外のものを含まないリストが得られる、と述べるテストケースです。言い換えれば、これは、すべての可能なリストについて、`sort-cmp` が `sorted-variant-of.v2` の認める結果を出す、と言うのにほとんど等しいのです。

> **注 (Note):** 与えられたリストに重複する要素があると、この仕様にはまだ欠陥があります。数のリスト `l1` と `l2` を作り、`(check-satisfied l1 (sorted-variant-of.v2 l2 <))` が `#true` になるようにしなさい。この練習問題を提案してくれた Atharva Shukla に感謝します。

計算機科学者は、`sorted-variant-of.v2` をソート関数の **仕様 (specification)** と呼びます。上のテストケースをすべての数のリストが通る、という考えは、ソート関数の仕様とその実装との関係についての定理です。プログラマがこの定理を数学的な議論で証明できれば、その関数は仕様に関して正しい、と言います。関数やプログラムが正しいことをどう証明するかはこの本の範囲を超えますが、優れた計算機科学のカリキュラムでは、その後の講義で、そのような証明の組み立て方を教えます。

**練習問題 293 (Exercise 293).** `find` 関数の仕様 `found?` を作りなさい。

```racket
; [X] X [List-of X] -> [Maybe [List-of X]]
; returns the first sublist of l that starts
; with x, #false otherwise
(define (find x l)
  (cond
    [(empty? l) #false]
    [else
     (if (equal? (first l) x) l (find x (rest l)))]))
```

`found?` を使って、`find` の `check-satisfied` テストを書きなさい。

**練習問題 294 (Exercise 294).** `index` 関数の仕様 `is-index?` を作りなさい。

```racket
; [X] X [List-of X] -> [Maybe N]
; determine the index of the first occurrence
; of x in l, #false otherwise
(define (index x l)
  (cond
    [(empty? l) #false]
    [else (if (equal? (first l) x)
              0
              (local ((define i (index x (rest l))))
                (if (boolean? i) i (+ i 1))))]))
```

`is-index?` を使って、`index` の `check-satisfied` テストを書きなさい。

**練習問題 295 (Exercise 295).** 次の `random-posns` 関数の仕様 `n-inside-playground?` を作りなさい。この関数は、与えられたリストの長さが指定された個数であり、リストのすべての `Posn` が `WIDTH` × `HEIGHT` の長方形の中にあることを保証する述語を生成します。

```racket
; distances in terms of pixels
(define WIDTH 300)
(define HEIGHT 300)

; N -> [List-of Posn]
; generates n random Posns in [0,WIDTH) by [0,HEIGHT)
(check-satisfied (random-posns 3)
                 (n-inside-playground? 3))
(define (random-posns n)
  (build-list
    n
    (lambda (i)
      (make-posn (random WIDTH) (random HEIGHT)))))
```

`n-inside-playground?` を満たしながら、上の目的文が示す期待には沿わない `random-posns/bad` を定義しなさい。

> **注 (Note):** この仕様は不完全です。「部分的 (partial)」という言葉が思い浮かぶかもしれませんが、計算機科学者は「部分仕様 (partial specification)」という言い回しを別の目的のために取っておいています。

### 17.5 lambda を使った表現 (Representing with lambda)

ISL+ では関数が第一級の値 (first-class value) なので、関数をデータの別の形と考えて、データ表現に使うことができます。この節ではその考えを味わってもらいます。次の数章は、この節の内容に依存しません。

いつものように、代表的な問題から始めます。

> **サンプル問題 (Sample Problem)** 海軍の戦略家は、艦隊を、長方形（艦そのもの）と円（兵器の射程）で表します。艦隊の被覆範囲は、これらすべての図形を組み合わせたものです。長方形、円、図形の組み合わせのデータ表現を設計しなさい。次に、ある点が図形の中にあるかどうかを判定する関数を設計しなさい。

> **注 (Note):** この問題は、図形が円、長方形、または2つの図形の組み合わせである、と述べる自己参照的なデータ表現でも解けます。その設計の選択については、この本の次の部を見てください。

この問題には、さまざまな具体的な解釈がありますが、ここでは省きます。少し複雑にしたものが、1990年代半ばに、アメリカ国防総省のためにイェール大学が主催したプログラミングコンテストの題材になりました。

数学的なアプローチのひとつは、図形を、点に関する述語と見なすことです。つまり、図形とは、デカルト座標の点をブール値に写す関数です。この言葉を、データ定義に翻訳しましょう。

```racket
; A Shape is a function:
;   [Posn -> Boolean]
; interpretation if s is a shape and p a Posn, (s p)
; produces #true if p is in s, #false otherwise
```

このデータ表現はとても変わっているので、解釈の部分が長くなっています。このように変わった表現は、すぐに例で探ってみる必要があります。しかしその前に、点がある図形の中にあるかどうかを調べる関数を定義します。

```racket
; Shape Posn -> Boolean
(define (inside? s p)
  (s p))
```

これは、与えられた解釈からすれば簡単です。また、例を作るよりも単純であり、意外にも、データの例を書くのに役立ちます。

ストップ！ `inside?` がどうして、なぜ動くのかを説明してください。

では、`Shape` の要素の問題に戻りましょう。このクラスの、ごく単純な要素は次のとおりです。

```racket
; Posn -> Boolean
(lambda (p) (and (= (posn-x p) 3) (= (posn-y p) 4)))
```

要求どおり、この関数は `Posn` の `p` を消費し、本体は `p` の座標を点 (3,4) の座標と比べます。つまり、この関数は1つの点を表します。点を `Shape` として表すデータ表現は馬鹿げて見えるかもしれませんが、`Shape` の要素を作る関数をどう定義すればよいかを示唆しています。

> **注 (Note):** この関数は普通のコンストラクタではないので、「mk」を使います。

```racket
; Number Number -> Shape
(define (mk-point x y)
  (lambda (p)
    (and (= (posn-x p) x) (= (posn-y p) y))))

(define a-sample-shape (mk-point 3 4))
```

またしてもストップ！ 最後の行が (3,4) のデータ表現を作ることを納得してください。DrRacket のステッパを使うとよいでしょう。

このような関数を設計するなら、目的文を作り、例をいくつか示すことになります。目的としては、当たり前の次のものを選べます。

```racket
; creates a representation for a point at (x,y)
```

あるいは、もっと簡潔で、もっと適切な次のものでもよいでしょう。

```racket
; represents a point at (x,y)
```

例には、`Shape` の解釈を使いたいところです。たとえば、`(mk-point 3 4)` は、`(make-posn 3 4)` が与えられたとき、そしてそのときに限り `#true` を返す関数に評価されるはずです。`inside?` を使えば、この主張をテストとして表現できます。

```racket
(check-expect (inside? (mk-point 3 4) (make-posn 3 4))
              #true)
(check-expect (inside? (mk-point 3 4) (make-posn 3 0))
              #false)
```

つまり、点の表現を作るには、点の2つの座標を消費するコンストラクタのような関数を定義します。この関数はレコードの代わりに `lambda` を使って別の関数を作ります。その関数は `Posn` を消費し、その `x` と `y` のフィールドが、最初に与えられた座標に等しいかどうかを判定します。

次に、この考えを単純な点から、たとえば円のような図形へ一般化します。幾何の授業で習うとおり、円とは、中心から同じ距離、つまり半径にある点の集まりです。円の内側の点では、距離は半径以下です。したがって、円の `Shape` 表現を作る関数は、3つの情報を消費しなければなりません。中心の2つの座標と半径です。

```racket
; Number Number Number -> Shape
; creates a representation for a circle of radius r
;   located at (center-x, center-y)
(define (mk-circle center-x center-y r)
  ...)
```

`mk-point` と同じく、この関数も `lambda` を使って関数を生成します。返される関数は、与えられた `Posn` が円の内側にあるかどうかを判定します。次の例も、やはりテストの形で書いています。

```racket
(check-expect
  (inside? (mk-circle 3 4 5) (make-posn 0 0)) #true)
(check-expect
  (inside? (mk-circle 3 4 5) (make-posn 0 9)) #false)
(check-expect
  (inside? (mk-circle 3 4 5) (make-posn -1 3)) #true)
```

原点 `(make-posn 0 0)` は、円の中心 (3,4) からちょうど5ステップの距離にあります。「Defining Structure Types（構造体型の定義）」を見てください。ストップ！ 残りの例を説明してください。

**練習問題 296 (Exercise 296).** コンパスと鉛筆で図を描いて、テストを確かめなさい。

数学的には、`Posn` の `p` が円の内側にあるとは、`p` と円の中心との距離が半径 `r` 以下であることをいいます。ここで、適切な補助関数を願って、わかっていることを書き下しましょう。

```racket
(define (mk-circle center-x center-y r)
  ; [Posn -> Boolean]
  (lambda (p)
    (<= (distance-between center-x center-y p) r)))
```

`distance-between` 関数は、素直な練習問題です。

**練習問題 297 (Exercise 297).** 関数 `distance-between` を設計しなさい。この関数は、2つの数と `Posn`、つまり `x`、`y`、`p` を消費します。点 (x, y) と `p` の距離を計算します。

**ドメイン知識 (Domain Knowledge)** [image: pict_125.png] と [image: pict_126.png] の間の距離は

> [image: pict_127.png]

です。つまり、[image: pict_128.png] から原点までの距離です。

長方形のデータ表現も、同様の方法で表せます。

```racket
; Number Number Number Number -> Shape
; represents a width by height rectangle whose
; upper-left corner is located at (ul-x, ul-y)

(check-expect (inside? (mk-rect 0 0 10 3)
                       (make-posn 0 0))
              #true)
(check-expect (inside? (mk-rect 2 3 10 3)
                       (make-posn 4 5))
              #true)
; Stop! Formulate a negative test case.

(define (mk-rect ul-x ul-y width height)
  (lambda (p)
    (and (<= ul-x (posn-x p) (+ ul-x width))
         (<= ul-y (posn-y p) (+ ul-y height)))))
```

このコンストラクタは4つの数を受け取ります。左上隅の座標、幅、高さです。結果もやはり `lambda` 式です。円と同じく、この関数は `Posn` を消費してブール値を生成し、`Posn` の `x` と `y` のフィールドが適切な区間にあるかどうかを調べます。

ここまでで、残る作業はひとつだけです。2つの `Shape` 表現を、その組み合わせに写す関数の設計です。シグネチャとヘッダは簡単です。

```racket
; Shape Shape -> Shape
; combines two shapes into one
(define (mk-combination s1 s2)
  ; Posn -> Boolean
  (lambda (p)
    #false))
```

デフォルト値でさえ素直です。図形は `Posn` からブール値への関数として表されているので、何らかの `Posn` を消費して `#false` を生成する `lambda` を書きます。これは、どの点も組み合わせの中にない、という意味です。

では、上の円と長方形を組み合わせたいとしましょう。

```racket
(define circle1 (mk-circle 3 4 5))
(define rectangle1 (mk-rect 0 3 10 3))
(define union1 (mk-combination circle1 rectangle1))
```

この組み合わせには、内側にある点も外側にある点もあります。

```racket
(check-expect (inside? union1 (make-posn 0 0)) #true)
(check-expect (inside? union1 (make-posn 0 9)) #false)
(check-expect (inside? union1 (make-posn -1 3)) #true)
```

`(make-posn 0 0)` は両方の図形の内側にあるので、2つの組み合わせの内側にあることに疑いはありません。同様に、`(make-posn 0 9)` はどちらの図形にもないので、組み合わせにもありません。最後に、`(make-posn -1 3)` は `circle1` にはありますが `rectangle1` にはありません。しかし、この点は2つの図形の組み合わせにはあるはずです。どちらかの図形にある点はすべて、その組み合わせにあるからです。

例のこの分析は、`mk-combination` の修正を示唆します。

```racket
; Shape Shape -> Shape
(define (mk-combination s1 s2)
  ; Posn -> Boolean
  (lambda (p)
    (or (inside? s1 p) (inside? s2 p))))
```

`or` 式は、2つの式 `(inside? s1 p)` と `(inside? s2 p)` のどちらかが `#true` を生成すれば、結果が `#true` であることを表します。1つ目の式は `p` が `s1` にあるかを、2つ目は `p` が `s2` にあるかを判定します。これはまさに、上の説明を ISL+ に翻訳したものです。

**練習問題 298 (Exercise 298).** `my-animate` を設計しなさい。`animate` 関数が、自然数ごとに1枚ずつの画像の流れ (stream) の表現を消費することを思い出してください。ストリームは無限に長いので、普通の複合データでは表現できません。代わりに関数を使います。

```racket
; An ImageStream is a function:
;   [N -> Image]
; interpretation a stream s denotes a series of images
```

データの例を示します。

```racket
; ImageStream
(define (create-rocket-scene height)
  (place-image [image: rocket.png] 50 height (empty-scene 60 60)))
```

これは、「Prologue（プロローグ）」の最初のコードのひとつだと気づくかもしれません。

`(my-animate s n)` の仕事は、画像 `(s 0)`、`(s 1)`、…を、毎秒30枚の速さで、合計 `n` 枚まで表示することです。結果は、起動してから経過したクロックティックの数です。

> **注 (Note):** このケースは、例やテストケースを簡単に書き下せるものの、それらの例やテストそのものは、この `big-bang` 関数の設計過程に何も教えてくれない、という例のひとつです。関数をデータ表現として使うには、この本が提供するよりも多くの設計の概念が必要です。

**練習問題 299 (Exercise 299).** 有限集合と無限集合のデータ表現を設計し、すべての奇数、すべての偶数、10 で割り切れるすべての数、などの集合を表現できるようにしなさい。

集合に要素を加える関数 `add-element`、2つの集合の要素を組み合わせる `union`、2つの集合に共通するすべての要素を集める `intersect` を設計しなさい。

**ヒント (Hint)** 数学者は、集合を、要素の候補 `ed` を消費し、`ed` が集合に属する場合に限り `#true` を生成する関数として扱います。

---

## 18 まとめ (Summary)

この本の第III部は、プログラムの設計における抽象化の役割についてのものです。抽象化には2つの面があります。作ることと、使うことです。したがって、この部のまとめも2つの教訓にするのが自然です。

1. 繰り返されるコードのパターンは、抽象化を求めます。抽象化するとは、繰り返されている部分のコード（抽象化）を取り出し、違いをパラメータにすることです。適切な抽象化を設計すれば、プログラマは将来の仕事と頭痛の種を減らせます。間違いも、非効率も、その他の問題も、すべてひとつの場所にあるからです。したがって、抽象化をひとつ直せば、その問題は一挙に解決します。これに対して、コードを複製すると、問題が見つかったときに、プログラマはすべてのコピーを探して直さなければなりません。
2. たいていの言語には、抽象化の大きなコレクションが付属しています。言語の設計チームが提供するものもあれば、言語を使うプログラマが追加したものもあります。これらの抽象化を効果的に再利用できるようにするには、作り手が適切なドキュメント、つまり目的文、シグネチャ、よい例を提供しなければならず、プログラマはそれらを使って抽象化を適用します。

あらゆるプログラミング言語には、抽象化を作る手段が備わっていますが、手段にはよいものと劣るものがあります。すべてのプログラマは、抽象化の手段と、言語が提供する抽象化を知らなければなりません。目の肥えたプログラマは、これらの軸でプログラミング言語を見分けられるようになります。

抽象化のほかに、この第III部は、関数が値であり、情報を表現できるという考えも紹介しました。この考えは、(ISL+ のような) Lisp 系のプログラミング言語や、プログラミング言語の研究者にとっては古くからのものですが、C#、C++、Java、JavaScript、Perl、Python といった最近の主流の言語で受け入れられるようになったのは、つい最近のことです。
