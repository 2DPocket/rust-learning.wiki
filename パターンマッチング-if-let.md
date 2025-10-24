# パターンマッチング if-let

これまで`match`式によるパターンマッチングの説明をしてきました。
今回は`if let`によるパターンマッチングの説明です。

### 「XXである時」のみのパターンマッチング

`match`式のパターンマッチングは「`match`は型安全の為、網羅的でなければなりません」と説明しました。なので、「年齢が20の時に処理する」という特定のケースだけに関心がある場合でも、網羅的な実装（`_ => {}`など）が必要になります。

```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: i32,
}

let person = Person { name: String::from("Taro"), age: 20 };

// 年齢が20歳の時の処理
match person {
    // 年齢20歳の場合の処理
    Person { age: 20, ref name } => { // ※所有権のため ref を追加
        println!("{}さんは20歳です!!", name);
    },
    // 年齢20歳以外の場合の処理 (必須)
    _ => {}
}
```

このような「特定のパターンにマッチした時だけ」処理をしたい場合、`if let`パターンマッチング機能を使うと簡潔に書けます。

```rust
// person を参照で渡す（所有権の移動を防ぐため）
let person_ref = &person;

// 年齢20歳の場合の処理
if let Person { age: 20, name } = person_ref {
    println!("{}さんは20歳です!!", name);
}
// 20歳以外の場合は何もせず、_ => {} に相当する処理が不要
```

-----

### if-letの構文

パターン記法は、`match`式と同じです。
パターンにマッチングした場合に`{}`ブロック内の処理が実行されます。また、タプルや構造体の場合は分配（デストラクチャリング）処理がされ、その値が処理ブロック内で使用できます。

`if let` の構文です。

```rust
if let パターン = 式 {
    // マッチした時の処理
} else if let パターン = 式 {
    // 別のパターンにマッチした時の処理
} else {
    // どのパターンにもマッチしなかった時の処理
}
```

`else`ブロックでは、`if let`で分配された値（変数）はスコープ外になるため使用できません。

```rust
if let Person { age: 20, name } = &person {
    println!("{}さんは20歳です!!", name);
} else {
    // name はこのスコープに存在しないため、エラーになる
    // println!("{}さんは20歳以外です。", name);
}
```

`else`節でも`name`を使用したい場合は、`else if let`を使うか、`match`式を使う必要があります。
ただし、以下のような`else if let`はワーニング（警告）になります。

```rust
if let Person { age: 20, name } = &person {
    println!("{}さんは20歳です!", name);
} else if let Person { age, name } = &person {
    // このパターンは常にマッチしてしまう
    println!("{}さんは{}歳です!", name, age);
}
```

```text
warning: irrefutable `if let` pattern
  --> src/main.rs:14:13
   |
14 | } else if let Person { age, name } = &person {
   |             ^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: this pattern will always match, so the `if let` is useless
   = help: consider replacing the `if let` with a `let`
```

この理由は、`Person { age, name }` というパターンが**反駁不可能（irrefutable）だからです。
`&person`が`&Person`型である限り、このパターンは常にマッチ**し、`age`と`name`に変数をバインドします。失敗する可能性がないため、`if`条件として使うのは無意味である、とコンパイラが教えてくれています。

パターンは以下の2つに分類されます。

  * **irrefutable (反駁不可能)**: `let x = 5;` の `x` のように、常にマッチするパターン。
  * **refutable (反駁可能)**: `if let Some(x) = option;` の `Some(x)` のように、マッチしない可能性がある（`None`かもしれない）パターン。

`if let` や `match` のアームには反駁可能なパターンを使います。

-----

### ifガードも使えます

`if let` に `if` ガードを組み合わせて、より複雑な条件を指定できます。
**(注: `if let` と `if` ガードの組み合わせは現在の安定版Rustで問題なく使用できます)**

構文の順序は `if let PATTERN = EXPRESSION if GUARD` です。

```rust
let person = Person { name: String::from("Taro"), age: 20 };

// 20歳以上、という条件でマッチ
if let Person { age, name } = &person if *age >= 20 {
    println!("{}さんは{}歳で、20歳以上です。", name, age);
}
```

-----

### PartialEqを実装していないenumはパターンマッチングを使う

`PartialEq`トレイトを実装していない`enum`は `==` 演算子で比較できません。
この場合に`if let`が非常に役立ちます。

