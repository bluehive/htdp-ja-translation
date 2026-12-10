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

## 16 抽象化を使う (Using Abstractions)

抽象化を手に入れたら、可能なかぎりそれを使うべきです。抽象化は単一の制御点を作り出し、手間を省く道具になります。もっと正確に言えば、抽象化を使うことは、コードの読み手があなたの意図を理解する助けになります。その抽象化がよく知られていて、言語に組み込まれていたり標準ライブラリに含まれていたりするなら、独自に設計したコードよりも、関数が何をするのかをはっきり伝えます。

この章は、ISL の既存の抽象化を再利用することがテーマです。まず、ISL の既存の抽象化についての節から始めます。その中には、あなたがすでに別の名前で見たことのあるものもあります。残りの節は、そうした抽象化の再利用についてです。鍵となる要素のひとつは、関数の内側でローカルに関数や変数（さらには構造体型）を定義するための新しい構文要素、`local` です。補助的な要素として、最後の節では名前のない関数を作る `lambda` 構文を紹介します。`lambda` は便利ですが、抽象関数を再利用するという考え方にとって本質的なものではありません。

```racket
; [X] N [N -> X] -> [List-of X]
; constructs a list by applying f to 0, 1, ..., (sub1 n)
; (build-list n f) == (list (f 0) ... (f (- n 1)))
(define (build-list n f) ...)

; [X] [X -> Boolean] [List-of X] -> [List-of X]
; produces a list from those items on lx for which p holds
(define (filter p lx) ...)

; [X] [List-of X] [X X -> Boolean] -> [List-of X]
; produces a version of lx that is sorted according to cmp
(define (sort lx cmp) ...)

; [X Y] [X -> Y] [List-of X] -> [List-of Y]
; constructs a list by applying f to each item on lx
; (map f (list x-1 ... x-n)) == (list (f x-1) ... (f x-n))
(define (map f lx) ...)

; [X] [X -> Boolean] [List-of X] -> Boolean
; determines whether p holds for every item on lx
; (andmap p (list x-1 ... x-n)) == (and (p x-1) ... (p x-n))
(define (andmap p lx) ...)

; [X] [X -> Boolean] [List-of X] -> Boolean
; determines whether p holds for at least one item on lx
; (ormap p (list x-1 ... x-n)) == (or (p x-1) ... (p x-n))
(define (ormap p lx) ...)
```

図95: ISL のリスト処理用の抽象関数 (1)

### 16.1 既存の抽象化 (Existing Abstractions)

ISL には、自然数とリストを処理する抽象関数がいくつも用意されています。図95は、そのうち最も重要なもののヘッダ部分を集めたものです。最初のものは自然数を処理してリストを作ります。

```racket
> (build-list 3 add1)
(list 1 2 3)
```

次の3つはリストを処理してリストを生成します。

```racket
> (filter odd? (list 1 2 3 4 5))
(list 1 3 5)
> (sort (list 3 2 1 4 5) >)
(list 5 4 3 2 1)
> (map add1 (list 1 2 2 3 3 3))
(list 2 3 3 4 4 4)
```

これに対して、`andmap` と `ormap` はリストをブール値に縮約します。

```racket
> (andmap odd? (list 1 2 3 4 5))
#false
> (ormap odd? (list 1 2 3 4 5))
#true
```

そのため、この種の計算は **縮約 (reduction)** と呼ばれます。

```racket
; [X Y] [X Y -> Y] Y [List-of X] -> Y
; applies f from right to left to each item in lx and b
; (foldr f b (list x-1 ... x-n)) == (f x-1 ... (f x-n b))
(define (foldr f b lx) ...)

(foldr + 0 '(1 2 3 4 5))
== (+ 1 (+ 2 (+ 3 (+ 4 (+ 5 0)))))
== (+ 1 (+ 2 (+ 3 (+ 4 5))))
== (+ 1 (+ 2 (+ 3 9)))
== (+ 1 (+ 2 12))
== (+ 1 14)

; [X Y] [X Y -> Y] Y [List-of X] -> Y
; applies f from left to right to each item in lx and b
; (foldl f b (list x-1 ... x-n)) == (f x-n ... (f x-1 b))
(define (foldl f b lx) ...)

(foldl + 0 '(1 2 3 4 5))
== (+ 5 (+ 4 (+ 3 (+ 2 (+ 1 0)))))
== (+ 5 (+ 4 (+ 3 (+ 2 1))))
== (+ 5 (+ 4 (+ 3 3)))
== (+ 5 (+ 4 6))
== (+ 5 10)
```

図96: ISL のリスト処理用の抽象関数 (2)

図96の2つの関数 `foldr` と `foldl` は、非常に強力です。どちらもリストを値に縮約します。計算例は、`foldr` と `foldl` のヘッダにある抽象的な例を、これらの関数を `+`、`0`、短いリストに適用することで説明しています。見てのとおり、`foldr` はリストの値を右から左へ処理し、`foldl` は左から右へ処理します。関数によっては方向が関係ないこともありますが、一般にはそうではありません。

> **注 (Note):** 数学では、順序が結果に影響しない関数を結合的 (associative) と呼びます。ISL の `=` は整数については結合的ですが、不正確数についてはそうではありません。後を見てください。

**練習問題 256 (Exercise 256).** 次の抽象関数を説明しなさい。

```racket
; [X] [X -> Number] [NEList-of X] -> X
; finds the (first) item in lx that maximizes f
; if (argmax f (list x-1 ... x-n)) == x-i,
; then (>= (f x-i) (f x-1)), (>= (f x-i) (f x-2)), ...
(define (argmax f lx) ...)
```

ISL で具体的な例に使ってみなさい。`argmin` について、同様の目的文を述べられるでしょうか。

```racket
(define-struct address [first-name last-name street])
; An Addr is a structure:
;   (make-address String String String)
; interpretation associates an address with a person's name

; [List-of Addr] -> String
; creates a string from first names,
; sorted in alphabetical order,
; separated and surrounded by blank spaces
(define (listing l)
  (foldr string-append-with-space " "
         (sort (map address-first-name l) string<?)))

; String String -> String
; appends two strings, prefixes with " "
(define (string-append-with-space s t)
  (string-append " " s t))

(define ex0
  (list (make-address "Robert"   "Findler" "South")
        (make-address "Matthew"  "Flatt"   "Canyon")
        (make-address "Shriram"  "Krishna" "Yellow")))

(check-expect (listing ex0) " Matthew Robert Shriram ")
```

