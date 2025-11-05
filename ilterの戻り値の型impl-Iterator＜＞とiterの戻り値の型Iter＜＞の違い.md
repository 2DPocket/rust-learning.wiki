### filterの戻り値の型impl Iterator<>とiterの戻り値の型Iter<>の違いは

これはRustの型システムにおける\*\*「具体的な型（Concrete Type）」**と**「抽象的な型（Abstract Type / impl Trait）」\*\*の違いを示す、非常に良い例です。

結論から言うと、`filter`を使ったコードが `impl Iterator` を使っているのは、**メソッドチェーンによって元の `Iter` とは異なる型が返されるため**です。

-----

## 1\. `Iter<'_, LinkElement>` （具体的な型）

まず、画像の下側にある単純なケースから見ていきましょう。

```rust
let target_urls: Iter<'_, LinkElement> = all_link_elements.iter();
```

  * **これは何か**: `Iter<'_, LinkElement>`（より正確には `std::slice::Iter`）は、スライス（`&[T]`）の `.iter()` メソッドが返す**構造体（struct）の具体的な名前**です。
  * **なぜ使えるか**: `all_link_elements.iter()` の戻り値は、まさに `Iter` という名前の構造体インスタンスです。そのため、変数の型としてその構造体の名前を直接指定できます。
  * **比喩**: 「トヨタのプリウス」という**具体的な車種名**を指定するようなものです。

-----

## 2\. `impl Iterator<Item = &&LinkElement>` （抽象的な型）

次に、画像の上側にある `filter` を使ったケースです。

```rust
let target_urls: impl Iterator<Item = &&LinkElement> = all_link_elements.iter()
    .filter(|elem: &&LinkElement| elem.level == level);
```

  * **これは何か**: `impl Iterator` は、「`Iterator` トレイトを実装している**何らかの型**」という意味を持つ構文です。これは型の具体的な名前ではなく、その型が持つ\*\*振る舞い（契約）\*\*を示します。
  * **なぜ `Iter` ではないのか**:
    1.  `all_link_elements.iter()` は `Iter` 型を返します。
    2.  しかし、その直後に `.filter(...)` メソッドを呼び出しています。
    3.  `.filter()` メソッドは、`Iter` 型を**返すわけではありません**。`filter`は「イテレータアダプタ」と呼ばれ、元のイテレータ（`Iter`）をラップした `Filter` という**全く別の構造体**を返します。
  * **実際の型**: `filter` が返す具体的な型は、`std::iter::Filter<std::slice::Iter<'_, LinkElement>, ...>` のような非常に長く複雑な名前になります。
  * **`impl Iterator` の利点**:
      * プログラマは、この `Filter<...>` という複雑な型名を正確に書く必要がありません。
      * `impl Iterator` と書くだけで、「具体的な型名は知らない（し、気にしたくない）が、とにかく `Iterator` トレイトを実装しており、`&&LinkElement` というアイテムを生成するものだ」ということをコンパイラに伝えられます。
  * **比喩**: 「時速100km以上で走れる**車**」という\*\*性能（振る舞い）\*\*を指定するようなものです。それがプリウス（`Iter`）であれ、フェラーリ（`Map`）であれ、ラシーン（`Filter`）であれ、呼び出し側は「車（`Iterator`）」として運転（イテレート）できれば良い、という考え方です。

-----

## 💡 まとめ

| 比較対象 | `Iter<'_, LinkElement>` | `impl Iterator<Item = ...>` |
| :--- | :--- | :--- |
| **分類** | **具体的な型** (Concrete Type) | **抽象的な型** (Abstract Type / `impl Trait`) |
| **意味** | `std::slice::Iter` という名前の構造体 | `Iterator` トレイトを実装する**何らかの**構造体 |
| **使われる場面** | `.iter()` を呼び出した直後など、型が明確な場合 | `.filter()` や `.map()` などで型が複雑になった場合 |
| **画像の例** | `all_link_elements.iter()` の戻り値 | `all_link_elements.iter().filter(...)` の戻り値 |

`filter` や `map` などのイテレータアダプタは、呼び出すたびに型が「ネスト」されて複雑になっていきます。`impl Trait`構文は、これらの実装詳細をカプセル化（隠蔽）し、コードの可読性と保守性を劇的に向上させるために導入された、Rustの重要な機能です。
