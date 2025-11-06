こんにちは。Rustの技術資料担当です。`IntoIterator`は、Rustを学び始めるとすぐに出会う、非常に重要でありながら少し分かりにくい概念ですね。特に`for`ループの裏側で活躍する重要な仕組みです。

Rust 1.90の環境であっても、このトレイトは言語の核となる部分ですので、基本は変わりません。初心者の方にも分かりやすく、詳しく解説します。

-----

## 🚀 `IntoIterator`とは？： `for`ループを動かす「契約」

一言で言えば、`IntoIterator`（イントゥ・イテレータ）とは、\*\*「その型の値が`for`ループで使えること」を保証するための「契約（トレイト）」\*\*です。

あなたが普段、何気なく書いている`for`ループを見てみましょう。

```rust
let numbers = vec![1, 2, 3];

// なぜ
//  ↓
for n in numbers {
    println!("{}", n);
}
```

なぜ`Vec<T>`（ベクタ）は`for`ループの`in`の右側に置けるのでしょうか？ それは、`Vec<T>`が`IntoIterator`トレイトを実装しているからです。

`for`ループは、コンパイラによって内部的に以下のようなコードとほぼ同じ意味に変換されます（これを「デシュガー（desugar）」と呼びます）。

```rust
let numbers = vec![1, 2, 3];

// `for`ループの正体
let mut iterator = numbers.into_iter(); // (1) IntoIterator が呼ばれる
while let Some(n) = iterator.next() { // (2) Iterator が使われる
    println!("{}", n);
}
```

`IntoIterator`の役割は、(1)の`into_iter()`メソッドを提供し、**自分自身を「イテレータ（`Iterator`）」に変換する**ことです。

> **イテレータとは？**
> `next()`メソッドを呼び出すことで、コレクションの要素を最初から最後まで順番に取り出せる「装置」のようなものです。

-----

## 🔑 最も重要な3つのパターン

ここがRust初心者にとって最初の関門です。`IntoIterator`は、**値の「渡し方」によって、3種類の異なるイテレータを生み出します**。

`Vec<T>`を例に、`for`ループの3つの書き方を見てみましょう。

### 1\. 所有権をムーブする (T)

  * **書き方:** `for item in collection`
  * **呼ばれるもの:** `collection.into_iter()`
  * **取り出す要素:** `T`（値そのもの）

<!-- end list -->

```rust
let v: Vec<String> = vec!["a".to_string(), "b".to_string()];

// 'v' そのものを 'in' の右に置く
for item in v {
    // 'item' の型は 'String' (値そのもの)
    println!("Item: {}", item);
}

// ループが終わると 'v' の所有権は失われている
// println!("{:?}", v); // コンパイルエラー！
```

  * **使い所:** ループで要素を消費し、**ループ後に元のコレクションは不要な場合**。
  * **例え:** 「箱（Vec）を解体して、中身（String）を一つずつ取り出す」。箱はもう使えません。

### 2\. 不変の参照を借用する (\&T)

  * **書き方:** `for item in &collection`
  * **呼ばれるもの:** `collection.iter()` (内部的には`(&collection).into_iter()`)
  * **取り出す要素:** `&T`（値への参照）

<!-- end list -->

```rust
let v: Vec<String> = vec!["a".to_string(), "b".to_string()];

// 'v' の「参照」(&v) を 'in' の右に置く
for item in &v {
    // 'item' の型は '&String' (値への参照)
    println!("Item: {}", item);
}

// ループ後も 'v' は全く影響を受けていない
println!("{:?}", v); // OK! ["a", "b"]
```

  * **使い所:** ループで要素を**読み取りたいだけで、元のコレクションは後でまた使いたい場合**。
  * **例え:** 「箱の中身を、ガラス越しに眺める」。中身を書き換えることはできず、箱もそのままです。

### 3\. 可変の参照を借用する (\&mut T)

  * **書き方:** `for item in &mut collection`
  * **呼ばれるもの:** `collection.iter_mut()` (内部的には`(&mut collection).into_iter()`)
  * **取り出す要素:** `&mut T`（値への可変参照）

<!-- end list -->

```rust
let mut v: Vec<String> = vec!["a".to_string(), "b".to_string()];

// 'v' の「可変参照」(&mut v) を 'in' の右に置く
for item in &mut v {
    // 'item' の型は '&mut String' (値への可変参照)
    *item = "modified".to_string(); // 中身を書き換える
}

// ループ後に 'v' の中身が変更されている
println!("{:?}", v); // OK! ["modified", "modified"]
```

  * **使い所:** ループで**要素を書き換えたい場合**。
  * **例え:** 「箱のフタを開けて、中身のラベルを書き換える」。箱はそのままですが、中身が変わっています。

-----

## 📜 トレイトの定義（少しだけ詳しく）

`IntoIterator`トレイトの定義は、以下のようになっています。

```rust
pub trait IntoIterator {
    // 関連型 (1): イテレータが返す「要素」の型
    type Item;

    // 関連型 (2): 生成される「イテレータ」の具体的な型
    // (このイテレータ自身が Iterator トレイトを実装している必要がある)
    type IntoIter: Iterator<Item = Self::Item>;

    // このメソッドが本体
    fn into_iter(self) -> Self::IntoIter;
}
```

ここで重要なのは、`fn into_iter(self)` の `self` です。

Rustでは、`Vec<T>`（値）だけでなく、`&Vec<T>`（参照）、`&mut Vec<T>`（可変参照）も、**それぞれ別々に** `IntoIterator` を実装しています。