図97: 抽象化を使ってプログラムを作る

図97は、図95と図96の関数を組み合わせることの力を示しています。主関数は `listing` です。その目的は、住所のリストから文字列を作ることです。目的文からは3つの作業が読み取れ、したがって3つの関数を設計することになります。

1. 与えられた `Addr` のリストから名 (first name) を取り出す関数
2. それらの名前をアルファベット順に並べる関数
3. ステップ2の文字列を連結する関数

先を読む前に、この計画を実行してみるとよいでしょう。つまり、3つの関数をすべて設計し、「Composing Functions（関数の合成）」の意味でそれらを合成して、自分なりの `listing` を作ってみてください。

抽象化の新しい世界では、同じ目的を達成する関数をひとつだけ設計することもできます。図97の `listing` のいちばん内側の式をよく見てください。

```racket
(map address-first-name l)
```

`map` の目的文によれば、この式は `address` のすべてのインスタンスに `address-first-name` を適用し、名を文字列として並べたリストを生成します。そのすぐ外側の式は次のとおりです。

```racket
(sort ... string<?)
```

点々は、`map` 式の結果を表します。後者は文字列のリストを与えるので、`sort` 式は名を並べ替えたリストを生成します。残るのは、いちばん外側の式です。

```racket
(foldr string-append-with-space " " ...)
```

これは、`string-append-with-space` という名前の関数を使って、並べ替えた名のリストをひとつの文字列に縮約します。これほど示唆的な名前があれば、`foldr` と `string-append-with-space` の組み合わせがどう働くかを完全には理解していなくても、この縮約がすべての文字列を望みどおりに連結することは簡単に想像できるでしょう。

**練習問題 257 (Exercise 257).** `build-list` と `foldl` は、あなたが知っている設計レシピで設計できますが、ISL が提供するものと同じにはなりません。たとえば、自分で `foldl` 関数を設計するには、リストの `reverse` 関数を使う必要があります。

```racket
; [X Y] [X Y -> Y] Y [List-of X] -> Y
; f*oldl works just like foldl
(check-expect (f*oldl cons '() '(a b c))
              (foldl cons '() '(a b c)))
(check-expect (f*oldl / 1 '(6 3 2))
              (foldl / 1 '(6 3 2)))
(define (f*oldl f e l)
  (foldr f e (reverse l)))
```

`build-list` とまったく同じように働く `build-l*st` を設計しなさい。**ヒント (Hint)** 練習問題 193 の `add-at-end` 関数を思い出してください。**設計についての注 (Note on Design)** 「Accumulators（蓄積子）」で、これらの関数を一から設計するのに必要な概念を扱います。

### 16.2 ローカル定義 (Local Definitions)

図97をもう一度見てみましょう。`string-append-with-space` 関数は明らかに従属的な役割を果たしており、この狭い文脈の外では使い道がありません。さらに、関数本体の構成は、上で特定した3つの作業を反映していません。

ほとんどすべてのプログラミング言語は、このような関係をプログラムの一部として述べる何らかの方法をサポートしています。この考え方は **ローカル定義 (local definition)**、または **プライベート定義 (private definition)** と呼ばれます。ISL では、`local` 式が、ローカルに定義された関数、変数、構造体型を導入します。

この節では、`local` の仕組みを紹介します。一般に、`local` 式は次の形をしています。

```racket
(local (def ...)
  ; — IN —
  body-expression)
```

このような式の評価は、完全なプログラムの評価と同じように進みます。まず、定義が準備されます。これには、定数定義の右辺の評価が含まれることもあります。おなじみのトップレベルの定義と同じく、`local` 式の中の定義は互いを参照できます。また、外側の関数のパラメータを参照することもできます。次に、`body-expression` が評価され、それが `local` 式の結果になります。`local` の `def` と `body-expression` をコメントで区切ると、わかりやすくなることがよくあります。上に示したように、`— IN —` を使うことがあります。この語は、定義がある式の中で使えることを示唆するからです。

```racket
; [List-of Addr] -> String
; creates a string of first names,
; sorted in alphabetical order,
; separated and surrounded by blank spaces
(define (listing.v2 l)
  (local (; 1. extract names
          (define names  (map address-first-name l))
          ; 2. sort the names
          (define sorted (sort names string<?))
          ; 3. append them, add spaces
          ; String String -> String
          ; appends two strings, prefix with " "
          (define (helper s t)
            (string-append " " s t))
          (define concat+spaces
            (foldr helper " " sorted)))
    concat+spaces))
```

図98: local を使って関数を構成する

図98は、図97を `local` を使って書き直したものです。`listing.v2` 関数の本体は `local` 式になっており、これは定義の並びと本体の式という2つの部分から成ります。ローカル定義の並びは、DrRacket の定義領域にある並びとまったく同じように見えます。

この例では、定義の並びは4つの部分から成ります。3つの定数定義と、ひとつの関数定義です。各定数定義は、計画した3つの作業のひとつを表します。関数定義は `string-append-with-space` の名前を変えたもので、3つ目の作業を実装するために `foldr` とあわせて使われます。`local` の本体は、3つ目の作業の名前にすぎません。

> **注 (Note):** 名前は `local` 式の中でしか見えないので、名前を短くしてもかまいません。

見た目で最も目を引く違いは、全体の構成にかかわるものです。この関数が3つの作業を、どの順番で行うのかがはっきり伝わります。実のところ、この例は、読みやすさについての一般的な原則を示しています。

> 深く入れ子になった式は、`local` を使って書き直しなさい。式が何を計算するのかを、よく選んだ名前で表しなさい。

将来の読み手は、名前と `local` 式の本体を見るだけでコードを理解できるので、これをありがたく思うでしょう。

**構成についての注 (Note on Organization)** `local` 式は、実際にはただの式です。通常の式が現れる場所なら、どこにでも現れることができます。そのため、補助関数がどこで必要なのかを正確に示すことができます。`listing.v2` の `local` 式を次のように構成し直すことを考えてみましょう。

```racket
... (local ((define names  ...)
            (define sorted ...)
            (define concat+spaces
              (local (; String String -> String
                      (define (helper s t)
                        (string-append " " s t)))
                (foldr helper " " sorted))))
      concat+spaces) ...
```

これはちょうど3つの定義から成り、3つの計算ステップを踏むことを示唆しています。3つ目の定義は右辺に `local` 式をもち、`helper` が本当に3つ目のステップでだけ必要であることを表しています。

