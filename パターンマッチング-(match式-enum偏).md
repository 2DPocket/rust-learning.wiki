# パターンマッチング (match式 enum偏)

### enumのパターンマッチング

`enum`（列挙型）のパターンマッチングは、「バリアント（列挙子）」によるパターンマッチング、値を持つバリアントの場合は「バリアント + 値」によるパターンマッチングになります。

また、値を持つバリアントの場合は値の「**デストラクチャリング**（destructuring: 分解）」処理も同時に行われ、`match`アームの処理内でその値を使用することができます。

-----

### enumのパターンマッチングの基本

`enum`のバリアントによるパターンマッチングです。
バリアントをパターンに指定し、パターンに一致した処理を実行します。

```rust
#[derive(Debug, PartialEq)]
enum Status {
    Stop,
    Running,
    Error,
}

let status = Status::Stop;

match status {
    Status::Stop => println!("停止中です"),
    Status::Running => println!("実行中です"),
    Status::Error => println!("エラー発生"),
}
```

-----

### 値持ちバリアント (列挙子)のパターンマッチング

以下のようにバリアントに値を保持させることができます。

  * `Running`: タプル型で値が1つ（進捗率の値 `i32`）
  * `Sleep`: タプル型で値が2つ（待機時間 `i32`、待機理由 `String`）
  * `Error`: 構造体型（エラーコード `i32`、エラーメッセージ `String`）

<!-- end list -->

```rust
#[derive(Debug)]
enum Status {
    Stop,
    Running(i32), // 進捗率
    Sleep(i32, String), // 待機時間, 待機理由
    Error { code: i32, message: String }, // 構造体バリアント
}
```

-----

#### 1\. バリアントの値全体を無視するパターン

マッチングで進捗率は無視したいなど、とにかくステータスの種類（バリアント）だけをマッチングさせたい場合です。

`_`（ワイルドカード）や`..`（Rest パターン）を使用して値を無視します。

```rust
// 起動中 進捗率10%
let status = Status::Running(10);

match status {
    Status::Stop => println!("停止中"),
    
    // タプル型で値が1つの場合: _ を使う
    Status::Running(_) => println!("実行中"),
    
    // タプル型で値が2つ以上の場合: .. を使う
    Status::Sleep(..) => println!("待機中"),
    
    // 構造体型の場合: .. を使う
    Status::Error { .. } => println!("エラー発生"),
}
```

-----

#### 2\. 値を変数にバインドするパターン

マッチングでは値のチェックは不要だが、処理ブロックではその値を使いたい場合、パターンに変数を指定します。これにより値が変数に**バインド**（束縛）されます。

```rust
// 起動中 進捗率10%
let status = Status::Running(10);

match status {
    Status::Stop => println!("停止中"),
    
    // 値が progress 変数にバインドされる
    Status::Running(progress) => println!("実行中です 進捗率: {}%", progress),
    
    // 2つの値が wait_time, reason にバインドされる
    Status::Sleep(wait_time, reason) => {
        println!("待機中 待機時間: {} 待機理由: {}", wait_time, reason)
    },
    
    // 構造体型の場合: { } 構文でバインドする
    Status::Error { code, message } => {
        println!("エラー発生 エラーコード: {} メッセージ: {}", code, message)
    },
}
```

**タプル型で一部の要素を無視する**

`_` や `..` を使って一部の値だけをバインドすることもできます。

```rust
// reason のみを無視
Status::Sleep(wait_time, _) => println!("待機中 待機時間: {}", wait_time),

// 多数の要素があり、先頭以外を無視
// enum Enum1 {
//     Record1(i32, i32, i32, i32, i32),
// }
// let record1 = Enum1::Record1(1, 2, 3, 4, 5);
// match record1 {
//     // 要素1以外すべて無視
//     Enum1::Record1(1, ..) => println!("要素1の値は1です"),
//     _ => println!("その他の値"),
// }
```

**構造体型で一部のフィールドを無視する**

構造体型の場合も、`..` を使って一部のフィールドのみをバインドできます。

```rust
// code 以外を無視
Status::Error { code, .. } => println!("エラー発生 エラーコード: {}", code),
```

-----

#### 3\. 値をマッチング条件にし、同時にバインドするパターン

