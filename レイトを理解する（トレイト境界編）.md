# Rustのトレイトを理解する（トレイト境界編）

トレイト境界（Trait Bound）は、ジェネリックな型パラメータが満たすべき制約を定義するための構文です。これにより、ジェネリックな関数や構造体が、特定のトレイトを実装した型でのみ動作するように保証できます。

### トレイト境界の基本構文

**`impl Trait` からトレイト境界へ**
複数の引数が同じトレイトを実装することを要求する場合、`impl Trait` を繰り返し使うと冗長になりがちです。

```rust
# trait Greet {}
//冗長な例
fn communicate(p1: &impl Greet, p2: &impl Greet, p3: &impl Greet) { /* ... */ }
```

このようなケースでは、ジェネリック型 `T` を導入し、その `T` が `Greet` トレイトを実装している必要がある、というトレイト境界を指定することで、はるかに簡潔に記述できます。

```rust
# trait Greet {}
// トレイト境界を使った簡潔な例
fn communicate<T: Greet>(p1: &T, p2: &T, p3: &T) { /* ... */ }
```

複数のトレイト境界を指定する場合は `+` を用います。これは、型 `T` が `Greet` と `Display` の**両方**を実装していることを要求します。

```rust
use std::fmt::Display;
# trait Greet {}
fn communicate<T: Greet + Display>(p1: &T, p2: &T, p3: &T) { /* ... */ }
```

**`where`句による可読性の向上**
型パラメータやトレイト境界が複雑になると、関数シグネチャが長くなり読みにくくなります。`where`句を使うと、これらの制約を分離して記述でき、可読性が大幅に向上します。

```rust
use std::fmt::{Debug, Display};

// where句を使わない場合
fn some_function<T: Display + Clone, U: Clone + Debug>(t: &T, u: &U) -> i32 { /* ... */ 42 }

// where句を使った場合
fn some_function_where<T, U>(t: &T, u: &U) -> i32
where
    T: Display + Clone,
    U: Clone + Debug,
{
    /* ... */
    42
}
```

### 戻り値とトレイト境界

戻り値の型を指定する際、`<T: Trait>` と `impl Trait` は似ていますが、**型の決定権が誰にあるか**という点で根本的に異なります。

  * `fn func() -> impl Trait`

      * **関数実装側**が、返す具体的な型を決定します。呼び出し側は、それが `Trait` を実装していることしか知りません。

  * `fn func<T: Trait>() -> T`

      * **関数呼び出し側**が、`T` にどの具体的な型を割り当てるかを決定します。関数実装側は、その `T` を生成して返さなければなりません。

そのため、以下のコードはコンパイルエラーになります。呼び出し側が `T` としてどんな型を指定するかわからないのに、関数実装が特定の `Japanese` 型を返そうとしており、型が一致しないためです。

```rust
# trait Greet {}
# struct Japanese { name: String }
// エラーになる例
// fn new_japanese<T: Greet>(name: String) -> T {
//     Japanese { name } // エラー: TとJapaneseは一致しない
// }
```

この場合は、関数実装側が型を決定する `impl Greet` を使うのが正解です。

```rust
# trait Greet {}
# struct Japanese { name: String }
# impl Greet for Japanese {}
fn new_japanese(name: String) -> impl Greet {
    Japanese { name } // OK
}
```

一方で、`<T: Trait> -> T` 形式が有効な場合もあります。それは、関数の入力から `T` の具体的な型が決定できる場合です。`clone` メソッドはその典型例です。

```rust
// 有効な例
fn clone_item<T: Clone>(item: &T) -> T {
    item.clone() // itemの型はTなので、clone()の結果も同じT型になる
}
```

-----

### ジェネリック構造体とトレイト境界

トレイト境界は、構造体定義や、その構造体に対する `impl` ブロックでも極めて重要な役割を果たします。

**1. 構造体定義に境界を指定する**
構造体 `Screen` の型パラメータ `T` に `Draw` トレイトを要求することで、`components` フィールドには `Draw` を実装した型の要素しか格納できないように保証できます。

```rust
# pub trait Draw { fn draw(&self); }
struct Screen<T: Draw> {
    pub components: Vec<T>,
}
```

この定義がある場合、`Screen` を実装する `impl` ブロックでも、同じ `T: Draw` の制約を記述する必要があります。構造体定義（設計）が要求する制約を、実装が破ることはできないためです。