プログラムの部分同士の関係をこれほど正確に表現したいかどうかは、2つの制約によります。プログラミング言語と、コードがどれだけ長く使われると見込まれるかです。言語によっては、`helper` が3つ目のステップでしか役に立たない、という考えさえ表現できません。一方で、プログラムを作るのにかかる時間と、自分か誰かがあとでプログラムを見直してコードを理解し直す必要が生じるという見込みとの釣り合いを取る必要もあります。Racket チームが好むのは、将来の開発者の側に立つことです。チームのメンバーは、プログラムが完成することは決してなく、すべてのプログラムは修正を必要とすることを知っているからです。**終わり (End)**

```racket
; [List-of Number] [Number Number -> Boolean]
; -> [List-of Number]
; produces a version of alon0, sorted according to cmp
(define (sort-cmp alon0 cmp)
  (local (; [List-of Number] -> [List-of Number]
          ; produces the sorted version of alon
          (define (isort alon)
            (cond
              [(empty? alon) '()]
              [else
               (insert (first alon) (isort (rest alon)))]))

          ; Number [List-of Number] -> [List-of Number]
          ; inserts n into the sorted list of numbers alon
          (define (insert n alon)
            (cond
              [(empty? alon) (cons n '())]
              [else (if (cmp n (first alon))
                        (cons n alon)
                        (cons (first alon)
                              (insert n (rest alon))))])))
    (isort alon0)))
```

図99: 相互に関連する関数定義を local で構成する

図99は2つ目の例です。この関数定義の構成は、`sort-cmp` が `isort` と `insert` という2つの補助関数を呼び出すことを読み手に伝えます。局所性によって、`insert` の目的文にある「ソート済みの」という形容詞が `isort` を指していることが明らかになります。言い換えれば、`insert` はこの文脈でだけ役に立つものであり、プログラマはそれを文脈の外の別の場所で使おうとすべきではありません。この制約は、もとの `sort-cmp` 関数の定義でもすでに重要ですが、`local` 式はそれをプログラムの一部として表現します。

`sort-cmp` の定義をこのように構成し直すことのもうひとつの重要な側面は、2番目の関数パラメータ `cmp` の可視性にかかわるものです。ローカルに定義された関数は、定義の文脈の中で定義されているので、`cmp` を参照できます。`isort` から `insert` へ（あるいはその逆へ）`cmp` を受け渡さないことで、読み手は、ソートの過程全体を通じて `cmp` が変わらないことをすぐに推測できます。

**練習問題 258 (Exercise 258).** 図73の多角形を描く関数を、`local` 式を使って構成しなさい。グローバルに定義された関数が広く役立つなら、ローカルにしてはいけません。

**練習問題 259 (Exercise 259).** 「Word Games, the Heart of the Problem（単語ゲーム、問題の核心）」の単語を並べ替える関数を、`local` 式を使って構成しなさい。

```racket
; Nelon -> Number
; determines the smallest number on l
(define (inf.v2 l)
  (cond
    [(empty? (rest l)) (first l)]
    [else
     (local ((define smallest-in-rest (inf.v2 (rest l))))
       (if (< (first l) smallest-in-rest)
           (first l)
           smallest-in-rest))]))
```

図100: local を使うと性能が上がることがある

`local` の有用さを示す最後の例は、性能にかかわるものです。図89の `inf` の定義を考えましょう。そこには、

```racket
(inf (rest l))
```

が2つ含まれています。これは2番目の `cond` の行にある自然な再帰です。質問の結果によっては、この式が2回評価されます。`local` を使ってこの式に名前をつけると、関数の読みやすさと性能の両方が改善されます。

図100は、書き直した版を示しています。ここでは、`local` 式が `cond` 式の途中に現れます。これは、値が自然な再帰の結果となる定数を定義します。ここで、`local` 式の評価では、本体に進む前に定義を1回だけ評価することを思い出してください。つまり、`(inf (rest l))` は1回だけ評価され、`local` 式の本体はその結果を2回参照します。こうして `local` は、計算の各段階で `(inf (rest l))` を評価し直す手間を省きます。

**練習問題 260 (Exercise 260).** 練習問題 238 の性能の実験を繰り返して、`inf.v2` の性能についての洞察を確かめなさい。

```racket
; Inventory -> Inventory
; creates an Inventory from an-inv for all
; those items that cost less than a dollar
(define (extract1 an-inv)
  (cond
    [(empty? an-inv) '()]
    [else
     (cond
       [(<= (IR-price (first an-inv)) 1.0)
        (cons (first an-inv) (extract1 (rest an-inv)))]
       [else (extract1 (rest an-inv))])]))
```

図101: 在庫に関する関数（練習問題 261 を見てください）

**練習問題 261 (Exercise 261).** 図101の関数定義を考えます。入れ子の `cond` 式の2つの節は、どちらも `an-inv` から最初の項目を取り出し、どちらも `(extract1 (rest an-inv))` を計算します。`local` を使って、この式に名前をつけなさい。これは、関数が結果を計算する速度を上げるのに役立つでしょうか。大幅にでしょうか。少しだけでしょうか。まったく役に立たないでしょうか。

### 16.3 ローカル定義は表現力を高める (Local Definitions Add Expressive Power)

3つ目で最後の例は、`local` が BSL と BSL+ に表現力を加えることを示します。「Finite State Machines（有限状態機械）」では、有限状態機械がキー入力の列を認識する様子をシミュレートするワールドプログラムの設計を示しました。データ分析からは図82のデータ定義が自然に導かれますが、ワールドプログラムの主関数を設計しようとすると失敗します。具体的には、与えられた有限状態機械はシミュレーションのあいだずっと同じままであるにもかかわらず、プレイヤーがキーを押したときにプログラムがある状態から次の状態へ遷移できるように、ワールドの状態にそれを含めなければならないのです。

```racket
; FSM FSM-State -> FSM-State
; matches the keys pressed by a player with the given FSM
(define (simulate fsm s0)
  (local (; State of the World: FSM-State
          ; FSM-State KeyEvent -> FSM-State
          (define (find-next-state s key-event)
            (find fsm s)))
    (big-bang s0
      [to-draw state-as-colored-square]
      [on-key find-next-state])))

; FSM-State -> Image
; renders current state as colored square
(define (state-as-colored-square s)
  (square 100 "solid" s))

; FSM FSM-State -> FSM-State
; finds the current state's successor in fsm
(define (find transitions current)
  (cond
    [(empty? transitions) (error "not found")]
    [else
      (local ((define s (first transitions)))
        (if (state=? (transition-current s) current)
            (transition-next s)
            (find (rest transitions) current)))]))
```

