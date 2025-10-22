# Rustのトレイトを理解する（Self型編）

### `Self`型とは

`Self`型（大文字のSから始まります）は、`trait`定義や`impl`ブロック内で、\*\*そのトレイトを実装している型自身を指すエイリアス（別名）\*\*として機能します。

**`impl`ブロックにおける`Self`**
まず、構造体のメソッド実装（`impl`ブロック）を見てみましょう。`new`メソッドのようなコンストラクタパターンでは、自身のインスタンスを返します。この戻り値の型として、具体的な型名（`Person`）の代わりに`Self`を使用できます。

```rust
struct Person {
    name: String,
    age: u8,
}

impl Person {
    /// Person構造体のインスタンスを生成する
    fn new(name: String, age: u8) -> Self {
        // `Self` は `Person` と同義
        Self { name, age }
    }
}
```

`impl Person`ブロック内では、`Self`が`Person`を指すことは自明です。このため、`impl`ブロック単体では、`Self`は単なる型名のエイリアスに過ぎず、その利点は限定的です。

`Self`型の真価は、トレイト定義において発揮されます。

### トレイト定義における`Self`の価値

インスタンスを生成する振る舞いを抽象化するトレイトを考えてみましょう。もし戻り値を具体的な型（例: `Person`）で定義してしまうと、そのトレイトは`Person`専用となり、汎用性を失います。

```rust
// 汎用性に欠けるトレイト定義
trait NewPersonSpecific {
    fn new(name: String, age: u8) -> Person;
}
```

ここで戻り値の型を`Self`に置き換えることで、トレイトは「**実装する型自身のインスタンスを返す**」という抽象的な振る舞いを表現できるようになります。これにより、あらゆる型に対してこのトレイトを実装できるようになり、高い汎用性が生まれます。

```rust
// Selfを使い汎用性を高めたトレイト
trait New {
    fn new(name: String, age: u8) -> Self;
}

// 構造体の定義
struct Person { name: String, age: u8 }
struct Dog { name: String, age: u8 }

// Person構造体に対するNewトレイトの実装
impl New for Person {
    fn new(name: String, age: u8) -> Self { // ここでのSelfはPerson
        Person { name, age }
    }
}

// Dog構造体に対するNewトレイトの実装
impl New for Dog {
    fn new(name: String, age: u8) -> Self { // ここでのSelfはDog
        Dog { name, age }
    }
}

fn main() {
    // トレイトのメソッドを通じてインスタンスを生成
    let person = Person::new("太郎".to_string(), 20);
    let dog = Dog::new("ポチ".to_string(), 3);
}
```

### `Self`型 vs ジェネリクス`<T>`

同じような振る舞いは、ジェネリックな型パラメータ`<T>`を使っても実現できるように見えます。

```rust
trait NewGeneric<T> {
    fn new(name: String, age: u8) -> T;
}
```

しかし、`Self`型にはジェネリクスに比べて2つの大きな利点があります。

**1. 実装の簡潔さ**
ジェネリクスを使ったトレイトを実装する場合、`impl NewGeneric<Person> for Person` のように、どの型を返すのかを明示する必要があり、記述が冗長になります。`Self`型を使った場合は `impl New for Person` と書くだけで済み、はるかに簡潔です。

**2. 型の安全性と意味的な強制力**
ジェネリクスを使った場合、実装する型と戻り値の型が異なっていても、コンパイラはそれ許容してしまいます。例えば、`Person`のための実装であるにもかかわらず、`Dog`を返すという、意味的におかしな実装が可能です。

```rust
# struct Dog { name: String, age: u8 }
# struct Person { name: String, age: u8 }
# trait NewGeneric<T> { fn new(name: String, age: u8) -> T; }
// Person に実装しているのに、戻り値が Dog<T> になっている
impl NewGeneric<Dog> for Person {
    fn new(name: String, age: u8) -> Dog { // コンパイルは通ってしまう
        Dog { name, age }
    }
}
```

一方で、`Self`型を使ったトレイトでは、戻り値は**実装する型自身でなければならない**という制約がコンパイラによって強制されます。これにより、意味的に正しく、より安全なコードを書くことができます。

```rust
# struct Dog { name: String, age: u8 }
# struct Person { name: String, age: u8 }
# trait New { fn new(name: String, age: u8) -> Self; }
impl New for Person {
    // 戻り値を `Dog` にしようとするとコンパイルエラーになる
    // mismatched types: expected `Person`, found `Dog`
    // fn new(name: String, age: u8) -> Dog {
    //     Dog { name, age }
    // }

    // 正しくは Self (Person) を返す
    fn new(name: String, age: u8) -> Self {
        Person { name, age }
    }
}
```

### 応用例：`Box<Self>`

`Self`は、`Box<Self>`のように他の型と組み合わせて使うこともできます。これは、特にステートマシンパターンのような、ある状態（`self`）が次の状態オブジェクトを返すような設計で頻繁に利用されます。

```rust
trait State {
    // Box化された自分自身を消費し、次の状態をBoxで返す
    fn request_review(self: Box<Self>) -> Box<dyn State>;
    fn approve(self: Box<Self>) -> Box<dyn State>;
}
```