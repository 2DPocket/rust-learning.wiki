# Rustのトレイトを理解する（基本編）

### トレイトとは

トレイト（Trait）とは、特定の型が共通して持つべき振る舞い（メソッドのシグネチャ）を定義するための仕組みです。これは、他の言語における「インターフェース」の概念に似ています。

構造体や列挙型に固有のデータやメソッドを実装し、それらが共有すべき抽象的な振る舞いをトレイトに定義することで、コードの再利用性と柔軟性を高めることができます。

### トレイトの定義と実装

トレイトの利用は、「定義」と「実装」の2つのステップに分かれます。

**1. トレイトの定義**
まず、`trait`キーワードを使って、メソッドのシグネチャ（名前、引数、戻り値の型）を定義します。

メソッドの第一引数には、通常 `&self` を指定します。これはメソッドのレシーバ（呼び出し元のインスタンス）を不変の参照で借用することを意味し、メソッド呼び出しによって所有権が移動するのを防ぎます。所有権を意図的に移動させたい場合は `self` を、インスタンスを可変で借用したい場合は `&mut self` を使用します。

```rust
trait Greet {
    // &self をレシーバとし、所有権を移動させない
    fn say_hello(&self);
}
```

**2. 構造体へのトレイトの実装**
次に、`impl トレイト名 for 型名` という構文で、特定の型（ここでは`Person`構造体）に対してトレイトが要求するメソッドの具体的な処理を実装します。

```rust
// 対象となる構造体
struct Person {
    name: String,
}

// Person構造体に対してGreetトレイトを実装
impl Greet for Person {
    fn say_hello(&self) {
        println!("こんにちは。私は{}です。", self.name);
    }
}

fn main() {
    let person = Person {
        name: String::from("太郎"),
    };
    
    // 実装したトレイトのメソッドを呼び出し
    person.say_hello();
}
```

**参照型へのトレイト実装**
型そのものではなく、その型の参照 (`&Person`) に対してトレイトを実装することも可能です。この場合、`impl`ブロック内のメソッドシグネチャで `self` と書いたものが、自動的に `&Person` 型として解釈されるため、メソッドレシーバは実質的に `&&Person` となります。一部のライブラリでは、このような参照型への実装が求められることがあります。

```rust
# struct Person { name: String }
# trait Greet { fn say_hello(&self); }
// &Personに対してトレイトを実装
impl Greet for &Person {
    // このメソッドのレシーバ`self`の型は `&Person` になる
    fn say_hello(&self) { 
        println!("こんにちは。私は{}です。", self.name);
    }
}
```

### デフォルト実装

トレイトのメソッドには、あらかじめデフォルトの処理を実装しておくことができます。これにより、トレイトを実装する型は、すべてのメソッドを実装する必要がなくなり、必要なものだけをオーバーライド（上書き）すればよくなります。

```rust
struct Person {
    name: String,
}

trait Greet {
    // デフォルト実装を持つメソッド
    fn say_hello(&self, partner: &str) {
        println!("こんにちは、{}さん。", partner);
    }
    
    // デフォルト実装のないメソッド（実装が必須）
    fn say_my_name(&self);
}

// Person に Greet を実装
impl Greet for Person {
    // say_my_name はデフォルト実装がないので、実装が必須
    fn say_my_name(&self) {
        println!("私の名前は{}です。", self.name);
    }
    
    // say_helloはデフォルト実装があるが、ここでオーバーライドも可能
    // fn say_hello(&self, partner: &str) {
    //     println!("やあ、{}！", partner);
    // }
}

fn main() {
    let p = Person { name: "太郎".to_string() };
    
    // デフォルト実装されたメソッドを呼び出し
    p.say_hello("花子");
    
    // Person側で実装されたメソッドを呼び出し
    p.say_my_name();
}
```

-----

# トレイトの応用

### `impl Trait`構文：引数と戻り値での利用

関数の引数や戻り値の型として、具体的な型名の代わりに `impl トレイト名` という構文を使用できます。これは**静的ディスパッチ**として機能し、そのトレイトを実装しているあらゆる型を受け入れたり、返したりできる柔軟な関数を定義できます。

**引数での利用 (`impl Trait`)**
`impl Greet` を引数に取ることで、`Greet`トレイトを実装した`Japanese`型と`American`型の両方のインスタンスを同じ関数に渡すことができます。

```rust
// 構造体の定義
struct Japanese { name: String }
struct American { name: String }

// トレイトの定義
trait Greet {
    fn say_hello(&self, partner: &str);
    fn say_my_name(&self);
}

// 各構造体へのトレイト実装
impl Greet for Japanese {
    fn say_hello(&self, partner: &str) { println!("こんにちは、{}さん。", partner); }
    fn say_my_name(&self) { println!("私の名前は{}です。", self.name); }
}
impl Greet for American {
    fn say_hello(&self, partner: &str) { println!("Hello, {}.", partner); }
    fn say_my_name(&self) { println!("My name is {}.", self.name); }
}

// 引数pは、Greetトレイトを実装した任意の型への参照を受け取る
fn communicate(p: &impl Greet, partner: &str) {
    p.say_hello(partner);
    p.say_my_name();
}

fn main() {
    let j = Japanese { name: "太郎".to_string() };
    let a = American { name: "Michael".to_string() };

    communicate(&j, "花子");
    communicate(&a, "Emma");
}
```

複数のトレイトを実装していることを要求するには、`+` を使って `p: &(impl Greet + Display)` のように記述します。

**戻り値での利用 (`impl Trait`)**
戻り値に `impl Greet` を指定すると、「`Greet`トレイトを実装した何らかの型を返す」ことを示せます。ただし、静的ディスパッチの制約により、**関数内のすべてのリターンパスは、同じ具体的な型を返さなければなりません。**