図102: ローカルな関数定義がもたらす力

図102は、この問題に対する ISL での解を示しています。これはローカルな関数定義を使っており、そのためワールドの状態を有限状態機械の現在の状態と同一視できます。具体的には、`simulate` はキーイベントのハンドラをローカルに定義しており、このハンドラはワールドの現在の状態と、プレイヤーのキー入力を表す `KeyEvent` だけを消費します。このローカルに定義された関数は、与えられた有限状態機械 `fsm` を参照できるので、遷移表がこの関数の引数でないにもかかわらず、遷移表から次の状態を見つけられます。

図からわかるように、ほかの関数はすべて主関数と並べて定義されています。その中には、遷移表を実際に探索する関数 `find` も含まれます。BSL に比べて大きく改善されたのは、ローカルに定義された関数が、その関数のパラメータとグローバルに定義された補助関数の両方を参照できることです。

要するに、このプログラムの構成は、ワールドプログラムの設計レシピのデータ分析の段階で得られる洞察を、将来の読み手に正確に伝えます。第一に、与えられた有限状態機械の表現は変わりません。第二に、シミュレーションのあいだに変わるのは、有限状態機械の現在の状態です。

教訓は、選んだプログラミング言語が、プログラマが解を表現する能力にも、将来の読み手がもとの作者の設計上の洞察を読み取る能力にも影響する、ということです。

**練習問題 262 (Exercise 262).** 0 と 1 から成る対角の正方形を作る関数 `identityM` を設計しなさい。

> **注 (Note):** 線形代数では、このような正方形を単位行列 (identity matrix) と呼びます。

```racket
> (identityM 1)
(list (list 1))
> (identityM 3)
(list (list 1 0 0) (list 0 1 0) (list 0 0 1))
```

構造的な設計レシピを使い、`local` の力を活用しなさい。

### 16.4 local を使った計算 (Computing with local)

ISL の `local` 式は、初歩の代数の知識を本当に超える最初の計算規則を必要とします。この規則は比較的単純ですが、かなり変わっています。いくつかの例で示すのがいちばんでしょう。まず、次の定義をもう一度見てみます。

```racket
(define (simulate fsm s0)
  (local ((define (find-next-state s key-event)
            (find fsm s)))
    (big-bang s0
      [to-draw state-as-colored-square]
      [on-key find-next-state])))
```

ここで、次の式に対して DrRacket が何を生成しそうかを計算したいとします。

```racket
(simulate AN-FSM A-STATE)
```

ここで `AN-FSM` と `A-STATE` は未知の値です。いつもの置換規則を使うと、次のように進みます。

```racket
==
(local ((define (find-next-state s key-event)
          (find AN-FSM s)))
  (big-bang A-STATE
    [to-draw state-as-colored-square]
    [on-key find-next-state]))
```

これは、`simulate` の本体で、`fsm` と `s0` のすべての出現を、それぞれ引数の値 `AN-FSM` と `A-STATE` に置き換えたものです。

ここで行き詰まります。この式は `local` 式であり、それを使った計算の仕方がわからないからです。では、始めましょう。プログラムの評価の中で `local` 式を扱うには、2つのステップで進めます。

1. ローカルに定義された定数と関数の名前を、プログラムのほかの場所で使われていない名前に付け替えます。
2. `local` 式の中の定義をトップレベルに持ち上げ、次に `local` 式の本体を評価します。

ストップ！ 考えないでください。今は、この2つのステップを受け入れてください。

この2つのステップを、例に1つずつ当てはめてみましょう。

```racket
==
(local ((define (find-next-state-1 s key-event)
          (find AN-FSM a-state)))
  (big-bang A-STATE
    [to-draw state-as-colored-square]
    [on-key find-next-state-1]))
```

ここでは、関数名の末尾に「-1」を付けることにしました。この名前の変種がすでにあれば、代わりに「-2」を使い、以下同様です。ステップ2の結果は次のとおりです。

> **注 (Note):** [image: pict_115.png] は、そのステップが2つの部分を生み出すことを表すのに使います。

```racket
==
(define (find-next-state-1 s key-event)
   (find AN-FSM a-state))
[image:pict_116.png]
(big-bang A-STATE
  [to-draw state-as-colored-square]
  [on-key find-next-state-1])
```

結果は普通のプログラムです。グローバルに定義された定数と関数があり、そのあとに式が続きます。通常の規則が適用され、ほかに言うべきことはありません。

ここで、2つのステップの理由を説明しましょう。名前の付け替えのステップについては、図100の `inf` 関数の変種を使います。明らかに、

```racket
(inf (list 2 1 3)) == 1
```

です。問題は、この結果を求めるために DrRacket が行う計算を示せるかどうかです。

最初のステップは簡単です。

```racket
(inf (list 2 1 3))
==
(cond
  [(empty? (rest (list 2 1 3)))
   (first (list 2 1 3))]
  [else
   (local ((define smallest-in-rest
             (inf (rest (list 2 1 3)))))
     (cond
       [(< (first (list 2 1 3)) smallest-in-rest)
        (first (list 2 1 3))]
       [else smallest-in-rest]))])
```

`l` に `(list 2 1 3)` を代入します。

リストは空ではないので、条件式を評価するステップは飛ばし、次に評価すべき式に注目します。

```racket
...
==
(local ((define smallest-in-rest
          (inf (rest (list 2 1 3)))))
  (cond
    [(< (first (list 2 1 3)) smallest-in-rest)
     (first (list 2 1 3))]
    [else smallest-in-rest]))
```

`local` の規則の2つのステップを適用すると、トップレベルに持ち上げられたローカル定義と、`local` 式の本体という2つの部分ができます。これを次のように書き表します。

```racket
==
(define smallest-in-rest-1
  (inf (rest (list 2 1 3))))
[image:pict_117.png]
(cond
  [(< (first (list 2 1 3)) smallest-in-rest-1)
   (first (list 2 1 3))]
  [else smallest-in-rest-1])
```

興味深いことに、次に評価する必要がある式は、`local` 式の中の定数定義の右辺です。しかし、計算の要点は、式を、それと等価なもので好きな場所で置き換えられることです。

