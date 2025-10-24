# トレイト (Trait) Self型

### 1\. `Self` 型とは

`Self`（大文字のS）は、Rustの特別なキーワードで、`impl` ブロックや `trait` 定義の文脈において、\*\*「まさに今実装している型自身」を指すエイリアス（別名）\*\*として機能します。

### 2\. 最も重要な区別: `Self` (型) vs `self` (引数)

Rustの学習において非常に重要な区別です。

  * **`Self` (大文字)**: **型**です。
    `fn new() -> Self` のように、`Person` や `String` といった型名が入る場所（主に戻り値や引数の型定義）で使います。
  * **`self` (小文字)**: **変数（引数）です。
    `fn method(&self)` のように、メソッドの第一引数の名前**として使われ、そのメソッドが呼び出されたインスタンス自身を指します。

| コード例 | `Self` / `self` の役割 |
| :--- | :--- |
| `fn new() -> Self` | `Self` は**戻り値の型**。`Person` 構造体の `impl` なら `Person` 型を指す。 |
| `fn method(&self)` | `self` は**引数名**。型は `&Self`（`&Person` など）となる。 |
| `fn consume(self)` | `self` は**引数名**。型は `Self`（`Person` など）となり、所有権をムーブする。 |

-----

### 3\. `impl` ブロックにおける `Self` (エイリアスとしての利用)

まず、構造体のメソッド実装 (`impl` ブロック) で `Self` を使う例を見てみましょう。

```rust
struct Person {
    name: String,
    age: u8,
}

/// Person構造体のメソッドを定義する
impl Person {
    /// Person構造体の生成を行う
    // 従来の書き方
    fn new_v1(name: String, age: u8) -> Person {
        Person { name, age }
    }

    // Self を使った書き方
    fn new(name: String, age: u8) -> Self {
        Self { name, age }
    }
}
```

この `impl Person` ブロックの中では、`Self` は `Person` と**全く同じ意味**になります。
`new` メソッドの戻り値 `Person` を `Self` と書くことができ、構造体を初期化する `Person { ... }` も `Self { ... }` と書くことができます。

正直なところ、この例だけでは `Self` の本当の価値は感じられません。「`impl Person` なのだから、`Self` が `Person` なのは当たり前だ」と思うかもしれません。

`Self` の真価は、次の「トレイト」で発揮されます。

-----

### 4\. `trait` 定義における `Self` の真価 (汎用性の確保)

「新しいインスタンスを生成する」という共通の振る舞いを `New` トレイトとして定義したい場合を考えます。

もし、戻り値の型を `Person` と具体的に決めてしまうと、このトレイトは `Person` 型専用になってしまい、他の構造体（例えば `Dog`）には使えません。

```rust
// 悪い例: Person 型専用になってしまっている
trait NewBad {
    fn new(name: String, age: u8) -> Person;
}
```

ここで `Self` を使います。`trait` 定義内で `Self` を使うと、「**このトレイトを将来実装する、あらゆる型**」という意味になります。

```rust
// 良い例: Self を使うことで汎用的なトレイトになる
trait New {
    fn new(name: String, age: u8) -> Self;
}
```

この `New` トレイトを、`Person` と `Dog` の両方に実装してみましょう。

```rust
struct Dog { name: String, age: u8 }

// Person構造体に対するNewトレイトの実装
// この impl ブロック内では、Self = Person
impl New for Person {
    fn new(name: String, age: u8) -> Self {
        Person { name, age }
    }
}

// Dog構造体に対するNewトレイトの実装
// この impl ブロック内では、Self = Dog
impl New for Dog {
    fn new(name: String, age: u8) -> Self {
        Dog { name, age }
    }
}
```

`New` トレイトは `Person` にも `Dog` にも実装でき、それぞれの `new` メソッドが正しく `Person` と `Dog` を返しています。これが `Self` の力です。

-----

### 5\. `Self` vs ジェネリクス (`<T>`)

「同じことはジェネリクス (`<T>`) でもできるのでは？」と思うかもしれません。

```rust
// ジェネリクスを使ったトレイト
trait NewGeneric<T> {
    fn new(name: String, age: u8) -> T;
}
```

このトレイトを `Person` に実装することは可能です。

```rust
// Person構造体に対するNewGenericトレイトの実装
impl NewGeneric<Person> for Person {
    fn new(name: String, age: u8) -> Person {
        Person { name, age }
    }
}
```

しかし、このアプローチには2つの問題点があります。

1.  **記述が冗長**: `impl NewGeneric<Person> for Person` のように、型を2回指定する必要があり面倒です。
2.  **【最重要】型を強制できない**: ジェネリクスは柔軟すぎるため、`new` メソッドの意図に反する実装が**文法的に可能**になってしまいます。

<!-- end list -->

```rust
// ジェネリクスの危険な実装
// Person の new メソッドなのに、Dog を返す実装
impl NewGeneric<Dog> for Person {
    fn new(name: String, age: u8) -> Dog {
        Dog { name, age }
    }
}
```

`Person` の `new` を呼び出したら `Dog` が返ってくる、というのは論理的におかしいですが、ジェネリクスを使った定義ではコンパイルが通ってしまいます。

一方、`Self` を使ったトレイトは、この間違いをコンパイル時に防いでくれます。

```rust
trait New {
    fn new(name: String, age: u8) -> Self;
}

impl New for Person {
    // エラー！ 戻り値は `Self` (つまり `Person`) である必要がある
    // error: change the output type to match the trait: `Person`
    fn new(name: String, age: u8) -> Dog {
        Dog { name, age }
    }
}
```

`Self` 型は、このように\*\*「実装する型」と「戻り値の型」が必ず同じであることを強制したい\*\*場合に非常に強力です。

-----

### 6\. `Self` を引数（レシーバ）として使う

`Self` は戻り値だけでなく、引数の型、特に `self` 引数の型を明示するためにも使われます。
`self: Box<Self>` というパターンは、`State` デザインパターンなどでよく見られます。

```rust
trait State {
    // このメソッドは、Box化された `Self` の所有権を消費し、
    // 新しい Box化された `State` を返す
    fn request_review(self: Box<Self>) -> Box<dyn State>;
    fn approve(self: Box<Self>) -> Box<dyn State>;
}
```

ここで `self: Box<Self>` は、以下を意味します。

  * **`self`**: 引数名は `self` です。
  * **`Box<Self>`**: その型は `Box<Self>`（ヒープに確保された、`Self` 型＝この `State` トレイトを実装している型）です。

これは、「このメソッドを呼び出すと、現在の状態オブジェクトは消費（ムーブ）され、新しい状態オブジェクトが返される」という振る舞いを定義しています。