```rust
# use std::fmt::Display;
# pub trait Draw { fn draw(&self); }
# struct Screen<T: Draw> { pub components: Vec<T> }
// impl<T> Screen<T> { ... } // エラー: T: Draw が欠けている

// OK: 構造体定義と同じトレイト境界を指定
impl<T: Draw> Screen<T> {
    fn display_1(&self) {}
}

// OK: 構造体定義の境界に加え、さらに厳しい境界を指定することも可能
impl<T: Draw + Display> Screen<T> {
    fn display_2(&self) {}
}
```

[cite\_start]この構造体は、`Draw` を実装していない `Component1` 型でインスタンス化しようとするとコンパイルエラーになります [cite: 319, 328, 340]。

**2. `impl` ブロックにのみ境界を指定する（条件付きメソッド）**
構造体定義自体にはトレイト境界を設けず (`struct Screen<T>`)、`impl` ブロックごとに異なる境界を指定することで、`T` が特定のトレイトを実装している場合にのみ有効になるメソッドを定義できます。

```rust
use std::fmt::Display;
pub trait Draw { fn draw(&self); }

// トレイト境界のないジェネリック構造体
struct Screen<T> {
    pub components: Vec<T>,
}

// Tがどんな型でも有効なメソッド
impl<T> Screen<T> {
    fn display_1(&self) {}
}

// TがDrawを実装している場合のみ有効なメソッド
impl<T: Draw> Screen<T> {
    fn display_2(&self) {}
}

// TがDisplayを実装している場合のみ有効なメソッド
impl<T: Display> Screen<T> {
    fn display_3(&self) {}
}

// TがDrawとDisplayの両方を実装している場合のみ有効なメソッド
impl<T: Draw + Display> Screen<T> {
    fn display_4(&self) {}
}

// --- 検証 ---
struct Component1; // トレイト実装なし
struct Component2; // Drawのみ実装
impl Draw for Component2 { fn draw(&self) {} }
struct Component4; // Draw + Displayを実装
impl Draw for Component4 { fn draw(&self) {} }
impl Display for Component4 { fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result { write!(f, "C4") } }

fn main() {
    let screen_1: Screen<Component1> = Screen { components: Vec::new() };
    screen_1.display_1(); // OK
    // screen_1.display_2(); [cite_start]// エラー: Component1はDrawを実装していない [cite: 217]

    let screen_2: Screen<Component2> = Screen { components: Vec::new() };
    screen_2.display_1(); // OK
    screen_2.display_2(); // OK
    // screen_2.display_3(); [cite_start]// エラー: Component2はDisplayを実装していない [cite: 222]

    let screen_4: Screen<Component4> = Screen { components: Vec::new() };
    screen_4.display_1(); // OK
    screen_4.display_2(); // OK
    screen_4.display_3(); // OK
    screen_4.display_4(); // OK
}
```

-----

### ジェネリクスと所有権：値 (`T`) vs 参照 (`&T`)

[cite\_start]トレイト境界を指定すると、ジェネリック関数が値と参照のどちらを受け入れるかが厳密になります [cite: 369]。

`MyTrait` を `MyStruct` に実装した場合を考えます。

```rust
trait MyTrait { fn method(&self); }
struct MyStruct;
impl MyTrait for MyStruct { fn method(&self) {} }
```

[cite\_start]この時、`T: MyTrait` という境界を持つ関数 `do_something<T: MyTrait>(val: T)` は、`MyStruct` の**値**を要求します。ここに参照 `&MyStruct` を渡すと、`&MyStruct` 自体は `MyTrait` を実装していないため、コンパイルエラーになります [cite: 380]。

```rust
# trait MyTrait { fn method(&self); }
# struct MyStruct;
# impl MyTrait for MyStruct { fn method(&self) {} }
fn do_something<T: MyTrait>(val: T) { /* ... */ }

fn main() {
    let my_struct = MyStruct;
    do_something(my_struct); // OK: T は MyStruct
    // do_something(&my_struct); [cite_start]// エラー: T は &MyStruct となるが、&MyStruct にはMyTraitが実装されていない [cite: 375]
}
```

[cite\_start]この挙動は、トレイト境界がない場合とは異なります。`fn generic<T>(val: T)` は、`T` が `MyStruct` にも `&MyStruct` にもなりうるため、両方の呼び出しを受け入れます [cite: 364]。

[cite\_start]解決策は、関数が参照を期待することを明示するか、参照型 `&MyStruct` に対してもトレイトを実装することです。しかし、多くの場合、関数のシグネチャを `fn do_something<T: MyTrait>(val: &T)` のように、意図に合わせて明確に定義する方が良い設計と言えます [cite: 429]。