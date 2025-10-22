# Rustのトレイトを理解する（トレイトの継承）

Rustのトレイトには、他のトレイトを継承する機能があります。ただし、これはJavaのようなクラスベースのオブジェクト指向言語における「実装の継承」とは異なります。Rustにおけるトレイトの継承は、「**あるトレイトを実装するためには、その前提条件として別のトレイトも実装済みでなければならない**」という制約、すなわち\*\*スーパープレイと（Supertrait）\*\*を定義する機能です。

### トレイト継承の定義

トレイトを継承するには、`trait サブトレイト: スーパープレイと` のように、コロン `:` の後に継承したいトレイト（スーパープレイと）を指定します。

以下の例では、`Draw` トレイトが `Print` トレイトを継承しています。これにより、「`Draw`トレイトを実装する型は、必ず`Print`トレイトも実装していなければならない」というルールが課せられます。

```rust
// スーパープレイと
trait Print {
    fn print(&self);
}

// Printを継承するサブトレイト
// `Draw`を実装する型は、`Print`の実装も要求される
trait Draw: Print {
    fn draw(&self);
}
```

### トレイト継承の実装ルール

`Draw` トレイトをジェネリック構造体 `MyValue<T>` に実装してみましょう。

```rust
use std::fmt::Display;

// -- トレイト定義 (上記と同じ) --
trait Print { fn print(&self); }
trait Draw: Print { fn draw(&self); }

// -- 実装対象の構造体 --
struct MyValue<T> {
    value: T,
}
```

**継承元のトレイト（スーパープレイと）の実装は必須**
この状態で `Draw` トレイトだけを実装しようとすると、コンパイラは `Print` トレイトが実装されていないという理由でエラーを出力します。

```rust
# trait Print { fn print(&self); }
# trait Draw: Print { fn draw(&self); }
# struct MyValue<T> { value: T, }
# use std::fmt::Display;
// コンパイルエラーになる例
// impl<T: Display> Draw for MyValue<T> {
//     fn draw(&self) {
//         println!("draw");
//     }
// }

// error[E0277]: the trait bound `MyValue<T>: Print` is not satisfied
// --> a trait `A` may be implemented for a type `T` only if `T` also implements `A`'s supertraits
```

このエラーは、`Draw` の実装の前提条件である `Print` の実装が満たされていないことを示しています。

**正しい実装方法**
このエラーを解消するには、`MyValue<T>` に対して `Print` トレイトと `Draw` トレイトの両方を、それぞれの `impl` ブロックで実装する必要があります。

重要なのは、`Print` トレイトの `print` メソッドを `impl Draw` ブロック内に記述することはできず、必ず `impl Print` ブロックに分けて実装しなければならない点です。

```rust
# trait Print { fn print(&self); }
# trait Draw: Print { fn draw(&self); }
# struct MyValue<T> { value: T, }
# use std::fmt::Display;
// -- 正しい実装 --

// まず、スーパープレイとである `Print` を実装する
impl<T: Display> Print for MyValue<T> {
    fn print(&self) {
        println!("print: {}", self.value);
    }
}

// 次に、サブトレイトである `Draw` を実装する
impl<T: Display> Draw for MyValue<T> {
    fn draw(&self) {
        println!("draw process start...");
        // `Draw` は `Print` を継承しているため、`self` が `Print` のメソッドを持つことが保証されている
        // そのため、`impl Draw` ブロック内から `print` メソッドを呼び出すことができる
        self.print();
        println!("...draw process end");
    }
}

fn main() {
    let value = MyValue { value: 100 };
    value.draw();
}
```

このように、トレイトの継承は、特定のトレイトがより高度な能力を持つために、基礎となる別の能力（トレイト）を要求するための強力な設計ツールです。サブトレイトの実装内では、スーパープレイとのメソッドが利用可能であることがコンパイラによって保証されます。