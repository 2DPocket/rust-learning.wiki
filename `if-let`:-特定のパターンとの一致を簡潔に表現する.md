これまでは、すべての可能性を網羅的に記述する必要がある`match`式について解説してきました。今回は、**特定のひとつのパターンにだけ関心がある**場合に、より簡潔に処理を記述できる`if let`構文と、関連する制御フローについて解説します。

# **`if let`: 特定のパターンとの一致を簡潔に表現する**

### **`match`式での冗長な記述**

`match`式は網羅的でなければならないため、「20歳の時だけ特別な処理をしたい」という場合でも、それ以外のケース（`_`）を記述する必要があります。

```rust
#[derive(Debug)]
struct Person {
    name: String,
    age: i32,
}

let person = Person { name: String::from("Taro"), age: 20 };

// ageが20の場合のみ処理したいが、網羅性のために`_`アームが必須
match person {
    Person { age: 20, name } => {
        println!("{}さんは20歳です!!", name);
    },
    _ => {
        // 何もしない
    }
}
```

### **`if let`による簡潔な記述**

このような「特定のパターンに一致した場合のみ処理を実行したい」というケースでは、`if let`が`match`式の糖衣構文（シンタックスシュガー）として機能し、コードを大幅に簡潔にします。

```rust
let person = Person { name: String::from("Taro"), age: 20 };

// `person`が`{ age: 20, .. }`のパターンに一致する場合のみブロック内を実行
if let Person { age: 20, ref name } = person {
    println!("{}さんは20歳です!!", name);
}
```

`if let`は、`else`や`else if let`と組み合わせて、より複雑な条件分岐を記述することも可能です。

# **パターンの種類: 反駁可能 vs 反駁不可能**

`if let`を理解する上で、パターンの2つの種類を知ることが重要です。

  * **反駁不可能（Irrefutable）**: 常にマッチが成功するパターン。`let x = 5;` の `x` などが該当します。
  * **反駁可能（Refutable）**: マッチが失敗する可能性があるパターン。`if let Some(x) = option_value` の `Some(x)` などが該当します。

`if let`は、マッチが失敗する可能性のある\*\*反駁可能（refutable）**なパターンを扱うための構文です。もし`if let`に常に成功する**反駁不可能（irrefutable）\*\*なパターンを記述すると、コンパイラは「この条件分岐は無意味です」という警告を出します。

# **`if let`の応用**

### **Let-Chains: `if let`と追加条件の組み合わせ**

Rust 1.65以降、`if let`によるパターンマッチングと、通常の`&&`による条件式を組み合わせることができるようになりました（Let-Chains）。

```rust
let person = Person { name: String::from("Taro"), age: 20 };

// パターンにマッチし、かつ追加条件(`name == "Taro"`)も満たす場合
if let Person { age, ref name } = person && age > 18 && name == "Taro" {
    println!("18歳以上のTaroさんです。");
}
```

### **`PartialEq`を実装しないenumの比較**

enumの各バリアントは、`PartialEq`トレイトを実装していなければ `==` 演算子で比較できません。このような場合でも、`if let`を使えば特定のバリアントであるかを安全にチェックできます。

```rust
enum Status {
    Ok,
    Ng,
}

let current_status = Status::Ok;

// `==` では比較できないが、`if let`ならパターンマッチで比較できる
if let Status::Ok = current_status {
    println!("Status is OK");
}
```

### **所有権と`ref`パターン**

`if let`も他のパターンマッチングと同様に、デフォルトでは所有権をムーブします。ムーブを避けたい場合は`ref`キーワードを使い、参照として束縛します。

```rust
#[derive(Debug)]
enum OperationResult {
    Succeed,
    Failed(String), // 失敗理由
}

let result = OperationResult::Failed(String::from("internal error"));

// `reason`は`&String`型となり、`result`の所有権はムーブされない
if let OperationResult::Failed(ref reason) = result {
    println!("Failed reason: {}", reason);
}

// `result`は所有権を保持しているため、後続の処理でも使用可能
println!("{:?}", result);
```

# **発展的な`let`パターン構文**

### **`let-else`: パターン一致時の変数束縛と発散**

Rust 1.65で安定化した`let-else`は、パターンが一致しなかった場合に処理を\*\*発散（diverge）\*\*させる構文です。`else`ブロックは、`return`, `break`, `continue`, `panic!` などで、現在のスコープから必ず抜けなければなりません。

これにより、`let-else`文以降のコードでは、パターンマッチによって束縛された変数が必ず初期化されていることをコンパイラが保証できます。

```rust
fn process_result(result: OperationResult) {
    // `result`が`Failed`でなければ`else`ブロックが実行され、関数からreturnする
    let OperationResult::Failed(ref reason) = result else {
        println!("Processing was successful.");
        return;
    };

    // この行以降、`reason`が有効な値を持つことが保証されている
    println!("Failed error code: {}", reason);
}
```

### **`while let`: パターンに一致し続ける間のループ**

`while let`は、パターンがマッチし続ける限りループを実行します。イテレータから値を取り出し続けるような処理で頻繁に利用されます。

```rust
let numbers = vec![1, 2, 3];
let mut iter_numbers = numbers.iter();

// `iter_numbers.next()`が`Some(num)`を返す間、ループを続ける
while let Some(num) = iter_numbers.next() {
    println!("{}", num);
}
```

**注意点**: `while let`はフィルタではありません。パターンに一度でも一致しなかった時点で、ループは即座に終了します。