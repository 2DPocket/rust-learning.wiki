# 質問
フィールドの定義で

```rust
pub struct FormWidget<M: Clone> {
    parameters: FormWidgetParams,
    draw: Box<dyn FormDrawable>,
    controller: FormController<M>,
}
```
と
```rust
 pub struct FormWidget<M: Clone, D: FormDrawable> {
     parameters: FormWidgetParams,
     draw: D,
     controller: FormController<M>,
 }
 ```
とdrawの型の指定ができるのですが、どちらのほうがrustらしいのでしょうか。

# 回答
Rustらしい（Idiomaticな）定義はどちらかというと、**後者の「ジェネリクスを使った定義（`D: FormDrawable`）」** です。

しかし、**GUIフレームワークの実用性**という観点では、前者の「`Box<dyn ...>`（トレイトオブジェクト）」の方が圧倒的に使いやすいケースが多いです。

なぜ「Rustらしさ」と「使いやすさ」が対立するのか、そして **「どう定義するのが正解か」**を解説します。

-----

### 1\. なぜ後者（ジェネリクス）が「Rustらしい」のか？

Rustの設計思想には **「ゼロコスト抽象化（Zero Cost Abstraction）」** という原則があります。「使わない機能（動的な機能）にはコストを払わせない」という考え方です。

```rust
// ジェネリクス版（Rustの標準的な流儀）
pub struct FormWidget<M, D: FormDrawable> {
    draw: D, // 中身のサイズや型がコンパイル時に確定する
    // ...
}
```

この定義のメリットは **「選択権を利用者に委ねている」** 点です。

  * **静的ディスパッチ（高速）:**
    利用者が `FormWidget<M, CheckboxDraw>` のように具体的な型を入れれば、コンパイラはコードをインライン化し、最速で動作します（Boxのメモリ割り当ても発生しません）。
  * **動的ディスパッチ（柔軟）:**
    利用者がどうしても動的に扱いたい場合、`FormWidget<M, Box<dyn FormDrawable>>` という型を指定することも **可能** です（※ただし、`Box<dyn ...>` が `FormDrawable` を実装している必要があります）。

つまり、 **「ジェネリクスで定義しておけば、Boxを使うかどうかも後で選べる（大は小を兼ねる）」** ため、ライブラリの定義としてはこちらが「正解」とされます。

-----

### 2\. しかし、GUIの現場では「前者（Box）」が選ばれる

理論上はジェネリクスが正しいですが、GUI（フォーム）を作るときには **「ヘテロジニアス（異種混合）なリスト」** を作るという強烈な要件があります。

もしジェネリクス版 `FormWidget<M, D>` を使って、フォームの入力項目リストを作ろうとすると……

```rust
// 【問題発生】
// CheckboxとTextInputは型が違うため、同じベクタに入れられない！
let form_items = vec![
    FormWidget { draw: CheckboxDraw, ... },  // 型: FormWidget<M, CheckboxDraw>
    FormWidget { draw: TextInputDraw, ... }, // 型: FormWidget<M, TextInputDraw>
]; // エラー！
```

これを解決するには、結局どこかで型を消去（Type Erasure）する必要があります。
もし `FormWidget` が **「リストに入れて管理されること」** を前提とした構造体なら、最初から型を消去しておく前者（Option A）の方が、利用側のコードが劇的にシンプルになります。

```rust
// Box版（実用重視）
pub struct FormWidget<M> {
    draw: Box<dyn FormDrawable>, // 最初からBox
    // ...
}

// これなら型が同じなのでベクタに入る！
let form_items: Vec<FormWidget<M>> = vec![...];
```

-----

### 3\. プロの折衷案（推奨解）

Rustの上級者や主要なクレートでは、このジレンマを解決するために **「ジェネリクスで定義し、型エイリアスで楽をする」** という手法をよく使います。

#### ステップ1： 定義はジェネリクスにする（Rustの流儀に従う）

こうすることで、単体テストやパフォーマンスが重要な場面での最適化の余地を残します。

```rust
pub struct FormWidget<M, D> { // トレイト境界は impl ブロックに書くのが現代流
    pub parameters: FormWidgetParams,
    pub draw: D, 
    pub controller: FormController<M>,
}
```

#### ステップ2： `Box` に対してもトレイトを実装する

これが重要なテクニックです。「`Box`に入ったDrawable」も「Drawable」として扱えるようにします。

```rust
impl<T: FormDrawable + ?Sized> FormDrawable for Box<T> {
    fn draw(&self) {
        (**self).draw(); // Boxの中身のdrawを呼ぶ
    }
}
```

#### ステップ3： よく使う型（Box版）に別名をつける

普段使い用に、ジェネリクスを埋めた型を用意します。

```rust
// アプリケーションコードではこれを使う
pub type DynFormWidget<M> = FormWidget<M, Box<dyn FormDrawable>>;
```

-----

### 結論

  * **ライブラリ作者としての正解:**
    `pub struct FormWidget<M, D: FormDrawable>`
    （ジェネリクスで定義し、柔軟性を確保する）
  * **アプリケーション開発の実用解:**
    `pub struct FormWidget<M>` でフィールドを `Box<dyn FormDrawable>` にする。

もしあなたが「この構造体は100%、フォームのリストとしてベクタに入れて使う」と断言できるなら、**迷わず前者の `Box<dyn ...>` をフィールドに持つ定義を選んでください。**
ジェネリクス `D` を持ち回る手間（シグネチャの複雑化）は、GUIの構築においてはメリットよりもデメリットの方が大きくなり・がちだからです。
