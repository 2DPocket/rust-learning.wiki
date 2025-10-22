# RustのOption\<T\>を理解する

### Rustには`null`がない：`Option<T>`の導入

多くのプログラミング言語では、値が存在しない状態を表すために`null`（または`nil`）が使われます。しかし、`null`は「億ドル単位の誤り」とも呼ばれるように、`null`の可能性があることを忘れて値にアクセスしようとし、実行時エラーを引き起こす原因となりがちです。

Rustはこの問題を解決するため、言語レベルで`null`を完全に排除しました。その代わりに、値が存在しない可能性をコンパイラに静的に検査させるための仕組みとして、**`Option<T>`** という`enum`型を提供しています。

### `Option<T>`とは何か？

`Option<T>`は、標準ライブラリで以下のように定義されているジェネリックな`enum`です。

```rust
pub enum Option<T> {
    None,    // 値が存在しないことを表す
    Some(T), // 型Tの値`T`が存在することを表す
}
```

  * `Some(T)`: 何らかの値が存在する状態。`T`はその値の型です。
  * `None`: `null`が担っていた「値が存在しない」状態。

この`enum`を使うことで、プログラマは値が存在しない可能性を型システムレベルで強制的に意識させられます。`Option<T>`型の値から中身を取り出すには、`None`の場合の処理を必ず記述する必要があり、`null`アクセスによる実行時エラーをコンパイル時に防ぐことができます。

`Option<T>`は非常に基本的な型であるため、`use`で明示的に読み込む必要はなく、`Some`と`None`は常にスコープ内にあります。

```rust
fn main() {
    let some_number: Option<i32> = Some(5);
    
    // Noneを単独で使う場合は、<T>の型を明示的に注釈する必要がある
    let no_number: Option<i32> = None;
}
```

### `?`演算子によるエラーの早期リターン

`Option`型の値が`None`であった場合にすぐに関数から`None`を返したい、という処理は頻繁に発生します。このような処理はネストした`match`や`if let`で記述できますが、コードが冗長になりがちです。

`?`演算子は、この定型処理を劇的に簡潔にします。`Option`型の値に対して`?`を使用すると、以下の処理が自動的に行われます。

  * 値が`Some(v)`であれば、`v`（中身の値）を返す。
  * 値が`None`であれば、その時点で関数全体から`None`を返す（早期リターン）。

**注意**: `?`演算子は、戻り値の型が`Option<T>`（または`Result<T, E>`）の関数内でしか使用できません。

```rust
// `?`演算子を使わない場合
fn add_verbose(num1: Option<i32>, num2: Option<i32>) -> Option<i32> {
    match num1 {
        Some(n1) => match num2 {
            Some(n2) => Some(n1 + n2),
            None => None,
        },
        None => None,
    }
}

// `?`演算子を使った場合
fn add_concise(num1: Option<i32>, num2: Option<i32>) -> Option<i32> {
    let n1 = num1?;
    let n2 = num2?;
    Some(n1 + n2)
}
```

### 値の取り出し：安全な方法と危険な方法

`Option<T>`から中の値`T`を取り出すためのメソッドがいくつか用意されています。

  * **`unwrap()`**: `Some(v)`であれば`v`を返しますが、`None`の場合は**パニック（プログラムのクラッシュ）を引き起こします**。値が絶対に`Some`であると論理的に保証できる場合や、テストコード以外での使用は慎重になるべきです。

  * **`unwrap_or(default_value)`**: `Some(v)`であれば`v`を返します。`None`の場合は、引数で指定された`default_value`（デフォルト値）を返します。こちらはパニックしないため、安全な方法です。

<!-- end list -->

```rust
fn main() {
    let some_val = Some(10);
    let none_val: Option<i32> = None;

    // 安全な方法
    let val1 = some_val.unwrap_or(0); // some_valはSome(10)なので、10が返る
    let val2 = none_val.unwrap_or(0); // none_valはNoneなので、デフォルト値の0が返る
    println!("val1: {}, val2: {}", val1, val2);

    // パニックする可能性のある危険な方法
    let val3 = some_val.unwrap(); // OK: 10が返る
    // let val4 = none_val.unwrap(); // NG: ここでパニックが発生しプログラムがクラッシュする
}
```

### 所有権の移動と`take`メソッド

`Option`型の変数を別の変数に束縛すると所有権が移動します。`take()`メソッドは、元の`Option`変数の値を`None`に書き換え、元の値（`Some(v)`または`None`）を返します。これにより、所有権を移動させつつ、元の変数を`None`として再利用可能な状態に保てます。元の値を変更するため、変数は`mut`である必要があります。

```rust
fn main() {
    let mut option_1 = Some("Hello".to_string());
    
    // option_1から値を取り出し、option_1はNoneになる
    let option_2 = option_1.take(); 

    println!("option_2 is: {:?}", option_2); // Some("Hello")
    println!("option_1 is now: {:?}", option_1); // None
}
```

### 所有権を回避する：値の借用

`Option`の中身の値の所有権を移動させずに、その値への参照（借用）だけを取得したい場合があります。

**不変の借用 (`&T`)**

  * **`ref`キーワード**: `match`や`if let`のパターン内で`ref`を使うと、中身の値を借用できます。
  * **`as_ref()`メソッド**: `Option<T>`を`Option<&T>`に変換します。これにより、`unwrap()`などを呼び出しても、得られるのは値への参照となり、所有権は移動しません。

<!-- end list -->

```rust
fn main() {
    let o = Some("hello".to_string());

    // 方法1: `ref`キーワードでパターン内で借用
    match &o { // o自体を借用
        Some(ref s) => println!("Borrowed with ref: {}", s),
        None => (),
    }

    // 方法2: `as_ref()`メソッドでOption<&T>に変換
    let s_ref = o.as_ref().unwrap();
    println!("Borrowed with as_ref: {}", s_ref);
    
    // `o`の所有権は移動していないので、再度使用できる
    println!("Original o is still available: {:?}", o);
}
```

**可変の借用 (`&mut T`)**
中身の値を変更したい場合は、可変参照を取得します。

  * **`ref mut`キーワード**: パターン内で可変参照を取得します。
  * **`as_mut()`メソッド**: `&mut Option<T>`を`Option<&mut T>`に変換します。

<!-- end list -->

```rust
fn main() {
    let mut o = Some("hello".to_string());

    // 方法1: `ref mut`で可変借用
    match &mut o {
        Some(ref mut s) => s.push_str(" world!"),
        None => (),
    }
    println!("Modified with ref mut: {:?}", o);

    // 方法2: `as_mut()`メソッド
    let s_mut_ref = o.as_mut().unwrap();
    s_mut_ref.push_str(" Again!");
    println!("Modified with as_mut: {:?}", o);
}
```