```racket
==
(define smallest-in-rest-1
  (cond
    [(empty? (rest (list 1 3))) (first (list 1 3))]
    [else
     (local ((define smallest-in-rest
               (inf (rest (list 1 3)))))
       (cond
         [(< (first (list 1 3)) smallest-in-rest)
          (first (list 1 3))]
         [else smallest-in-rest]))]))
[image:pict_118.png]
(cond
  [(< (first (list 2 1 3)) smallest-in-rest-1)
   (first (list 2 1 3))]
  [else smallest-in-rest-1])
```

ここでも条件式のステップは飛ばし、`else` 節に注目します。これもまた `local` 式です。実際、これは `inf` の定義にある `local` 式の別の変種で、パラメータに別のリストの値が代入されたものです。

```racket
(define smallest-in-rest-1
  (local ((define smallest-in-rest
            (inf (rest (list 1 3)))))
    (cond
      [(< (first (list 1 3)) smallest-in-rest)
       (first (list 1 3))]
      [else smallest-in-rest])))
[image:pict_119.png]
(cond
  [(< (first (list 2 1 3)) smallest-in-rest-1)
   (first (list 2 1 3))]
  [else smallest-in-rest-3])
```

これは `inf` の中の同じ `local` 式から生じたものなので、定数に同じ名前 `smallest-in-rest` を使っています。持ち上げる前にローカル定義の名前を付け替えなければ、同じ名前に対して衝突する2つの定義を持ち込むことになり、衝突する定義は数学的な計算にとって致命的です。

続きは次のとおりです。

```racket
==
(define smallest-in-rest-2
  (inf (rest (list 1 3))))
[image:pict_120.png]
(define smallest-in-rest-1
  (cond
    [(< (first (list 1 3)) smallest-in-rest-2)
     (first (list 1 3))]
    [else smallest-in-rest-2]))
[image:pict_121.png]
(cond
  [(< (first (list 2 1 3)) smallest-in-rest-1)
   (first (list 2 1 3))]
  [else smallest-in-rest-1])
```

鍵は、関数定義の中のまったく同じ `local` 式から生成された2つの定義ができたことです。実のところ、与えられたリストの項目ごとに（マイナス1）、そのような定義がひとつできます。

**練習問題 263 (Exercise 263).** DrRacket のステッパーを使って、この計算のステップを詳しく調べなさい。

**練習問題 264 (Exercise 264).** DrRacket のステッパーを使って、

```racket
(sup (list 2 1 3))
```

がどのように評価されるかを計算しなさい。ここで `sup` は、図89の関数に `local` を備えたものです。

> **注 (Note):** この一節と以下のいくつかの練習問題では、すでに「Intermediate Student with lambda」言語が必要です。DrRacket で、「言語」メニューの「How to Design Programs」サブメニューから、対応する項目を選んでください。

持ち上げのステップを説明するために、問題の核心、つまり関数がいまや値であるという点を突いたおもちゃの例を使います。

```racket
((local ((define (f x) (+ (* 4 (sqr x)) 3))) f)
 1)
```

心の奥では、これが `(f 1)` と等価であることはわかっています。ここで

```racket
(define (f x) (+ (* 4 (sqr x)) 3))
```

です。しかし、初歩の代数の規則は当てはまりません。鍵は、関数が式の結果になりうることで、その式には `local` 式も含まれます。これを考えるいちばんよい方法は、そのようなローカル定義をトップレベルに移し、普通の定義と同じように扱うことです。そうすれば、計算のすべてのステップでその定義が見えるようになります。いまでは、名前の付け替えのステップが、定義の持ち上げによって名前をうっかり混同したり、衝突する定義を持ち込んだりしないようにするためのものであることもわかるでしょう。

計算の最初の2つのステップは次のとおりです。

```racket
((local ((define (f x) (+ (* 4 (sqr x)) 3))) f)
 1)
==
((local ((define (f-1 x) (+ (* 4 (sqr x)) 3)))
   f-1)
 1)
==
(define (f-1 x) (+ (* 4 (sqr x)) 3))
[image:pict_122.png]
(f-1 1)
```

`local` の規則の2つ目のステップは、`local` 式をその本体で置き換えることを思い出してください。この場合、本体は関数の名前にすぎず、それを囲んでいるのは 1 への適用です。残りは算術です。

```racket
(f-1 1) == (+ (* 4 (sqr 1)) 3) == 7
```

**練習問題 265 (Exercise 265).** DrRacket のステッパーを使って、上の計算の隙間を埋めなさい。

**練習問題 266 (Exercise 266).** DrRacket のステッパーを使って、ISL が

```racket
((local ((define (f x) (+ x 3))
         (define (g x) (* x 4)))
   (if (odd? (f (g 1)))
       f
       g))
 2)
```

を 5 に評価する様子を調べなさい。

### 16.5 例で見る抽象化の使い方 (Using Abstractions, by Example)

`local` を理解したので、図95と図96の抽象化を簡単に使えるようになりました。次の例から始めて、いくつかの例を見ていきましょう。

> **サンプル問題 (Sample Problem)** `add-3-to-all` を設計しなさい。この関数は `Posn` のリストを消費し、それぞれの x 座標に 3 を足します。

設計レシピに従い、問題文を目的文として使えば、最初の3つのステップはすぐに終わります。

```racket
; [List-of Posn] -> [List-of Posn]
; adds 3 to each x-coordinate on the given list

(check-expect
 (add-3-to-all
   (list (make-posn 3 1) (make-posn 0 0)))
 (list (make-posn 6 1) (make-posn 3 0)))

(define (add-3-to-all lop) '())
```

プログラムを実行することはできますが、関数がデフォルト値の `'()` を返すので、ひとつのテストケースが失敗します。

ここで立ち止まり、どんな種類の関数を扱っているのかを考えます。明らかに、`add-3-to-all` はリストを処理する関数です。問題は、それが図95と図96の関数のどれかに似ているかどうかです。シグネチャからは、`add-3-to-all` がリストを消費してリストを生成する、リスト処理の関数であることがわかります。2つの図には、似たシグネチャをもつ関数がいくつかあります。`map`、`filter`、`sort` です。

目的文と例からは、`add-3-to-all` が各 `Posn` を個別に扱い、結果をひとつのリストにまとめることもわかります。少し考えれば、結果のリストが与えられたリストと同じ数の項目を含むことも確かめられます。これらの考察はすべて、ひとつの関数、`map` を指しています。`filter` の要点はリストから項目を取り除くことであり、`sort` の目的はきわめて特定的だからです。

`map` のシグネチャをもう一度示します。

```racket
; [X Y] [X -> Y] [List-of X] -> [List-of Y]
```

