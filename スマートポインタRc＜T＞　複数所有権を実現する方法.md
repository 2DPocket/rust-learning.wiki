# スマートポインタ: `Rc<T>`
`Box<T>` を使うと、あるデータに対して単一の「所有者」を持つデータ構造を定義できました。

例として、各要素が次の要素への**単一の**所有権を持つ「チェーン」を `Box<T>` で作成します。
<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/24d37f03-8db0-4aa5-8d38-81a3bc68bb2b" />

```rust
// 各要素は、1つの要素からしかチェーンされないデータ構造
// (1 -> 2 -> 3)

// 自信と同じ型を持つフィールドは Box で定義
struct ChainData {
    id: u32,
    next: Option<Box<ChainData>>,
}

fn main() {
    // No3
    let chain3 = ChainData {
        id: 3,
        next: None,
    };

    // No2 (chain3 の所有権を Box で取得)
    let chain2 = ChainData {
        id: 2,
        next: Some(Box::new(chain3)),
    };

    // No1 (chain2 の所有権を Box で取得)
    let chain1 = ChainData {
        id: 1,
        next: Some(Box::new(chain2)),
    };
    
    // このコードは問題なく動作する
}
```

-----

### 複数の所有者が必要なケース

では、`Box<T>` (単一所有権) のまま、下図のように「要素 3」が「要素 1」と「要素 2」の両方から参照 (所有) されるデータ構造は作れるでしょうか？

<img width="50%" height="50%" alt="image" src="https://github.com/user-attachments/assets/b0a28887-a53b-4733-ab78-ef338e25c0c4" />

```rust
// コンパイルエラーになる例
fn main() {
    // No3
    let chain3 = ChainData {
        id: 3,
        next: None,
    };

    // No2 (chain3 の所有権を Box::new でムーブ)
    let chain2 = ChainData {
        id: 2,
        next: Some(Box::new(chain3)),
    };
    
    // chain3 は ↑ で No2 にムーブされたため、所有権が無くエラー
    // error[E0382]: use of moved value: `chain3`
    let chain1 = ChainData {
        id: 1,
        next: Some(Box::new(chain3)), // エラーになる
    };
}
```

`Box<T>` は所有権をムーブさせるため、`chain3` の所有権は `chain2` の作成時に移ってしまいます。`chain1` が `chain3` を使おうとしても、`chain3` はすでにムーブ済みであり、コンパイルエラーとなります。

-----

### 解決策: `Rc<T>` (参照カウント)

この問題を解決するのが、スマートポインタの `Rc<T>` です。

`Rc` は **"Reference Counter" (参照カウンタ)** の略で、あるデータに対して\*\*「共有所有権 (Shared Ownership)」\*\* を実現します。

`Box<T>` が単一の所有者しか許さないのに対し、`Rc<T>` は複数の "所有者" が存在することを許可します。`Rc<T>` は、ヒープに置かれたデータを、現在いくつの `Rc` ポインタが参照しているかを追跡 (カウント) します。

  * `Rc::new(data)`: データをヒープに確保し、`Rc` ポインタを作ります (カウント = 1)。
  * `Rc::clone(rc_ptr)`: `Rc` ポインタを**複製**します (カウントを +1)。
  * `Rc` ポインタがスコープを抜ける (ドロップする): カウントを -1 します。
  * **カウントが 0 になった時:** 誰も所有者がいなくなったと判断し、ヒープ上のデータを自動的に解放 (ドロップ) します。

`Rc<T>` を使って構造体を書き換えます。

```rust
use std::rc::Rc; // Rc をインポート

// Box<T> の代わりに Rc<T> を使う
struct ChainData {
    id: u32,
    next: Option<Rc<ChainData>>, // Rcで管理
}

fn main() {
    // No3
    let chain3 = ChainData {
        id: 3,
        next: None,
    };
    
    // --- Rc でデータをラップ ---
    // chain3 の所有権を Rc::new にムーブし、ヒープに配置する
    // chain3_rc が最初の所有者 (カウント = 1)
    let chain3_rc = Rc::new(chain3);

    // No2
    let chain2 = ChainData {
        id: 2,
        // Rc::clone でポインタを複製。chain3 のカウント = 2 になる
        next: Some(Rc::clone(&chain3_rc)),
    };

    // No1
    let chain1 = ChainData {
        id: 1,
        // 再度 Rc::clone でポインタを複製。chain3 のカウント = 3 になる
        next: Some(Rc::clone(&chain3_rc)),
    };
    
    // これで問題なくコンパイルできる！
}
```

`Rc::clone()` は `chain3` のデータ (`ChainData` 型) 自体をコピー (ディープクローン) するのではなく、`Rc` というポインタだけを複製し、参照カウントを1増やすだけの『軽量な』操作です。

#### インスタンスが1つであることの検証

`Rc::clone` で作成した `chain1` と `chain2` が、本当に同じ `chain3` のデータを指しているか、ポインタアドレスを比較して確認します。

