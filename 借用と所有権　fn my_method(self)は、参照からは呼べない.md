構造体メソッドでself引数を参照ではなく実体で受け取る場合、呼び出し側からは所有権をムーブする必要があり、参照からの呼び出しはできません。例えば以下のようなメソッド定義の場合：
```rust
fn my_method(self);
```

このメソッドはselfを所有権ごと受け取るため、呼び出し側で参照を渡すことはできません。つまり、以下のような呼び出しはコンパイルエラーになります：
```rust
let edit_test3 = MyStruct;
let edit_test3_ref = &edit_test3;
edit_test3.my_method(); // OK: 所有権をムーブ
edit_test3_ref.my_method(); // エラー: 参照からは呼べない
```
このように、selfを実体で受け取るメソッドは、呼び出し側で所有権をムーブする必要があり、参照からの呼び出しは許可されません。


# 解説
```rust
error[E0507]: cannot move out of `*edit_test3_ref` which is behind a shared reference
   --> src\main.rs:175:9
    |
175 |         edit_test3_ref.my_method();
    |         ^^^^^^^^^^^^^^ ----------- `*edit_test3_ref` moved due to this method call
    |         |
    |         move occurs because `*edit_test3_ref` has type `EditText`, which does not implement the `Copy` trait
    |
note: `MyTrait::my_method` takes ownership of the receiver `self`, which moves `*edit_test3_ref`
   --> src\main.rs:64:18
    |
 64 |     fn my_method(self);
    |                  ^^^^
note: if `EditText` implemented `Clone`, you could clone the value
   --> src\main.rs:51:1
    |
 51 | pub struct EditText {
    | ^^^^^^^^^^^^^^^^^^^ consider implementing `Clone` for this type
...
175 |         edit_test3_ref.my_method();
    |         -------------- you could clone this value

```

このエラーは、Rustの\*\*「所有権（Ownership）」システムにおける最も基本的かつ重要なルール\*\*に触れたために発生しました。

一言で言うと、**「借り物（参照）なのに、それを勝手に持ち去ろう（Move）としたため、コンパイラが止めた」** という状況です。

詳しく解説します。

-----

### 1\. エラーの核心：`self` と `&` の不一致

問題の原因は、トレイトのメソッド定義と、呼び出し元の状態の「食い違い」にあります。

#### (1) メソッドの定義：`fn my_method(self)`

```rust
fn my_method(self);
```

ここで引数が `&self` ではなく `self` になっています。
これは\*\*「このメソッドを呼んだら、呼び出し元のインスタンスの所有権をこのメソッドに『移動（Move）』させる」**という意味です。
つまり、**「このメソッドを実行し終わったら、元のデータは消滅しても構わない（消費する）」\*\* という宣言です。

#### (2) 呼び出し元の状態：`&edit_text3`

```rust
let edit_test3_ref = &edit_text3;
```

これは参照（借用）です。
**「本体（`edit_text3`）は別にあるけど、ちょっとだけ中身を見させてね」** という状態です。あなたはデータの所有者ではありません。

#### (3) 衝突：借りたものを勝手にあげちゃダメ

```rust
edit_test3_ref.my_method();
```

ここで何が起きたかというと：

1.  `my_method` は言いました。「**実行するために、実体（`EditText`）を俺によこせ（Moveしろ）。**」
2.  しかし `edit_test3_ref` は言いました。「**僕はただの参照（借りてるだけ）だから、実体を勝手にあげる権限なんてないよ！**」

これが `cannot move out of ... behind a shared reference`（共有参照の背後にあるものから移動できません）というエラーの意味です。

-----

### 2\. エラーメッセージの解読

Rustコンパイラのエラーメッセージは非常に親切です。一行ずつ読み解きましょう。

```text
error[E0507]: cannot move out of `*edit_test3_ref` which is behind a shared reference
```

  * **`cannot move out`**: 移動（Move）できません。
  * **`*edit_test3_ref`**: `edit_test3_ref` の参照先の実体（中身）を指しています。
  * **`behind a shared reference`**: それは「共有参照（借用）」の向こう側にあります。

<!-- end list -->

```text
note: `MyTrait::my_method` takes ownership of the receiver `self`, which moves `*edit_test3_ref`
```

  * **`takes ownership of the receiver self`**: メソッド `my_method` の定義が `self`（所有権を奪う形）になっています。これが犯人です。

-----

### 3\. 現実世界での例え

  * **`edit_text3` (実体)**: 図書館の本（現物）。
  * **`edit_test3_ref` (参照)**: その本の「貸出カード」や「閲覧許可証」。
  * **`fn my_method(self)`**: 「本を裁断して電子化するサービス」。これを行うと本は手元から無くなります（Move）。

あなたは「閲覧許可証（参照）」しか持っていないのに、「本を裁断サービスに出す（Move）」ことはできませんよね？ 図書館（元の所有者）に怒られます。
「裁断サービスに出せる」のは、本そのもの（所有権）を持っている人だけです。

-----

### 4\. 解決策

通常、メソッド内で `self` を破壊・消費する必要がない（単に `id` を表示するだけ）なら、**定義を「参照」に変えるのが正解**です。