これによると、`map` は X から Y への関数と、X のリストを消費します。`add-3-to-all` は `Posn` のリストを消費するので、X は `Posn` を表すことがわかります。同様に、`add-3-to-all` は `Posn` のリストを生成するので、Y を `Posn` に置き換えます。

シグネチャの分析から、`Posn` から `Posn` への適切な関数が与えられれば、`map` が `add-3-to-all` の仕事をこなせると結論できます。`local` を使えば、この考えを `add-3-to-all` のテンプレートとして表現できます。

```racket
(define (add-3-to-all lop)
  (local (; Posn -> Posn
          ; ...
          (define (fp p)
            ... p ...))
    (map fp lop)))
```

こうすることで、問題は `Posn` に対する関数を定義することに帰着します。

`add-3-to-all` の例と `map` の抽象的な例があれば、評価がどう進むかを実際に思い描くことができます。

```racket
(add-3-to-all (list (make-posn 3 1) (make-posn 0 0)))
==
(map fp (list (make-posn 3 1) (make-posn 0 0)))
==
(list (fp (make-posn 3 1)) (fp (make-posn 0 0)))
```

これは、`fp` が与えられたリストのすべての `Posn` に適用されること、つまり x 座標に 3 を足すのが `fp` の仕事であることを示しています。

ここからは、定義を仕上げるのは簡単です。

```racket
(define (add-3-to-all lop)
  (local (; Posn -> Posn
          ; adds 3 to the x-coordinate of p
          (define (add-3-to-x p)
            (make-posn (+ (posn-x p) 3) (posn-y p))))
    (map add-3-to-x lop)))
```

ローカル関数の名前として `add-3-to-x` を選んだのは、その名前が何を計算するかを表しているからです。これは、ひとつの `Posn` の x 座標に 3 を足します。

抽象化を使うのは難しい、と思ったかもしれません。しかし、この最初の例では細部をひとつ残らず書き出していること、そしてそれは適切な抽象化の選び方を教えたいからだということを忘れないでください。2つ目の例は、もう少し手早く見てみましょう。

> **サンプル問題 (Sample Problem)** 与えられたリストから、y 座標が 100 より大きい `Posn` をすべて取り除く関数を設計しなさい。

設計レシピの最初の3つのステップから、次が得られます。

```racket
; [List-of Posn] -> [List-of Posn]
; eliminates Posns whose y-coordinate is > 100

(check-expect
 (keep-good (list (make-posn 0 110) (make-posn 0 60)))
 (list (make-posn 0 60)))

(define (keep-good lop) '())
```

もうお察しのとおり、この関数は `filter` に似ています。`filter` の目的は「良い」ものと「悪い」ものを分けることだからです。

`local` を入れれば、次のステップも簡単です。

```racket
(define (keep-good lop)
  (local (; Posn -> Boolean
          ; should this Posn stay on the list
          (define (good? p) #true))
    (filter good? lop)))
```

ローカル関数の定義は、`filter` に必要な補助関数を導入し、`local` 式の本体は、`filter` をこのローカル関数と与えられたリストに適用します。ローカル関数を `good?` と呼ぶのは、`filter` が、`good?` が `#true` を生成する `lop` の項目をすべて残すからです。

先を読む前に、`filter` と `keep-good` のシグネチャを分析し、なぜ補助関数が個々の `Posn` を消費してブール値を生成するのかを確かめてください。

考えをすべてまとめると、次の定義になります。

```racket
(define (keep-good lop)
  (local (; Posn -> Posn
          ; should this Posn stay on the list
          (define (good? p)
            (not (> (posn-y p) 100))))
    (filter good? lop)))
```

`good?` の定義を説明し、それを簡単にしなさい。

設計レシピを書き出す前に、もうひとつ例を扱いましょう。

> **サンプル問題 (Sample Problem)** `Posn` のリストのどれかが、与えられた位置 `pt` に近いかどうかを判定する関数を設計しなさい。ここで「近い」とは、距離が 5 ピクセル以下であることを意味します。

この問題は、明らかに2つの別々の部分から成ります。ひとつはリストの処理にかかわり、もうひとつは、ある点と `pt` との距離が「近い」かどうかを判定する関数を必要とします。2つ目の部分はリストをたどる抽象化の再利用とは無関係なので、適切な関数があるものとします。

```racket
; Posn Posn Number -> Boolean
; is the distance between p and q less than d
(define (close-to? p q d) ...)
```

この定義は自分で完成させてください。

問題文が求めるとおり、この関数は2つの引数を消費します。`Posn` のリストと、「与えられた」点 `pt` です。そしてブール値を生成します。

```racket
; [List-of Posn] Posn -> Boolean
; is any Posn on lop close to pt

(check-expect
 (close? (list (make-posn 47 54) (make-posn 0 60))
         (make-posn 50 50))
 #true)

(define (close? lop pt) #false)
```

このシグネチャが、この例をこれまでの例と区別しています。

ブール値の値域は、図95と図96に関しても手がかりになります。この一覧でブール値を生成する関数は2つだけ、`andmap` と `ormap` であり、これらが `close?` の本体を定義する第一候補になるはずです。`andmap` の説明では、与えられたリストのすべての項目について何らかの性質が成り立たなければなりませんが、`ormap` の目的文によれば、そのような項目をひとつだけ探します。`close?` は、`Posn` のどれかひとつが `pt` に近いかどうかを調べるだけなので、まず `ormap` を試すべきです。

いつもの「技」を使って、本体で、選んだ抽象化をローカルに定義した関数と与えられたリストに適用する `local` を加えてみましょう。

```racket
(define (close? lop pt)
  (local (; Posn -> Boolean
          ; ...
          (define (is-one-close? p)
            ...))
    (ormap is-one-close? lop)))
```

`ormap` の説明に従えば、ローカル関数はリストの項目を一度にひとつずつ消費します。これでシグネチャの `Posn` の部分が説明できます。また、ローカル関数は `#true` か `#false` を生成することが期待され、`ormap` は `#true` が見つかるまでこれらの結果を調べます。

`ormap` と `close?` のシグネチャを比べてみましょう。まず前者です。

```racket
; [X] [X -> Boolean] [List-of X] -> Boolean
```

この場合、リストの引数は `Posn` のリストです。したがって X は `Posn` を表し、これで `is-one-close?` が何を消費するかがわかります。さらに、ローカル関数の結果は、`ormap` の最初の引数として働けるように、ブール値でなければならないことも決まります。

