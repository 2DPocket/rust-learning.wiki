# Rustのカスタムデータ型：構造体 (Struct)
Rustでは、関連する複数の値をまとめて、意味のある一つの単位として扱うためのカスタムデータ型「構造体 (struct)」を定義できます。

これは、他のオブジェクト指向言語における「クラス」のデータ保持機能に似ていますが、Rustではデータとその振る舞い（メソッド）を分けて定義するのが特徴です。

# 構造体の定義
structキーワードを使って、構造体の名前と、その内部に保持するデータフィールドを定義します。各フィールドには名前と型を指定します。

```rust
// ユーザー情報を保持するUser構造体
#[derive(Debug)] // (後述)デバッグ目的での表示を可能にする
struct User {
    name: String,
    email: String,
    sign_in_count: u64,
    active: bool,
}
```

### タプル構造体
フィールド名が不要で、型全体の名前だけが欲しい場合には「タプル構造体」が便利です。これにより、単なるタプルに型としての意味を与えることができます 。

```rust
// RGBカラーモデルを表すタプル構造体
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);
```

# 構造体のインスタンス化
定義した構造体を使うには、そのインスタンス（実体）を作成します。

```rust
let user1 = User {
    email: String::from("user1@example.com"),
    name: String::from("Taro Yamada"),
    active: true,
    sign_in_count: 1,
};
```

### フィールド初期化の省略記法
フィールド名と同じ名前の変数からインスタンスを作成する場合、`name: name`のように書く代わりに、変数名を省略できます 。

```rust
let name = String::from("Jiro Tanaka");
let email = String::from("user2@example.com");
let user2 = User {
    name, // `name: name` の省略形
    email, // `email: email` の省略形
    active: true,
    sign_in_count: 1,
};
```

### 構造体更新記法
既存のインスタンスの値を元に、一部のフィールドだけを変更した新しいインスタンスを作成する場合、「構造体更新記法 (..)」が使えます 。

```rust
let user3 = User {
    email: String::from("user3@example.com"),
    name: String::from("Saburo Suzuki"),
    ..user1 // activeとsign_in_countはuser1の値を引き継ぐ
};
```

# 構造体と所有権
構造体の所有権のルールは、そのフィールドの型によって決まります。

- u64やboolのようなCopyトレイトを持つ型は、代入時に値がコピーされます。

- StringのようにCopyトレイトを持たない型は、所有権がムーブします。

構造体更新記法やデストラチャリングを使った際、String型のフィールドは所有権が移動します。

その結果、元のインスタンスの一部のフィールドが使えなくなり、「部分的にムーブされた (partially moved)」状態になります 。この状態のインスタンス全体を借用しようとすると、コンパイルエラーになります 。

```rust
// user2のnameとemailはuser3にムーブされる
let user3 = User {
    name: user2.name,
    email: user2.email,
    active: false,
    sign_in_count: 0,
};

// これ以降、user2のnameとemailにはアクセスできない
// println!("{}", user2.name); // コンパイルエラー！
// println!("{:?}", user2); // インスタンス全体へのアクセスもエラー！
```

# データへのアクセス
### ドット記法
インスタンスのフィールドには、ドット (.) を使ってアクセスします 。

```rust
println!("Email: {}", user1.email);
```

### デストラチャリング (分解束縛)
let束縛を使って、インスタンスのフィールドを個別の変数に分解できます 。..を使えば、一部のフィールドを無視することも可能です 。

```rust
let Point { x, y } = Point { x: 10, y: 20 };
println!("x: {}, y: {}", x, y);

let User { name, email, .. } = user1;
println!("Name: {}, Email: {}", name, email);
```

デストラチャリングも所有権のルールに従います。ムーブを避けたい場合はrefキーワードを使い、参照として束縛します 。

```rust
let User { ref name, .. } = user3; // nameはムーブせず、参照( &String )として借用
```

# 構造体のデバッグ表示
作成した構造体のインスタンスをprintln!で表示しようとすると、デフォルトではエラーになります 。

デバッグ目的で中身を確認するには、構造体の定義の前に`#[derive(Debug)]`という注釈を追加します 。

これにより、`{:?}`（一行表示）または`{:#?}`（整形表示）フォーマット指定子を使って、インスタンスの内容を出力できるようになります 。

```rust
// 一行で表示
println!("{:?}", user3);
// User { name: "Saburo Suzuki", email: "user3@example.com", sign_in_count: 1, active: true }

// 整形して表示
println!("{:#?}", user3);
// User {
//     name: "Saburo Suzuki",
//     email: "user3@example.com",
//     sign_in_count: 1,
//     active: true,
// }
```