#### 修正案 A：定義を `&self` に変える（推奨）

メソッドが値を「消費」する必要がないなら、借りて読むだけにします。

```rust
trait MyTrait {
    // self ではなく &self にする（借用にする）
    fn my_method(&self);
}

impl MyTrait for EditText {
    // 実装側も合わせる
    fn my_method(&self) {
        // common_fieldsを読むだけなら参照で十分
        println!("ID: {}", self.common_fields.id);
    }
}

// これなら参照経由で呼んでもOK
// edit_test3_ref.my_method(); // 成功！
```

#### 修正案 B：参照ではなく実体で呼ぶ

もしどうしても `self`（所有権の移動）が必要なメソッドなら、参照経由ではなく、実体を直接渡さなければなりません。

```rust
// 参照変数を作らず、直接呼ぶ
// edit_text3 の所有権はここで失われる
edit_text3.my_method(); 
```

#### 修正案 C：クローンする（エラーログの提案）

エラーメッセージに `consider implementing Clone` とある通り、データのコピーを作成して、そのコピーを渡す方法です。

```rust
// edit_text3 のコピーを作って、コピーの方を消費させる
edit_text3.clone().my_method();
```

※ただし、これには `EditText` に `Clone` トレイトの実装が必要です。

-----

### まとめ

  * **`self`** : 「私に**所有権をください**（元の変数はもう使えなくなります）」
  * **`&self`**: 「私に**見せてください**（元の変数はそのままです）」

今回のケースでは、単に `println!` で中身を表示したいだけですので、**修正案 A（`&self` への変更）** が最も適切な設計です。

# このパターンと同じ？
```rust

        let edit_test3_ref = &edit_text3;
        // 借用中に所有権をムーブしようとしてエラーが発生する
        let edit_text3_1 = edit_text3;
        println!("{}", edit_test3_ref.text);
```
意味的には、これと同じか？

ご提示いただいたコードは、Rustの借用チェッカー（Borrow Checker）の挙動を理解するための**非常に鋭い実験**です。

結論から申し上げますと、**「結果としてダメな理由は同じ（所有権と借用のルール違反）」ですが、エラーが発生する「メカニズム」が少しだけ違います。**

この違いを理解すると、Rustのメモリ管理の安全性がより深く分かります。解説します。

-----

### 1\. 何が違うのか？

#### 前回のケース： `edit_test3_ref.my_method()`

  * **状況:** 参照（借用）を持っている人が、その参照を使って中身を\*\*「奪い取ろう（Move）」\*\*とした。
  * **イメージ:** 図書館で借りた本を、**借りた人（参照）が**勝手にメルカリで売ろうとした。
  * **エラー:** `cannot move out of ... reference`（参照越しに中身を移動させることはできない）。

#### 今回のケース： `let edit_text3_1 = edit_text3;`

  * **状況:** 参照（借用）がまだ有効なのに、**持ち主（所有者）が**実体をどこかへ\*\*「移動（Move）」\*\*させようとした。
  * **イメージ:** 図書館であなたが本を読んでいる（参照中）最中に、**図書館（所有者）が**その本を廃棄処分しようとした。
  * **エラー:** `cannot move out of edit_text3 because it is borrowed`（貸出中だから移動できません）。

-----

### 2\. なぜ今回のコードもエラーになるのか

Rustコンパイラは以下のようにコードを読みます。

```rust
// 1. ここで「借用（Borrow）」が開始されます。
//    edit_test3_ref は edit_text3 を指しています。
let edit_test3_ref = &edit_text3;

// 3. 【ここでエラー発生！】
//    「あれ？ edit_test3_ref がまだこの先で見ている（有効な）はずなのに、
//      本体を edit_text3_1 に移動（Move）させようとしているぞ？
//      本体がなくなったら、edit_test3_ref は『空っぽの場所』を指すことになる（ダングリングポインタ）。
//      それは危険だから許さん！」
let edit_text3_1 = edit_text3; 

// 2. コンパイラはここを見ます。「お、edit_test3_ref が使われているな」
//    つまり、借用の有効期限（ライフタイム）はここまで続いていると判断します。
println!("{}", edit_test3_ref.text);
```

### 3\. 図解：ダングリングポインタの防止

あなたの書いたコードは、まさにこの「危険な状態」を作ろうとしているため、Rustはコンパイルを拒否します。

もしこれが許されてしまうと、`println!` の行で `edit_test3_ref` は「もぬけの殻（あるいは別のゴミデータ）」を参照してしまい、プログラムがクラッシュしたり、誤作動したりします。

### まとめ

あなたの感覚は正しいです。**「実体がどこかへ行ってしまう（Moveする）と、参照は成立しなくなる」という意味では、前回の話と完全に同じ理屈**で繋がっています。

  * **前回:** 参照側から引っ張り出そうとしてNG。
  * **今回:** 所有者側が持ち逃げしようとしてNG（参照が見ているから）。

どちらも\*\*「誰かが参照している間、実体は移動できない」\*\*という鉄則を守るためのエラーです。