残りの作業には、もう少しだけ考えが必要です。`is-one-close?` が消費する引数はひとつ（`Posn`）ですが、`close-to?` 関数は3つを消費します。2つの `Posn` と「許容誤差」の値です。`is-one-close?` の引数が2つの `Posn` の一方であるのに対して、もう一方が `close?` 自身の引数 `pt` であることも明らかです。当然、「許容誤差」の引数は、問題に述べられているとおり 5 です。

```racket
(define (close? lop pt)
  (local (; Posn -> Boolean
          ; is one shot close to pt
          (define (is-one-close? p)
            (close-to? p pt CLOSENESS)))
    (ormap is-one-close? lop)))

(define CLOSENESS 5) ; in terms of pixels
```

この定義の2つの性質に注目してください。第一に、定数には定義を与えるべきだという規則を守っています。第二に、`is-one-close?` の中で `pt` を参照していることは、この `Posn` が `lop` をたどるあいだずっと同じままであることを示しています。

### 16.6 抽象化を使った設計 (Designing with Abstractions)

前の節の3つのサンプル問題で、設計レシピを定式化するには十分です。

1. ステップ1は、関数の設計レシピの最初の3つのステップに従うことです。具体的には、問題文から、シグネチャ、目的文、例、スタブの定義を抽出します。

   与えられた `Posn` のリストについて、[image: pict_123.png] のキャンバスに小さな赤い円を置く関数を定義する問題を考えましょう。設計レシピの最初の3つのステップから、次が得られます。

   ```racket
   ; [List-of Posn] -> Image
   ; adds the Posns on lop to the empty scene

   (check-expect (dots (list (make-posn 12 31)))
                 (place-image DOT 12 31 MT-SCENE))

   (define (dots lop)
     MT-SCENE)
   ```

   DrRacket がコードを実行できるように、定数の定義を加えてください。
2. 次に、シグネチャと目的文を利用して、一致する抽象化を見つけます。一致するとは、設計する関数の目的よりも一般的な目的をもつ抽象化を選ぶことであり、シグネチャが関連していることも意味します。望む出力から始めて、それと同じか、より一般的な出力をもつ抽象化を見つけるのが、たいていはいちばんよい方法です。

   この例では、望む出力は `Image` です。利用できる抽象化のどれも画像を生成しませんが、そのうち2つは `->` の右側に変数をもっています。

   ```racket
   ; foldr : [X Y] [X Y -> Y] Y [List-of X] -> Y
   ; foldl : [X Y] [X Y -> Y] Y [List-of X] -> Y
   ```

   つまり、好きなデータの集まりを当てはめられます。`Image` を使うなら、`->` の左側のシグネチャは、X と `Image` を消費して `Image` を生成する補助関数を要求します。さらに、与えられたリストは `Posn` を含むので、X は `Posn` の集まりを表します。
3. テンプレートを書き出します。抽象化を再利用するためのテンプレートでは、`local` を2つの異なる目的に使います。ひとつ目は、どの抽象化をどう使うかを `local` 式の本体に書き留めることです。2つ目は、補助関数のスタブ、つまりシグネチャ、目的（任意）、ヘッダを書き出すことです。前のステップでのシグネチャの比較から、補助関数のシグネチャの大部分がわかることを忘れないでください。

   `foldr` 関数を選んだ場合、この例のテンプレートは次のようになります。

   ```racket
   (define (dots lop)
     (local (; Posn Image -> Image
             (define (add-one-dot p scene) ...))
       (foldr add-one-dot MT-SCENE lop)))
   ```

   `foldr` の説明では、リストが空の場合に使う「基底」の `Image` 値が必要です。この例では、その場合には明らかに空のキャンバスが欲しいところです。それ以外の場合、`foldr` は補助関数を使って `Posn` のリストをたどります。
4. 最後に、`local` の内側で補助関数を定義します。たいていの場合、この関数は、「Fixed-Size Data（固定サイズのデータ）」で出会ったような比較的単純な種類のデータを消費します。そのような関数の設計の仕方は、原理的にはもう知っています。違いは、関数の引数とグローバルな定数だけでなく、外側の関数の引数も使うことです。

   この例では、補助関数の目的は、与えられたシーンに点をひとつ加えることです。これは (1) 推測することも、(2) 例から導き出すこともできます。

   ```racket
   (define (dots lop)
     (local (; Posn Image -> Image
             ; adds a DOT at p to scene
             (define (add-one-dot p scene)
               (place-image DOT
                            (posn-x p) (posn-y p)
                            scene)))
       (foldr add-one-dot MT-SCENE lop)))
   ```

5. 最後のステップは、いつもの方法で定義をテストすることです。

   抽象関数については、目的文の抽象的な例を使って、より一般的なレベルでその働きを確かめられることがあります。`foldr` の抽象的な例を使って、`dots` が背景のシーンに点をひとつずつ加えていくことを確かめてみるとよいでしょう。

3つ目のステップでは、あれこれ言わずに `foldr` を選びました。`foldl` を使うと、この関数を完成させるのにどう役立つかを実験してみてください。`foldl` や `foldr` のような関数はよく知られており、さまざまな形で使われるようになってきています。これらに慣れ親しんでおくのはよい考えであり、それが次の2つの節の目的です。

### 16.7 指慣らしの練習: 抽象化 (Finger Exercises: Abstraction)

> **注 (Note):** これらの練習問題のいくつかでは、すでに「Intermediate Student with lambda」言語が必要です。DrRacket で、「言語」メニューの「How to Design Programs」サブメニューから、対応する項目を選んでください。

**練習問題 267 (Exercise 267).** `map` を使って、米ドルの金額のリストを、1ユーロ = 1.06 米ドル（2017年4月13日時点）の為替レートに基づいてユーロの金額のリストに変換する関数 `convert-euro` を定義しなさい。

また、`map` を使って、華氏の測定値のリストを摂氏の測定値のリストに変換する `convertFC` を定義しなさい。

最後に、`Posn` のリストを、数の組のリストのリストに変換する関数 `translate` にも挑戦してみなさい。

**練習問題 268 (Exercise 268).** 在庫レコードは、品物の名前、説明、仕入れ価格、推奨販売価格を指定します。

2つの価格の差によって在庫レコードのリストを並べ替える関数を定義しなさい。

**練習問題 269 (Exercise 269).** `eliminate-expensive` を定義しなさい。この関数は、数 `ua` と在庫レコードのリストを消費し、販売価格が `ua` より低いすべての構造体のリストを生成します。