以下のコードは、`Japanese` と `American` という異なる具体的な型を返そうとしているため、コンパイルエラーになります。

```rust
// エラーになるコード例
enum Country { Japan, America }
// ... (構造体とトレイト実装は上記と同じ)

fn new_person(country: Country, name: String) -> impl Greet {
    match country {
        Country::Japan => Japanese { name }, // 戻り値の具体的な型がここで Japanese に確定
        // Country::America => American { name }, // エラー: Japanese と型が違うため返せない
    }
}
```

この問題を解決し、実行時に型が決まるような振る舞いを実現するには、**動的ディスパッチ** (`dyn Trait`) と `Box` を使います。

```rust
# enum Country { Japan, America }
# struct Japanese { name: String }
# struct American { name: String }
# trait Greet {}
# impl Greet for Japanese {}
# impl Greet for American {}
// 戻り値をBox<dyn Greet>に変更
fn new_person_dynamic(country: Country, name: String) -> Box<dyn Greet> {
    match country {
        Country::Japan => Box::new(Japanese { name }),
        Country::America => Box::new(American { name }), // OK: どちらも Box<dyn Greet> 型として扱われる
    }
}
```

### ジェネリック型とトレイト

ジェネリックな構造体に対してもトレイトを実装できます。

**特定の具象型に対して実装**
`MyValue<i32>` のように型パラメータを具体的な型に指定して実装すると、その型の場合にのみトレイトメソッドが有効になります。

```rust
trait MyTrait { fn print_value(&self); }
struct MyValue<T> { value: T }

// MyValue<i32> に限定して MyTrait を実装
impl MyTrait for MyValue<i32> {
    fn print_value(&self) {
        println!("{}", self.value);
    }
}

fn main() {
    let v_i32 = MyValue { value: 42 };
    v_i32.print_value(); // OK

    let v_i64: MyValue<i64> = MyValue { value: 42 };
    // v_i64.print_value(); // エラー: MyValue<i64> には MyTrait は実装されていない
}
```

**ジェネリックなまま実装**
`impl<T> MyTrait for MyValue<T>` のようにジェネリックに実装することも可能です。ただし、この場合、`T` がどのような型か不明なため、`T` が特定の振る舞い（例えば表示可能である `Display` トレイト）を持つことを保証する「トレイト境界」が必要になることがよくあります。

```rust
use std::fmt::Display;

trait MyTrait { fn print_value(&self); }
struct MyValue<T> { value: T }

// T が Display トレイトを実装している場合に限定して実装
impl<T: Display> MyTrait for MyValue<T> {
    fn print_value(&self) {
        println!("{}", self.value); // OK: T は Display できることが保証されている
    }
}
```

### メソッド名の重複と解決方法

構造体自身のメソッド（固有メソッド）と、実装した複数のトレイトのメソッド名が重複することがあります。

```rust
trait Knife  { fn attack(&self) { println!("刺す！"); } }
trait Sword  { fn attack(&self) { println!("斬りつける！"); } }
struct Fighter;

// Fighter の固有メソッド
impl Fighter {
    fn attack(&self) { println!("パンチ！"); }
}

// Fighter にトレイトを実装（デフォルト実装を使用）
impl Knife for Fighter {}
impl Sword for Fighter {}
```

**呼び出しの優先順位**
この状態で `fighter.attack()` を呼び出すと、**構造体の固有メソッドが常に優先されます。**

```rust
# trait Knife  { fn attack(&self) { println!("刺す！"); } }
# trait Sword  { fn attack(&self) { println!("斬りつける！"); } }
# struct Fighter;
# impl Fighter { fn attack(&self) { println!("パンチ！"); } }
# impl Knife for Fighter {}
# impl Sword for Fighter {}
let fighter = Fighter;
fighter.attack(); // => "パンチ！"
```

もし固有メソッドが実装されていなければ、`Knife`と`Sword`のどちらを呼ぶべきか曖昧なため、コンパイルエラーになります。

**トレイトメソッドの明示的な呼び出し**
トレイトのメソッドを明示的に呼び出すには、**完全修飾構文（Fully Qualified Syntax）** を使用します。

```rust
# trait Knife  { fn attack(&self) { println!("刺す！"); } }
# trait Sword  { fn attack(&self) { println!("斬りつける！"); } }
# struct Fighter;
# impl Fighter { fn attack(&self) { println!("パンチ！"); } }
# impl Knife for Fighter {}
# impl Sword for Fighter {}
let fighter = Fighter;
Knife::attack(&fighter);  // => "刺す！"
Sword::attack(&fighter);  // => "斬りつける！"
```

### 関連関数（Associated Functions）

トレイトは、`&self` を取らない関数、すなわちインスタンスに紐付かない関数（**関連関数**）も定義できます。これは他の言語の静的メソッドに似ています。

メソッド名が重複した場合と同様に、呼び出しには完全修飾構文が必要になることがあります。特に、複数のトレイトや構造体自身が同じ名前の関連関数を持つ場合、`<型 as トレイト>::関数()` という構文で呼び出し先を明示的に指定します。

```rust
trait Weapon {
    fn kind() -> &'static str;
}
impl Weapon for Knife {
    fn kind() -> &'static str { "ナイフ" }
}
impl Weapon for Sword {
    fn kind() -> &'static str { "剣" }
}
struct Fighter;
impl Knife for Fighter {}
impl Sword for Fighter {}


fn main() {
    // Fighterが実装しているKnifeトレイトのkind関数を呼び出す
    println!("武器種: {}", <Fighter as Knife>::kind()); // => "武器種: ナイフ"
    
    // Fighterが実装しているSwordトレイトのkind関数を呼び出す
    println!("武器種: {}", <Fighter as Sword>::kind()); // => "武器種: 剣"
}
```