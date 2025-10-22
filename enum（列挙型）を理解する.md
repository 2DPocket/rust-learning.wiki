# Rustのenum（列挙型）を理解する

Rustにおける`enum`は、単なる定数のリストではありません。それぞれのヴァリアントが異なるデータを持つことができる「**代数的データ型 (Algebraic Data Type)**」として機能し、非常に表現力豊かで安全なプログラミングを可能にします。

### 1\. シンプルなEnum

まず、他の多くの言語でも見られる、関連データを持たないシンプルな`enum`から見ていきましょう。

**定義と値の取得**
`enum`を定義すると、各ヴァリアントには自動的に`0`から始まる整数値（**ディスクリミナント**）が割り当てられます。この値は、`as`キーワードを使って整数型にキャストすることで取得できます。

```rust
enum Color {
    BLACK, // 0
    BLUE,  // 1
    RED,   // 2
}

fn main() {
    let c = Color::BLACK;
    // enumを整数型にキャストして値を取得
    let i = c as i32;
    println!("{}", i); // "0"と出力
}
```

**明示的な値の指定**
ヴァリアントに特定の整数値を明示的に割り当てることもできます。値が指定されていないヴァリアントは、直前のヴァリアントの値 `+ 1` となります。

```rust
enum Color {
    BLACK = 100,
    BLUE,        // 101
    RED = 200,
}
```

**所有権と`Copy`トレイト**
重要な点として、Rustの`enum`は**デフォルトでは`Copy`トレイトを実装していません**。そのため、`Copy`を実装せずに`enum`型の変数を別の変数に束縛したり関数に値渡ししたりすると、所有権が移動します。

```rust
// #[derive(Copy, Clone)] // これがないと所有権が移動する
enum Color { BLACK, BLUE }

fn process_color(c: Color) { /* ... */ }

fn main() {
    let c = Color::BLACK;
    process_color(c); // ここでcの所有権が`process_color`関数へ移動する
    // if c == Color::BLUE { ... } // エラー: `c`はムーブされた後なので使用できない
}
```

もし整数型のように、代入後も元の変数を使い続けたい場合は、`#[derive(Copy, Clone)]`を`enum`定義の上に追加する必要があります。

**比較方法**
`enum`のヴァリアント同士を比較するには、いくつかの方法があります。

  * **`matches!`マクロ**: 特定のヴァリアントであるかどうかをチェックします。トレイトの実装が不要で、手軽に使えます。
  * **`==`演算子**: `#[derive(PartialEq)]`を追加することで、`==`や`!=`での比較が可能になります。
  * **`>`, `<`演算子**: `#[derive(PartialEq, PartialOrd)]`を追加することで、順序の比較も可能になります。

<!-- end list -->

```rust
#[derive(PartialEq, Debug)] // == 演算子のためにPartialEqを追加
enum Color {
    BLACK,
    BLUE,
}

fn main() {
    let c = Color::BLACK;

    // 方法1: matches! マクロ (トレイト不要)
    if matches!(c, Color::BLACK) {
        println!("It's black!");
    }

    // 方法2: == 演算子 (PartialEqが必要)
    if c == Color::BLACK {
        println!("It's definitely black!");
    }
}
```

### 2\. 関連データを持つEnum

Rustの`enum`が真価を発揮するのは、ヴァリアントがデータを持つことができる点です。これにより、**複数の異なる状態や型を一つの`enum`型として安全に表現できます。**

**定義とインスタンス化**
ヴァリアント名の後に `()` や `{}` を続けることで、タプルや構造体のような関連データを定義できます。

```rust
// ヴァリアントごとに異なるデータ構造を持つEnum
enum Message {
    Quit,                               // データなし (ユニット型)
    Move { x: i32, y: i32 },            // 匿名構造体
    Write(String),                      // Stringを一つ持つタプル
    ChangeColor(i32, i32, i32),         // 3つのi32を持つタプル
}

fn main() {
    // 各ヴァリアントのインスタンスを生成
    let msg1 = Message::Quit;
    let msg2 = Message::Move { x: 10, y: 20 };
    let msg3 = Message::Write("Hello, world!".to_string());
    let msg4 = Message::ChangeColor(0, 255, 255);
}
```

**比較方法**
関連データを持つ`enum`を`==`で比較する場合も、`#[derive(PartialEq)]`が必要です。このときの比較は、**ヴァリアントの種類と、保持しているデータの値の両方**が一致するかどうかで行われます。

```rust
#[derive(PartialEq, Debug)]
enum Message {
    Write(String),
    Quit,
}

fn main() {
    let msg1 = Message::Write("hello".to_string());
    let msg2 = Message::Write("hello".to_string());
    let msg3 = Message::Write("goodbye".to_string());
    let msg4 = Message::Quit;
    
    // ヴァリアントとデータの両方が一致
    println!("msg1 == msg2: {}", msg1 == msg2); // true

    // ヴァリアントは同じだが、データが異なる
    println!("msg1 == msg3: {}", msg1 == msg3); // false

    // ヴァリアントが異なる
    println!("msg1 == msg4: {}", msg1 == msg4); // false
}
```

**関連データへのアクセス**
`enum`が持つ関連データへアクセスするには、`match`式や`if let`を使った**パターンマッチング**が使われます。これにより、安全かつ網羅的に各ヴァリアントを処理できます。（パターンマッチングの詳細は別項で解説します。）