```rust
enum Result {
    Ok,
    NG
}

let result = Result::Ok;

// Result は PartialEq を実装していない為、エラーになる。
// if result == Result::Ok {
//     println!("OK");
// }

// その代わりに if let を使う
if let Result::Ok = result {
    println!("OK");
}
```

-----

### if-letは所有権の移動が発生します

`if let` もパターンマッチングであり、`Copy`トレイトを持たない値をバインドすると所有権の移動が発生します。

```rust
#[derive(Debug)]
enum Result {
    Succeed,
    Failed(String), // 失敗理由
}

let result = Result::Failed(String::from("internal error"));

if let Result::Failed(reason) = result {
    println!("Failed reason: {}", reason);
    // ここで result の中の String が reason にムーブされた
};

// エラーになる: value partially moved
// println!("{:?}", result);
```

これを回避するには、`ref`パターンによる参照分配を使います。

```rust
let result = Result::Failed(String::from("internal error"));

// ref で参照分配にする (reason の型は &String になる)
if let Result::Failed(ref reason) = result {
    println!("Failed reason: {}", reason);
};

// OK! result の所有権は移動していない
println!("{:?}", result);
```

-----

### let-else

Rust 1.65から `let-else` が安定化されました。
これもパターンマッチングを使いますが、`if let`とは逆の働きをします。

`let`パターンが**マッチしなかった場合**に`else`ブロックを実行します。
マッチした場合は、`let`で変数がバインドされ、そのまま後続の処理が実行されます。

重要なルールとして、`else`ブロックは\*\*発散（diverge）\*\*する必要があります（つまり、`return`, `break`, `continue`, `panic!`などで、その場から処理を抜ける必要があります）。なぜなら、マッチしなかった場合、変数がバインドされないため、後続の処理を実行できないからです。

```rust
// let-else の構文
let パターン = 式 else {
    // マッチしなかった時の処理 (return, break など)
};
// マッチした場合は、ここでバインドされた変数が使える
```

```rust
enum Result {
    Succeed,
    Failed(i32), // エラーコード
}

fn process_result(result: Result) {
    let Result::Failed(reason) = result else {
        // マッチしなかった (Succeed だった) 場合はここでリターン
        return;
    };

    // マッチした場合 (Failed だった) のみ、ここが実行される
    println!("Failed error code: {}", reason);
}

process_result(Result::Failed(100)); // "Failed error code: 100"
process_result(Result::Succeed); // 何も出力せずリターン
```

#### let-else も所有権の移動が発生する

`let-else`も同様に所有権が移動します。

```rust
#[derive(Debug)]
enum Result {
    Succeed,
    Failed(String), // 失敗理由
}

let result = Result::Failed(String::from("internal error"));

let Result::Failed(reason) = result else {
    return;
};
// ここで result の String が reason にムーブされた

println!("Failed reason: {}", reason);
// エラーになる: value partially moved
// println!("{:?}", result);
```

これも`ref`パターンで回避できます。

```rust
// ref で参照分配にする
let Result::Failed(ref reason) = result else {
    return;
};
println!("Failed reason: {}", reason);
// OK!
println!("{:?}", result);
```

-----

### while let

`while let`は、パターンマッチングを使って繰り返し処理を行います。
パターンが**マッチし続ける限り**ループを実行します。

イテレータから値が取り出せる間（`Some(value)`である間）だけループし、`None`になったら終了する、という使い方が最も一般的です。

```rust
let numbers = vec![1, 2, 3];
let mut iter_numbers = numbers.iter();

// iter_numbers.next() が Some(num) を返し続ける間ループする
while let Some(num) = iter_numbers.next() {
    println!("{}", num);
}
// .next() が None を返した時点でループ終了
```

#### while-letはフィルターではない

`while let`は「条件に一致するものだけ処理する」フィルター機能ではありません。
パターンに**一致しなかった時点でループが終了**します。

下記サンプルでは、イテレータの最初の値`Some(&1)`がパターン`Some(num @ 3)`（numが3の場合）にマッチしないため、ループは一度も実行されずに終了します。

```rust
let numbers = vec![1, 2, 3];
let mut iter_numbers = numbers.iter();

// 先頭の値は &1。パターン Some(num @ 3) にはマッチしない
while let Some(num @ 3) = iter_numbers.next() {
    // この中は一度も実行されない
    println!("{}", num);
}
```