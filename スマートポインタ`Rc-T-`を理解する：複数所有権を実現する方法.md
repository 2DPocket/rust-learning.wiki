# Rustのスマートポインタ`Rc<T>`を理解する：複数所有権を実現する方法

この記事では、Rustのスマートポインタの一つである`Rc<T>`について解説します。`Rc<T>`は "Reference Counter" の略で、**あるデータに対して複数の所有者を持たせる**ことを可能にします。

# はじめに：単一所有権のデータ構造

まず、基本的なリスト構造を考えてみましょう。各要素（ノード）が次の要素を一つだけ指し示す、線形的なデータ構造です。
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/24d37f03-8db0-4aa5-8d38-81a3bc68bb2b" />

このような構造は、自分自身の型をフィールドに持つ再帰的なデータ構造となります。Rustでは、このような構造体を定義する際に、サイズを確定させるために`Box<T>`スマートポインタを使用します。

```rust
// 各ノードを表す構造体
struct Node {
    id: u32,
    // 次のノードを`Box<T>`でヒープ領域に確保する
    next: Option<Box<Node>>,
}

fn main() {
    // [1] -> [2] -> [3]
    let node3 = Node { id: 3, next: None };
    let node2 = Node { id: 2, next: Some(Box::new(node3)) };
    let node1 = Node { id: 1, next: Some(Box::new(node2)) };
    
    println!("Node 1 created successfully.");
}
```

`Box<T>`はデータの所有権を一つに限定します。`node2`は`node3`の所有権を持ち、`node1`は`node2`の所有権を持つ、という形で所有権が連鎖します。このケースでは何の問題もありません。

# 問題点：`Box<T>`では表現できないデータ構造

次に、複数のノードが**単一の**ノードを指し示すような、少し複雑なデータ構造を考えてみましょう。例えば、ノード1とノード2の両方が、ノード3を指し示すケースです。

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/b0a28887-a53b-4733-ab78-ef338e25c0c4" />

この構造を先ほどの`Box<T>`を使って実装しようとすると、問題が発生します。

```rust
// struct Node { ... } は上記と同じ

fn main() {
    let node3 = Node { id: 3, next: None };

    // node2がnode3を指し示す。この時点でnode3の所有権は`Box::new`にムーブする。
    let node2 = Node { id: 2, next: Some(Box::new(node3)) };

    // node1もnode3を指し示そうとするが、node3はすでに所有権が移動しているためコンパイルエラーとなる。
    // let node1 = Node { id: 1, next: Some(Box::new(node3)) }; // <-- ERROR!
}
```

このコードは、以下のコンパイルエラーを引き起こします。

> **error[E0382]: use of moved value: `node3`**
> `node3`の値は、`node2`を作成する際に`Box::new(node3)`へ**ムーブ**されました。Rustの所有権システムでは、一度ムーブされた値は再利用できません。

このように、`Box<T>`が提供する**単一所有権**のルールでは、複数のデータから単一のデータを所有するような構造は表現できないのです。

# 解決策：スマートポインタ`Rc<T>`による複数所有権

この問題を解決するのが、スマートポインタ`Rc<T>`です。`Rc<T>`は、ヒープ上のデータへの参照を複数作成し、それらが有効である限りデータを解放しない仕組み（参照カウント）を提供します。

`Rc<T>`を使って先ほどのデータ構造を再実装してみましょう。

```rust
use std::rc::Rc;

// `next`フィールドを`Box<T>`から`Rc<T>`に変更
struct Node {
    id: u32,
    next: Option<Rc<Node>>,
}

fn main() {
    // ノード3を`Rc`でラップする。これで複数の所有者を持つ準備ができた。
    let shared_node3 = Rc::new(Node { id: 3, next: None });

    println!("Node 3 created. Initial strong count: {}", Rc::strong_count(&shared_node3));

    // `Rc::clone`を使い、shared_node3への参照を複製する。
    // この操作はディープコピーではなく、参照カウンタを1増やすだけなので非常に高速。
    let node2 = Node { id: 2, next: Some(Rc::clone(&shared_node3)) };
    println!("Node 2 points to Node 3. Strong count: {}", Rc::strong_count(&shared_node3));
    
    // 同様に、node1もshared_node3への参照を持つことができる。
    let node1 = Node { id: 1, next: Some(Rc::clone(&shared_node3)) };
    println!("Node 1 points to Node 3. Strong count: {}", Rc::strong_count(&shared_node3));
}
```

**実行結果:**

```
Node 3 created. Initial strong count: 1
Node 2 points to Node 3. Strong count: 2
Node 1 points to Node 3. Strong count: 3
```

`Rc::new`で`Rc<Node>`を作成した時点での参照カウント（strong count）は1です。`Rc::clone`を呼び出すたびにカウントがインクリメントされ、`node1`と`node2`が安全に`shared_node3`を共有（所有）できていることが分かります。

`Rc<T>`を保持する変数がスコープを抜けると参照カウントはデクリメントされ、**カウントが0になった時点でヒープ上のデータが自動的に解放**されます。

