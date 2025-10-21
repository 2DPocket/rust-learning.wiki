# 構造体と`match`: データ構造でパターンマッチングする

`match`式は、`enum`だけでなく**構造体 (struct)** に対しても使うことができ、その内部データに基づいた複雑な分岐処理を安全かつ表現力豊かに記述できます。

`match`で構造体を扱う場合、そのフィールドを\*\*デストラチャリング（分解束縛）\*\*して、値を取り出したり、条件を比較したりするのが基本です。

# 構造体のフィールドに対するパターンマッチング

構造体のフィールドの値をパターンとして直接指定できます。リテラル値、範囲、`|`による複数条件などを組み合わせることが可能です。

```rust
struct Point {
    x: i32,
    y: i32,
}

let p = Point { x: 10, y: 30 };

match p {
    // 全フィールドの値が完全に一致する場合
    Point { x: 10, y: 20 } => println!("x=10, y=20です"),
    // フィールドに範囲や複数条件を指定
    Point { x: 10, y: 30 | 40 } => println!("x=10, y=30か40です"),
    Point { x: 11..=20, y: 20 } => println!("xは11-20の範囲, y=20です"),
    // フィールドをデストラチャリングして変数に束縛
    Point { x, y } => println!("x={}, y={} です", x, y),
}
```

# パターンの制御：フィールドの無視

すべてのフィールドをパターンに記述する必要はありません。`_`や`..`を使って一部のフィールドを無視できます。

- **一部のフィールドを無視する (`_`)：**
    `_`を使うと、個々のフィールドを無視できますが、フィールド数が多いと不便です。

- **残りのフィールドをすべて無視する (`..`)：**
    `..`（ドット2つ）を使うと、明示した以外の残りのフィールドをすべて無視できます。こちらが一般的で便利な方法です。

```rust
struct Rectangle {
    x: i32, y: i32, width: u32, height: u32,
}
let rect = Rectangle { x: 1, y: 2, width: 100, height: 200 };

match rect {
    // heightフィールドの値だけをチェックし、残りは無視
    Rectangle { height: 100, .. } => println!("高さは100です"),
    Rectangle { height: 200, .. } => println!("高さは200です"),
    _ => println!("高さはそれ以外です"),
}
```

# 複雑な条件の追加

#### **マッチガード (`if`条件)**
フィールド間の関係など、より複雑な条件を追加したい場合は**マッチガード**を使います。

```rust
// 正方形かどうかを判定
match rect {
    Rectangle { width, height, .. } if width == height => {
        println!("これは一辺{}の正方形です", width);
    },
    _ => println!("これは正方形ではありません"),
}
```

#### **`@`による値の束縛とマッチング**
フィールドの値が特定のパターンに一致するかを試しつつ、その値を後続の処理で使うために変数に束縛できます。

```rust
struct User { name: String, age: u32 }
let user = User { name: "Taro".to_string(), age: 18 };
match user {
    // ageが13-19の範囲にあるかチェックし、その値をteen_ageに束縛
    User { age: teen_age @ 13..=19, .. } => {
        println!("{}歳はティーンエイジャーです", teen_age);
    },
    User { name, .. } => println!("{}さんはティーンエイジャーではありません", name),
}
```

# `enum`と構造体を組み合わせたパターン

`enum`のバリアントが構造体をデータとして持つ場合も、ネストしたパターンでマッチングできます。

```rust
enum FigureType {
    Rectangle(Rectangle),
    Triangle(Point),
}
let figure = FigureType::Triangle(Point { x: 10, y: 20 });
match figure {
    // Triangleバリアントの中のPoint構造体のxフィールドが10の場合
    FigureType::Triangle(Point { x: 10, .. }) => println!("x=10の三角形"),
    _ => println!("その他"),
}
```

# `match`と所有権

`enum`の時と同様に、構造体をデストラチャリングする際に`String`のような`Copy`トレイトを持たないフィールドは、所有権がムーブします。その結果、元の変数は「部分的にムーブされた」状態になり、`match`式の後では使えなくなります。

```rust
struct Person { name: String, age: u32 }
let person = Person { name: "Taro".to_string(), age: 25 };

match person {
    // nameの所有権がアーム内の変数nameにムーブする
    Person { name, .. } => println!("{}さんは成年です", name),
}
// println!("{:?}", person); // コンパイルエラー！ personは部分的にムーブされたため使用不可
```

### 所有権の移動を回避する方法

所有権を移動させずに構造体のデータを扱いたい場合、2つの主要な方法があります。

#### **構造体の参照に対して`match`する**
`match &person` のように参照を対象にすると、デストラチャリングされる値もすべて参照になります。

```rust
match &person {
    // nameは &String 型の参照になり、所有権は移動しない
    Person { name, .. } => println!("{}さんは成年です", name),
}
println!("{:?}", person); // OK!
```

##### **`ref`キーワードで参照として束縛する**
パターンの中で`ref`キーワードを使うことで、そのフィールドだけを参照として束縛し、ムーブを防ぐことができます。

```rust
match person {
    // nameだけをrefで参照束縛する
    Person { ref name, .. } => println!("{}さんは成年です", name),
}
println!("{:?}", person); // OK!
```
