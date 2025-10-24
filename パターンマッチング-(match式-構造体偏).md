# パターンマッチング (match式 構造体偏)

構造体のフィールドの値をパターンとして指定します。
構造体の場合、パターンマッチングと同時に、フィールドの「**デストラクチャリング**（destructuring: 分解）」処理も行われ、処理ブロックでフィールドの値を使用することができます。

```rust
struct Point {
    x: i32,
    y: i32,
}
```

-----

### 1\. 全フィールドを指定するパターン

```rust
let point = Point { x: 10, y: 20 };

match point {
    // 全フィールドの値をリテラルで指定
    Point { x: 10, y: 20 } => println!("x=10, y=20です"),
    
    // フィールドに範囲パターンを指定
    Point { x: 11..=20, y: 20 } => println!("x=11~20, y=20です"),
    
    // フィールドに | (or) パターンを指定
    Point { x: 10, y: 30 | 40 } => println!("x=10, y=30 or 40です"),
    
    // フィールド値を変数にバインド (デストラクチャリング)
    // x, y を分解するので、処理でフィールド x, y の値を参照できる
    Point { x, y } => println!("x={}, y={} です", x, y),
}
```

*(補足: `Point { x, y }` は `Point { x: x, y: y }` の省略記法です)*

-----

### 2\. フィールドを無視するパターン

#### 全フィールドを無視するパターン

構造体フィールドの値をすべて無視する場合は、`..`（Restパターン）を指定します。

```rust
match point {
    Point { x: 10, y: 20 } => println!("x=10, y=20です"),
    
    // x, y の値が不要な場合の網羅指定
    Point { .. } => println!("上記以外のPointです"),
}
```

#### フィールドの一部を無視するパターン

構造体フィールドの一部を無視する場合は、必要なフィールドだけ指定して、最後に `..` を指定します。

```rust
#[derive(Debug)]
struct Rectangle {
    x: i32, // X座標
    y: i32, // y座標
    w: i32, // 幅
    h: i32, // 高さ
}

let rect = Rectangle { x: 1, y: 2, w: 10, h: 20 };

// h 以外は無視
match rect {
    Rectangle { h: 10, .. } => println!("高さは10です"),
    Rectangle { h: 20, .. } => println!("高さは20です"),
    Rectangle { h: 30, .. } => println!("高さは30です"),
    _ => println!("高さはそれ以外です"),
}
```

#### `_`（ワイルドカード）を使っても一部を無視できる

アームの網羅性のために `_` を使ってきましたが、フィールドの値を無視する場合も使用できます。
ですが、構造体で一部のフィールドを無視する場合、無視するフィールド全てに `_` を指定するのは手間です。一般的には `..` を使用します。

```rust
match rect {
    // '.. ' を使う代わりに、w, x, y を個別に無視する
    Rectangle { h: 10, w: _, x: _, y: _ } => println!("高さは10です"),
    Rectangle { h: 20, w: _, x: _, y: _ } => println!("高さは20です"),
    Rectangle { h: 30, w: _, x: _, y: _ } => println!("高さは30です"),
    _ => println!("高さはそれ以外です"),
}
```

-----

### 3\. ifガード

複雑な条件の場合は`if`ガード機能を使います。

```rust
match rect {
    // w と h を比較 (デストラクチャリングとifガードの併用)
    Rectangle { w, h, .. } if w == h => println!("正方形です (幅: {}, 高さ: {})", w, h),
    _ => println!("正方形以外です"),
}
```

-----

### 4\. 別の変数に代入する (@パターン)

`@`（アットマーク）を使って、パターンにマッチしたフィールドの値を別の名前の変数に代入できます。
構文は `フィールド名: 変数名 @ 条件` となります。

*(※以下は`enum`の例ですが、構造体フィールドでも構文は同じです)*

```rust
// Status::Error { code: 10, ... } のような構造体バリアントを想定
match status {
    // フィールド code の値が 1..=100 の範囲なら、
    // その値を cd 変数に代入する
    Status::Error { code: cd @ 1..=100, .. } => println!("エラー発生 エラーコード: {}", cd),
    _ => { /* ... */ }
}
```

-----

### 5\. enumの値が構造体の場合のパターンマッチング

`enum`のバリアントが構造体を保持している場合、パターンをネスト（入れ子に）させることができます。

```rust
struct Figure {
    x: i32,
    y: i32,
}

enum FigureType {
    Rectangle(Figure),
    Triangle(Figure),
}

// 先に `enum` のインスタンスを作成する
let figure = FigureType::Triangle(Figure { x: 10, y: 20 });

match figure {
    // 構造体のフィールドを直接パターンに指定
    FigureType::Triangle(Figure { x: 10, .. }) => println!("X=10の三角形です"),
    FigureType::Rectangle(..) => println!("長方形です"),
    _ => println!("その他です"),
}
```

-----

### 6\. パターンマッチングの分配は所有権移動が発生する

`String`のようにコピー特性（`Copy`トレイト）を持たないフィールドを値でバインドすると、\*\*所有権の移動（move）\*\*が発生します。

```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: i32,
}

// 先に `Person` インスタンスを作成
let person = Person { name: String::from("Taro"), age: 20 };

match person {
    // age: 0..20 (0～19歳) にマッチ
    // このアームで person.name の所有権が name に move される
    Person { name, age: 0..20 } => println!("{}さんは未成年です。", name),
    
    // このアームでも person.name の所有権が name に move される
    Person { name, .. } => println!("{}さんは成年です。", name),
}

// `person` は `name` フィールドが move されたため、
// 「部分的にムーブされた」状態になり、もはや使用できない。
// println!("{:?}", person); // コンパイルエラー！
```

```text
error[E0382]: borrow of partially moved value: `person`
 --> src/main.rs:173:20
  |
169 |     Person { name, age: 0..20 } => println!("{}さんは未成年です。", name),
  |              ---- value partially moved here
170 |     Person { name, .. } => println!("{}さんは成年です。", name),
  |              ---- value partially moved here
...
173 | println!("{:?}", person);
  |                    ^^^^^^ value borrowed here after partial move
```

#### 所有権移動を回避する方法

**1. マッチング対象の値を参照にする**
`match &person { ... }` のように、`person`の参照に対して`match`します。

```rust
// &person (参照) に対して match
match &person {
    // name は &String 型 (参照) としてバインドされる
    Person { name, age: 0..20 } => println!("{}さんは未成年です。", name),
    Person { name, .. } => println!("{}さんは成年です。", name),
}
// person の所有権は移動していない
println!("{:?}", person); 
```

**2. `ref` キーワードで参照としてバインドする**
`match person { ... }` のまま、所有権をムーブさせたくないフィールドに `ref` を付けます。

```rust
match person {
    // ref name とすることで、name は &String 型 (参照) としてバインドされる
    Person { ref name, age: 0..20 } => println!("{}さんは未成年です。", name),
    Person { ref name, .. } => println!("{}さんは成年です。", name),
}
```

-----

### 資料

  * パターン記法 (The Rust Programming Language)
  * The Rust Reference Patterns