1.  `impl IntoIterator for Vec<T>`
      * `self` は `Vec<T>`
      * `Self::Item` は `T`
2.  `impl<'a> IntoIterator for &'a Vec<T>`
      * `self` は `&'a Vec<T>`
      * `Self::Item` は `&'a T`
3.  `impl<'a> IntoIterator for &'a mut Vec<T>`
      * `self` は `&'a mut Vec<T>`
      * `Self::Item` は `&'a mut T`

このおかげで、`for`ループは `in` の右側にどの形の `Vec` が来ても（値か、参照か、可変参照か）、Rustコンパイラが自動で最適な `into_iter()` を呼び分けてくれるのです。

-----

## 💡 まとめ

  * `IntoIterator`は、\*\*`for`ループで回せるようにするための「契約」\*\*です。
  * `into_iter()`メソッドを提供し、イテレータ（`Iterator`）を返します。
  * 初心者にとって重要なのは、`for item in collection`, `for item in &collection`, `for item in &mut collection` の3つのパターンで、**得られる要素の型（値、参照、可変参照）が変わる**ことを理解することです。
  * この仕組みは、Rustの強力な所有権システムと密接に結びついています。

-----

# サンプル

`Iterator`と`IntoIterator`の関係性を理解するために、カスタムのコレクション（この例では、指定した最大値までカウントアップする単純なカウンター）を作成してみましょう。

ここでのポイントは、**2つの異なる構造体**が登場することです。

1.  **`Counter`（コレクション）**: `IntoIterator`を実装します。「イテレータ（`CounterIterator`）を生み出す」役割を持ちます。
2.  **`CounterIterator`（イテレータ）**: `Iterator`を実装します。「次の値（`next()`）を提供する」役割を持ちます。

-----

## サンプルコード： `Counter`

1から始まり、指定した`max`の値までを順番に返すイテレータを実装します。

```rust
// --- 1. イテレータ本体の構造体 ---
// 
// 'Iterator'トレイトを実装する構造体です。
// 現在どこまで数を数えたか('current')と、
// 最大値('max')を「状態」として持ちます。
struct CounterIterator {
    current: u32,
    max: u32,
}

// --- 2. 'Iterator' トレイトの実装 ---
//
// CounterIterator がイテレータとして振る舞うための
// 具体的なロジック（next()メソッド）を定義します。
impl Iterator for CounterIterator {
    // このイテレータが返す値の型
    type Item = u32;

    // 'next()' が呼ばれるたびに、次の値を返します。
    // これがイテレータの核となる処理です。
    fn next(&mut self) -> Option<Self::Item> {
        // まだ最大値に達していない場合
        if self.current < self.max {
            // 現在地を 1 増やす
            self.current += 1;
            // 増やした値を Some() で包んで返す
            Some(self.current)
        } else {
            // 最大値に達したら None を返し、ループの終了を知らせる
            None
        }
    }
}

// --- 3. コレクション本体の構造体 ---
//
// 'IntoIterator'トレイトを実装する構造体です。
// この例では、最大値だけを保持します。
struct Counter {
    max: u32,
}

// --- 4. 'IntoIterator' トレイトの実装 ---
//
// これにより、'Counter' は 'for' ループで使えるようになります。
// 役割は「自分自身をイテレータに変換する」ことです。
impl IntoIterator for Counter {
    // このイテレータが返す要素の型
    type Item = u32;
    
    // 生成されるイテレータの具体的な型（ステップ1で定義したもの）
    type IntoIter = CounterIterator;

    // 'into_iter()' メソッドの実装
    // 'self' (Counter自身) を消費して、
    // 'CounterIterator' のインスタンスを生成して返します。
    fn into_iter(self) -> Self::IntoIter {
        CounterIterator {
            current: 0,      // 0からスタート (next()で最初に+1されるため)
            max: self.max,   // Counterが持っていたmaxの値を引き継ぐ
        }
    }
}

// --- 5. 実行例 ---
fn main() {
    let my_counter = Counter { max: 5 };

    // Counter が IntoIterator を実装しているので、
    // 'for' ループで使えます。
    // 内部で my_counter.into_iter() が呼ばれます。
    println!("Counter (max=5) をループします:");
    for num in my_counter {
        println!("{}", num);
    }
    // 出力:
    // 1
    // 2
    // 3
    // 4
    // 5

    // 注意:
    // この 'into_iter(self)' は 'self' (値) を取るため、
    // 'my_counter' の所有権はループにムーブされます。
    // ループの後は 'my_counter' は使えません。
    // println!("{}", my_counter.max); // コンパイルエラー
}
```

-----

## 補足： `iter()` と `iter_mut()`

上記のサンプルは、`for item in collection`（所有権をムーブする）パターンのみを実装しています。

もし、`for item in &collection`（不変参照）や `for item in &mut collection`（可変参照）にも対応させたい場合は、**さらに追加で**

1.  不変参照用のイテレータ構造体（例: `CounterIter`)
2.  可変参照用のイテレータ構造体（例: `CounterIterMut`)

を定義し、それぞれ `impl<'a> IntoIterator for &'a Counter` と `impl<'a> IntoIterator for &'a mut Counter` を実装する必要があります。

まずは、上記サンプルの「`Iterator`を実装する構造体」と「`IntoIterator`を実装する構造体」の基本的な役割分担を理解するのが良いでしょう。