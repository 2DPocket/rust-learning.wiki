# **Rustの`Option`と所有権：`match`と`take`を使いこなす**

Rustで`Option`型を扱う際、所有権のルールは特に重要な概念です。このドキュメントでは、`match`式や構造体のメソッド内で`Option`を扱う際の所有権の挙動と、それを制御するためのテクニックについて解説します。

-----

# **1. `match`式における所有権の移動と借用による回避**

`Option<T>`に対して`match`式を使用すると、`T`が`Copy`トレイトを実装していない型（例: `String`）の場合、`Some`の中から取り出された値の所有権が`match`アーム内の変数に移動します。

### **問題点：所有権の移動によるエラー**

以下のコードでは、最初の`match`式で変数`x`内の`String`の所有権が`s`に移動します。そのため、`x`は部分的にムーブされた状態となり、2回目の`match`式で`x`を使おうとするとコンパイルエラーが発生します。

```rust
let x = Some(String::from("value"));

// 1回目のmatch: x内のStringの所有権がsに移動する
match x {
    None => (),
    Some(s) => println!("{}", s), // ここで所有権が移動
}
// ここ以降、xはSomeの中身を持たない状態になる

// 2回目のmatch: ムーブ後の値を使おうとするためコンパイルエラー
// error[E0382]: use of moved value: `x`
match x { //
    None => (),
    Some(s) => println!("{}", s),
}
```

> **エラーの理由:** `String`型は`Copy`トレイトを実装していません。そのため、`Some(s)`のパターンにマッチした際に値がコピーされるのではなく、所有権が`s`に**ムーブ**されます。

### **解決策：参照でパターンマッチングする**

所有権を移動させずに`Option`の中身を参照したい場合は、`match`の対象を値そのものではなく、その**参照**にします。`&x`を`match`させることで、`Some`アームで束縛される`s`の型は`&String`となり、所有権は移動しません。

```rust
let x = Some(String::from("value"));

// xへの参照 (&x) をmatchの対象にする
match &x {
    None => (),
    // sの型は `&String` になるため、所有権は移動しない
    Some(s) => println!("{}", s),
}

// 所有権は移動していないので、問題なく2回目も実行できる
match &x {
    None => (),
    Some(s) => println!("{}", s),
}
```

-----

# **2. 構造体メソッド内での`Option`型メンバーの扱い**

構造体のメソッド内で`Option`型のメンバーを扱う際も、メソッドの`self`が参照か値かによって所有権の扱いが変わります。

### **問題点：共有参照(`&self`)メソッド内での所有権移動エラー**

`&self` (共有参照) を受け取るメソッド内では、構造体メンバーの所有権をムーブすることはできません。 以下のコードのように、`self.os`を直接`match`させようとすると、`os`メンバーの所有権を奪おうとするため、コンパイルエラーとなります。

```rust
struct MyStr {
    os: Option<String>,
}

impl MyStr {
    pub fn mtd1(&self) {
        // エラー: 共有参照 `&self` の後ろにある `self.os` から所有権をムーブできない
        // cannot move out of `self.os` which is behind a shared reference
        match self.os {
            None => (),
            Some(s) => println!("{}", s),
        }
    }
}
```

> **エラーの理由:** `&self`は不変の借用であり、借用しているデータの所有権を外部に移動させることはRustのルールで禁止されています。

### **解決策1：参照でパターンマッチングする**

この場合も、メンバーへの参照 (`&self.os`) を`match`の対象にすることで、所有権を移動させずに中身を参照できます。

```rust
struct MyStr {
    os: Option<String>,
}

impl MyStr {
    pub fn mtd1(&self) {
        // &self.os を使うことで所有権の移動を回避
        match &self.os {
            None => (),
            Some(s) => println!("{}", s), // sの型は &String
        }
    }
}
```

### **解決策2：所有権をムーブする(`self`)メソッド**

もしメソッドがインスタンスの所有権を消費しても良い場合、引数を`self`にすることで、メンバーの所有権を自由にムーブできます。

```rust
struct MyStr {
    os: Option<String>,
}

impl MyStr {
    // selfで所有権を受け取る
    pub fn mtd1(self) {
        // 所有権ごとムーブするため、参照にする必要はない
        match self.os {
            None => (),
            Some(s) => println!("{}", s),
        }
    }
}
```

-----

# **3. `take()`メソッドによる所有権の安全な取得**

メソッド内で`Option`メンバーの値の所有権を取得したいが、構造体自体の所有権はムーブしたくない場合があります。このようなシナリオで`Option::take()`メソッドが役立ちます。

`take()`は、`Option`から値を取り出し、元の`Option`変数を`None`に置き換えます。これにより、値の所有権を安全にムーブできます。

```rust
let mut x = Some(2);
let y = x.take(); // xから値を取り出しyにムーブする

assert_eq!(x, None);     // xはNoneになる
assert_eq!(y, Some(2));  // yは元の値を持つ

let mut x: Option<u32> = None;
let y = x.take();

assert_eq!(x, None);
assert_eq!(y, None);
```

### **応用：`&mut self`メソッド内でメンバーの所有権を取得する**

`take()`は元の`Option`を書き換えるため、可変の参照 (`&mut`) が必要です。`&mut self`を受け取るメソッド内で`self.os.take()`を呼び出すことで、メンバー`os`の所有権をメソッド内に移動させつつ、構造体自体は有効な状態（`os`が`None`になった状態）に保つことができます。

```rust
struct MyStr {
    os: Option<String>,
}

impl MyStr {
    // self.osをNoneに更新するため、&mut self が必要
    pub fn mtd1(&mut self) {
        // take()で値の所有権を取得する
        // 呼び出し後、self.osはNoneになる
        match self.os.take() {
            None => (),
            Some(s) => println!("{}", s),
        }
    }
}
```