特定の値を持つ場合にのみマッチさせたい場合は、リテラル値や`@`（アットマーク）を使います。`@`を使うと、パターン（例: `1..=100`）にマッチした値を、指定した変数（例: `progress`）にバインドできます。

```rust
// 起動中 進捗率10%
let status = Status::Running(10);

match status {
    Status::Stop => println!("停止中"),
    
    // 0% は「起動中」とする
    Status::Running(0) => println!("起動中です"),
    
    // 1%～100% の範囲にマッチし、値を progress にバインド
    Status::Running(progress @ 1..=100) => println!("実行中です 進捗率: {}%", progress),
    
    // 待機時間が 0～10 の範囲にマッチし、値を wait_time にバインド
    Status::Sleep(wait_time @ 0..=10, _) => println!("待機中 待機時間が {} です", wait_time),
    
    // エラーコードが 1～100 の範囲にマッチし、値を cd にバインド
    Status::Error { code: cd @ 1..=100, .. } => println!("エラー発生 エラーコード: {}", cd),

    // 上記以外（例: Running(101) など）
    _ => println!("その他のステータス"),
}
```

-----

#### 4\. ifガード

`@`パターンで表現できない複雑な条件は、`if`ガードを使って指定できます。

```rust
match status {
    Status::Stop => println!("停止中です"),
    
    // Running の場合は if ガードで条件指定
    Status::Running(progress) if progress == 0 => {
        println!("起動中です")
    },
    Status::Running(progress) if (1..=100).contains(&progress) => {
        println!("実行中です 進捗率: {}%", progress)
    },
    
    Status::Sleep(wait_time, _) if (0..=10).contains(&wait_time) => {
        println!("待機中 待機時間が {} です", wait_time)
    },
    
    Status::Error { code, .. } if (1..=100).contains(&code) => {
        println!("エラー発生 エラーコード: {}", code)
    },
    
    _ => println!("その他"),
}
```

-----

### 値をパターンマッチングで使用すると所有権の移動が発生する

`String`のようにコピー特性（`Copy`トレイト）を持たない値をバインドすると、\*\*所有権の移動（move）\*\*が発生します。

```rust
// Error バリアントを生成
let status = Status::Error { 
    code: 1, 
    message: String::from("エラーです") 
};

match status {
    Status::Stop => println!("停止中"),
    
    // ここで status.message の所有権が message 変数に move される
    Status::Error { code, message } => {
        println!("エラー発生 エラーコード: {} メッセージ: {}", code, message)
    },
    _ => println!("その他"),
}

// status は `message` が move されたため「部分的にムーブされた」状態になり、
// もはや使用できない。
// println!("{:?}", status); // コンパイルエラー！
```

```text
error[E0382]: borrow of partially moved value: `status`
  --> src/main.rs:36:20
   |
32 |     Status::Error { code, message } => {
   |                           ------- value partially moved here
...
36 | println!("{:?}", status);
   |                    ^^^^^^ value borrowed here after partial move
```

#### 所有権移動を回避する方法

**1. マッチング対象の値を参照にする**

`match`する値そのものを`&`（アンパサンド）で参照にすると、バインドされる値もすべて参照（例: `message`は`&String`型）になるため、所有権は移動しません。

```rust
// status の参照（&status）に対して match する
match &status {
    Status::Stop => println!("停止中"),
    
    // message は &String 型として参照でバインドされる
    Status::Error { code, message } => {
        println!("エラー発生 エラーコード: {} メッセージ: {}", code, message)
    },
    _ => println!("その他"),
}
// status の所有権は移動していないので、まだ使える
println!("{:?}", status);
```

**2. `ref` キーワードで参照としてバインドする**

`match`は値渡し（`status`）で行いつつ、所有権をムーブさせたくないフィールドに`ref`キーワードを付けます。これにより、そのフィールドだけが参照（`&String`）としてバインドされます。

```rust
match status { // status 自体はムーブされる（が、ここでは問題ない）
    Status::Stop => println!("停止中"),
    
    // code は i32 (Copy) なのでコピー
    // message は ref を付けたので &String 型として参照バインド
    Status::Error { code, ref message } => {
        println!("エラー発生 エラーコード: {} メッセージ: {}", code, message)
    },
    _ => println!("その他"),
}
```