# `Rc<T>`の挙動と性質

### 1\. `Rc::clone`はデータの複製ではない

`Rc::clone`は、`Rc<T>`インスタンス自体を複製し、内部の参照カウンタを1つ増やすだけの軽量な処理です。ヒープ上のデータ（この例では`Node`）そのものを複製（ディープコピー）するわけではありません。

実際に、各`Rc`インスタンスが同じデータを指していることをポインタアドレスで確認してみましょう。

```rust
use std::rc::Rc;

let rc_original = Rc::new("Hello, Rust".to_string());
let rc_clone_1 = Rc::clone(&rc_original);
let rc_clone_2 = Rc::clone(&rc_original);

// `Rc::as_ptr`は、`Rc`が管理するデータへのポインタを返す
println!("Original Pointer: {:p}", Rc::as_ptr(&rc_original));
println!("Clone 1 Pointer:  {:p}", Rc::as_ptr(&rc_clone_1));
println!("Clone 2 Pointer:  {:p}", Rc::as_ptr(&rc_clone_2));
```

**実行結果例:**

```
Original Pointer: 0x16f0b8de0
Clone 1 Pointer:  0x16f0b8de0
Clone 2 Pointer:  0x16f0b8de0
```

すべてが同じアドレスを指しており、単一のデータインスタンスを共有していることが明確にわかります。

### 2\. Deref型強制により`Rc<T>`を`T`のように扱える

`Rc<Node>`型の変数`shared_node3`に対して、`shared_node3.id`のように`Node`のフィールドに直接アクセスできました。これはRustの\*\*Deref型強制（Deref Coercion）\*\*という機能によるものです。

`Rc<T>`は`Deref`トレイトを実装しており、`&Rc<T>`型の値が必要な場面で自動的に`&T`型へと変換されます。これにより、スマートポインタを透過的に扱うことができます。

```rust
// `print_node_id`関数は`&Node`を要求する
fn print_node_id(node: &Node) {
    println!("Node ID: {}", node.id);
}

// `&Rc<Node>`型の`&shared_node3`を渡せる
print_node_id(&shared_node3); // 自動的に`&Node`に変換される
```

### 3\. なぜ通常の参照（`&T`）ではダメなのか？

「`Rc<T>`を使わずに、通常の参照（`&T`）で共有すればよいのでは？」という疑問が浮かぶかもしれません。しかし、それは**ライフタイム**の問題を引き起こします。

```rust
// このコードはコンパイルエラーになります
struct Node<'a> {
    id: u32,
    next: Option<&'a Node<'a>>,
}

fn main() {
    let node3 = Node { id: 3, next: None };
    // ここでnode3への参照を渡すが、node1, node2がnode3より長く生存することを保証できない
    let node2 = Node { id: 2, next: Some(&node3) };
    let node1 = Node { id: 1, next: Some(&node3) };
}
```

この場合、`Node`のインスタンス（`node1`, `node2`, `node3`）はすべて`main`関数のスタック上に確保されます。`node1`や`node2`が、自身が参照している`node3`よりも先に破棄される保証はなく、ダングリングポインタ（無効なメモリ領域を指すポインタ）が発生する危険があります。Rustのボローチェッカーは、このような危険なコードをコンパイルエラーとして未然に防ぎます。

`Rc<T>`は、データをスタックではなく**ヒープ**に配置し、参照カウントによって全ての所有者がいなくなるまでデータの生存を保証するため、この問題を解決できるのです。

### 4\. `Rc<T>`は不変参照

`Rc<T>`は、データへの**不変な**参照のみを提供します。つまり、`Rc<T>`を通じてデータを変更することはできません。

これは、Rustの基本的な貸借ルール（**「複数の不変参照」または「一つの可変参照」のどちらか一方しか存在できない**）に基づいています。`Rc<T>`は複数の所有者（参照）を持つことを許容するため、必然的にそれらの参照はすべて不変でなければなりません。もし可変参照を許してしまうと、複数の場所から同時にデータが変更される可能性が生まれ、データ競合を引き起こすためです。

> **補足:** データを変更する必要がある場合は、`RefCell<T>`などの内部可変性パターンを`Rc<T>`と組み合わせて使用します（例: `Rc<RefCell<T>>`）。

# まとめ

  * `Box<T>`は**単一所有権**を提供し、コンパイル時に所有権がチェックされる。
  * `Rc<T>`は**複数所有権**を提供し、実行時に参照カウントでメモリを管理する。
  * `Rc::clone`は参照カウンタを増やすだけの軽量な操作。
  * `Rc<T>`は`Deref`型強制により、ラップしているデータのように振る舞う。
  * `Rc<T>`は共有されるデータが**不変**であることを保証する。

`Rc<T>`は、グラフデータ構造や、GUIアプリケーションのウィジェットツリーなど、一つのデータを複数のコンポーネントが共有するような場面で非常に強力なツールとなります。