```rust
use std::rc::Rc;

// (ChainData の定義は上記と同じ)

fn main() {
    let chain3 = ChainData { id: 3, next: None };
    let chain3_rc = Rc::new(chain3);
    
    let chain3_rc_clone_1 = Rc::clone(&chain3_rc);
    let chain3_rc_clone_2 = Rc::clone(&chain3_rc);

    // Rc::as_ptr() は、Rc が管理するヒープ上のデータのアドレスを返す
    println!("--- ヒープ上のデータのアドレス (すべて同じはず) ---");
    println!("chain3_rc (オリジナル) : {:p}", Rc::as_ptr(&chain3_rc));
    println!("chain3_rc_clone_1 (クローン1): {:p}", Rc::as_ptr(&chain3_rc_clone_1));
    println!("chain3_rc_clone_2 (クローン2): {:p}", Rc::as_ptr(&chain3_rc_clone_2));
}
```

**実行結果 (例):**

```text
--- ヒープ上のデータのアドレス (すべて同じはず) ---
chain3_rc (オリジナル) : 0x14a7c6f00
chain3_rc_clone_1 (クローン1): 0x14a7c6f00
chain3_rc_clone_2 (クローン2): 0x14a7c6f00
```

`Rc::clone` で作られたポインタは、すべて同じヒープアドレスを指していることがわかります。

-----

### `Rc<T>` 型なのに `T` のように振る舞う理由

`chain3_rc` の型は `Rc<ChainData>` ですが、`ChainData` 型のようにフィールドにアクセスできます。

```rust
// チェーンデータのIDを表示
fn print_chain_data_id(chain_data: &ChainData) {
    println!("id: {}", chain_data.id);
}

// ...
println!("ID: {}", chain3_rc.id); // .id で直接アクセスできる
print_chain_data_id(&chain3_rc);  // &ChainData 型として借用できる
```

これは、`Rc<T>` が `Deref` (デリファレンス) トレイトを実装しているためです。Rust は `rc.id` のようなアクセスがあると、`rc` を自動的に参照外し (`*rc`) して `(*rc).id` のように解釈してくれます。`&chain3_rc` も `&ChainData` 型に暗黙的に変換 (Deref 型強制) されます。

-----

### 「参照 (`&`)」ではダメなのか？

`Box` の記事でも出た「参照でいいのでは？」という疑問です。

```rust
// もし参照 (`&`) を使うと...
struct ChainData<'a> {
    id: u32,
    next: Option<&'a ChainData<'a>>,
}
```

これには2つの大きな課題があります。

1.  **ライフタイムの管理:** 参照 (`&`) を使う場合、その参照がどのくらい有効かをコンパイラに伝えるために、必ず**ライフタイム注釈** (`'a`) が必要になり、コードが非常に複雑になります。
2.  **所有権の問題 (最重要):** `&'a ChainData` はデータを**借用 (borrow)** しているだけです。`chain3` のデータ本体は、どこか別の場所で**所有**されている必要があります。`Rc<T>` は `chain3` のデータを**共有所有**します。`chain1` と `chain2` が存在し続ける限り、`Rc<T>` が `chain3` のデータを「生かし」続けてくれます。データの生存期間を `Rc` が自動で管理してくれるのです。

-----

### `Rc<T>` は不変参照

`Rc<T>` は、複数のポインタが同じデータを指すことを許可しますが、これは**不変の**参照 (`&T`) と同じルールです。`Rc<T>` を通じて中のデータを変更 (mut) することはできません。

```rust
// let mut chain3_rc = Rc::new(...);
// chain3_rc.id = 5; // このような操作はコンパイルエラーになる
```

理由は、Rust の安全規則「**可変の参照は、いかなる時も1つしか存在できない**」を `Rc<T>` が守るためです。

`Rc::clone()` は複数のポインタを作れてしまうため、もし `Rc<T>` が可変参照を許してしまうと、この安全規則に違反し、データ競合（複数の場所から同時にデータを書き換えようとすること）が発生してしまいます。

そのため、`Rc<T>` はデフォルトで不変です。(もし `Rc` の中のデータを変更したい場合は、`Rc<RefCell<T>>` という別のパターンを学ぶ必要があります)

-----

### いろいろな検証 (Option との組み合わせ)

`Rc<T>` が `Option` に含まれている場合、`Option` を `clone` すると `Rc<T>` のカウントは増えるでしょうか？

```rust
use std::rc::Rc;

let a_1 = Rc::new("hello".to_string());
println!("strong count: {}", Rc::strong_count(&a_1)); // カウンタ 1

let a_2 = Rc::clone(&a_1);
println!("strong count: {}", Rc::strong_count(&a_1)); // カウンタ 2

// Rc を Option に設定
// (a_1 の所有権が b にムーブされるが、カウントは変わらない)
let b = Some(a_1); 

// Option を Clone してみた
// Option<T> の clone() は、中の T の clone() を呼ぶ
// つまり、Some(rc) を clone すると Rc::clone(rc) が呼ばれる
let b_1 = b.clone();

// b_1.unwrap() で中の Rc を取り出してカウントを確認
println!("strong count: {}", Rc::strong_count(&b_1.unwrap())); // カウンタ 3
```

**実行結果:**

```text
strong count: 1
strong count: 2
strong count: 3
```

`Option` の `clone()` が、内部の `Rc` の `clone()` を正しく呼び出し、参照カウントが 3 になりました。`Rc<T>` が他の型と組み合わされても、参照カウントが正しく機能することがわかります。