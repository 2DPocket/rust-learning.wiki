# `enum`と`match`: Rustにおける最も強力な組み合わせ

Rustにおいて、`enum`（列挙型）は「ありうる状態」を定義するための強力な型です。

そして、その`enum`の各バリアント（列挙子）に応じて処理を分岐させる最も安全で慣用的な方法が`match`式です。

`match`は`enum`と組み合わせることで、コンパイラがすべての可能性をチェックしてくれるため、非常に堅牢なコードを書くことができます。

# `enum`の基本的なパターンマッチング

データを持たない単純な`enum`の場合、`match`のアームには各バリアントを記述します。

`enum`に対する`match`は網羅的である必要があるため、すべてのバリアントを記述しなければコンパイルエラーになります。

```rust
enum Status {
    Stop,
    Running,
    Error,
}

let status = Status::Running;

match status {
    Status::Stop => println!("停止中です"),
    Status::Running => println!("実行中です"),
    Status::Error => println!("エラーが発生しました"),
}
```

# データを持つ`enum`のデストラチャリング

`enum`の真価は、各バリアントが異なるデータを持てる点にあります。`match`式では、これらのデータを **デストラチャリング（分解束縛）** して、アームの中で変数として利用できます。

※デストラチャリング（分解束縛）: JavaScriptの分配

```rust
#[derive(Debug)]
enum Status {
    Stop,
    Running(u32), // 進捗率
    Sleep(u32, String), // 待機時間, 待機理由
    Error { code: u32, message: String }, // エラーコード, メッセージ
}

// ...

let status = Status::Sleep(300, String::from("I/O wait"));

match status {
    Status::Stop => println!("停止中"),
    // Runningバリアントの値を progress という変数に束縛
    Status::Running(progress) => println!("実行中です 進捗率: {}%", progress),
    // Sleepバリアントの値を wait_time と reason に束縛
    Status::Sleep(wait_time, reason) => println!("待機中 待機時間:{} 理由:{}", wait_time, reason),
    // Errorバリアントの値を code と message に束縛
    Status::Error { code, message } => println!("エラー発生 コード:{} メッセージ:{}", code, message),
}
```

# デストラチャリングの制御

マッチングの際に、`enum`のデータの一部または全部を無視することも可能です。

#### **値の一部を無視する (`_`)**
`_`（アンダースコア）を使うことで、特定のフィールドや要素を無視できます。

```rust
// Sleepバリアントの理由(reason)だけを無視
match status {
    Status::Sleep(wait_time, _) => println!("待機中 待機時間:{}", wait_time),
    // ... 他のアーム
}
```

#### **残りの値をすべて無視する (`..`)**
`..`（ドット2つ）を使うことで、指定した以外の残りのフィールド/要素をすべて無視できます。これは特にフィールド数が多い構造体形式のバリアントで便利です。

```rust
// Errorバリアントのcodeだけを使い、残りを無視
match status {
    Status::Error { code, .. } => println!("エラー発生 コード:{}", code),
    // ... 他のアーム
}
```

# パターンへの条件追加

#### **`@`による値の束縛とマッチング**
`変数名 @ パターン`構文を使うと、バリアント内の値が特定のパターン（範囲など）に一致するかを試しつつ、その値を後続の処理で使うために変数に束縛できます。

```rust
// Runningバリアントで、進捗率が1%から100%の範囲にある場合のみマッチ
match status {
    Status::Running(progress @ 1..=100) => println!("実行中です 進捗率: {}%", progress),
    // ... 他のアーム
}
```

#### **マッチガード (`if`条件)**
`@`構文よりも複雑な条件を追加したい場合は、アームの末尾に`if`条件を付ける**マッチガード**が有効です。

```rust
match status {
  // progressが1より大きく100以下の場合にマッチ
  Status::Running(progress) if progress > 0 && progress <= 100 => {
      println!("実行中です 進捗率: {}%", progress);
  },
  // ... 他のアーム
}
```

# `match`と所有権

`enum`のバリアントをデストラチャリングする際、`String`のような`Copy`トレイトを持たないデータは、所有権が`match`ブロック内の変数に **ムーブ（移動）** します。その結果、元の`enum`変数は「部分的にムーブされた」状態になり、`match`式の後では使えなくなります。

```rust
let status = Status::Error { code: 500, message: String::from("Internal Server Error") };

match status {
    Status::Error { code, message } => { // messageの所有権がここにムーブする
        println!("Error {}: {}", code, message);
    },
    _ => (),
}

// println!("{:?}", status); // コンパイルエラー！ statusは部分的にムーブされたため使用不可
```

### 所有権の移動を回避する方法

所有権を移動させずに`enum`のデータを扱いたい場合、2つの主要な方法があります。

#### **`enum`の参照に対して`match`する**
`match`する対象を`&status`のように参照にすると、デストラチャリングされる値もすべて参照になります。これにより、所有権は移動しません。

```rust
match &status {
    // messageは &String 型の参照になり、所有権は移動しない
    Status::Error { code, message } => {
        println!("Error {}: {}", code, message);
    },
    _ => (),
}
println!("{:?}", status); // OK!
```

#### **`ref`キーワードで参照として束縛する**
パターンの中で`ref`キーワードを使うことで、その値だけを参照として束縛し、ムーブを防ぐことができます。

```rust
match status {
    // messageだけをrefで参照束縛する
    Status::Error { code, ref message } => {
        println!("Error {}: {}", code, message);
    },
    _ => (),
}
println!("{:?}", status); // OK!
```