次に、`filter` を使って `recall` を定義しなさい。これは、`ty` と呼ぶ在庫品の名前と在庫レコードのリストを消費し、名前 `ty` を使っていない在庫レコードのリストを生成します。

さらに、名前のリストを2つ消費し、2つ目のリストから、1つ目のリストにもある名前をすべて選び出す `selection` を定義しなさい。

**練習問題 270 (Exercise 270).** `build-list` を使って、次のことをする関数を定義しなさい。

1. 任意の自然数 n について、リスト `(list 0 ... (- n 1))` を作る。
2. 任意の自然数 n について、リスト `(list 1 ... n)` を作る。
3. 任意の自然数 n について、リスト `(list 1 1/2 ... 1/n)` を作る。
4. 最初の n 個の偶数のリストを作る。
5. 0 と 1 の対角の正方形を作る。練習問題 262 を見てください。

最後に、`build-list` を使って、練習問題 250 の `tabulate` を定義しなさい。

**練習問題 271 (Exercise 271).** `ormap` を使って `find-name` を定義しなさい。この関数は、名前と名前のリストを消費します。後者の中のどれかの名前が、前者に等しいか、前者を拡張したものであるかを判定します。

`andmap` を使えば、名前のリストのすべての名前が文字 `"a"` で始まるかどうかを調べる関数を定義できます。

リストのどの名前も与えられた幅を超えないことを保証する関数を定義するには、`ormap` と `andmap` のどちらを使うべきでしょうか。

**練習問題 272 (Exercise 272).** ISL の `append` 関数は、2つのリストの項目を連結すること、言い換えれば、1つ目のリストの最後の `'()` を2つ目のリストで置き換えることを思い出してください。

```racket
(equal? (append (list 1 2 3) (list 4 5 6 7 8))
        (list 1 2 3 4 5 6 7 8))
```

`foldr` を使って `append-from-fold` を定義しなさい。`foldr` を `foldl` に置き換えると、何が起こるでしょうか。

次に、fold 関数のどちらかを使って、数のリストの合計と積をそれぞれ計算する関数を定義しなさい。

fold 関数のどちらかを使えば、`Image` のリストを横に並べて合成する関数を定義できます。**ヒント (Hints)** (1) `beside` と `empty-image` を調べてください。もう一方の fold 関数も使えるでしょうか。画像のリストを縦に積み重ねる関数も定義しなさい。(2) ティーチパックで `above` を調べてください。

**練習問題 273 (Exercise 273).** fold 関数はとても強力なので、ほとんどどんなリスト処理の関数でも定義できます。fold を使って `map` を定義しなさい。

**練習問題 274 (Exercise 274).** 既存の抽象化を使って、練習問題 190 の関数 `prefixes` と `suffixes` を定義しなさい。もとの関数と同じテストに合格することを確かめなさい。

### 16.8 プロジェクト: 抽象化 (Projects: Abstraction)

ISL の既存のリスト処理の抽象化をいくらか経験したので、すでにプログラムがある小さなプロジェクトのいくつかに取り組むときです。課題は、2種類の改善点を探すことです。第一に、リストをたどる関数がないかプログラムを調べます。これらの関数については、シグネチャ、目的文、テスト、そしてテストに合格する動作する定義がすでにあります。図95と図96の抽象化を使うように定義を変えてください。第二に、新しい抽象化を作る機会があるかどうかも判断してください。実際、これらのプログラムの種類をまたいで抽象化し、さらに別のプログラムを書く助けになる一般化した関数を提供できるかもしれません。

**練習問題 275 (Exercise 275).** 「Real-World Data: Dictionaries（実世界のデータ: 辞書）」では、英語の辞書に関する比較的単純な作業を扱いました。そのうち2つの設計は、既存の抽象化を使うことをまさに求めています。

> **注 (Note):** 「Nameless Functions（名前のない関数）」を学んだあとで、これらの練習問題にもう一度取り組むとよいでしょう。

- `most-frequent` を設計しなさい。この関数は `Dictionary` を消費し、与えられた `Dictionary` の単語の最初の文字として最も頻繁に使われる文字の `Letter-Count` を生成します。
- `words-by-first-letter` を設計しなさい。この関数は `Dictionary` を消費し、`Letter` ごとにひとつずつ、`Dictionary` のリストを生成します。ある文字で始まる単語がない場合は `'()` を含めず、空のグループは無視しなさい。

データ定義については、図74を見てください。

**練習問題 276 (Exercise 276).** 「Real-World Data: iTunes（実世界のデータ: iTunes）」では、iTunes の XML ライブラリの情報を分析する方法を説明しました。

- `select-album-date` を設計しなさい。この関数は、アルバムのタイトル、日付、`LTracks` を消費します。後者から、与えられたアルバムの曲のうち、その日付より後に再生されたもののリストを取り出します。
- `select-albums` を設計しなさい。この関数は `LTracks` を消費します。アルバムごとにひとつずつ、`LTracks` のリストを生成します。各アルバムはタイトルで一意に識別され、結果には一度だけ現れます。

2htdp/itunes ティーチパックが提供するサービスについては、図77を見てください。

**練習問題 277 (Exercise 277).** 「Full Space War（完全版スペースウォー）」では、スペースウォーのゲームを詳しく説明しました。基本版では、UFO が降下し、プレイヤーは戦車で防御します。追加の提案のひとつは、UFO に戦車へ落とせる爆弾を持たせることです。爆弾が十分に近づくと、戦車は破壊されます。

プロジェクトのコードを調べ、既存の抽象化の恩恵を受けられる場所、つまり弾や爆弾のリストを処理している場所を探しなさい。

既存の抽象化を使ってコードを簡単にしたら、抽象化を作る機会を探しなさい。オブジェクトのリストを動かすことは、抽象化が報われるかもしれない例のひとつです。

**練習問題 278 (Exercise 278).** 「Feeding Worms（ワームに餌を）」では、最も古いコンピュータゲームのもうひとつがどう動くかを説明しました。このゲームには、プレイヤーが操作する方向に一定の速さで動くワームが登場します。ワームは餌に出会うと、それを食べて成長します。壁や自分自身にぶつかると、ゲームオーバーです。

このプロジェクトも、ISL の抽象的なリスト処理関数の恩恵を受けられます。それらを使える場所を探し、既存のコードを一度に少しずつ置き換えなさい。テストが、間違いを持ち込んでいないことを保証してくれます。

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
