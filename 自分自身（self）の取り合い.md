自分自身（self）の取り合いによるエラーが発生する場合の対処法
```rust
pub fn active_form_mut(&mut self) -> &mut Box<dyn DrawableForm<M, Target=FormWidget<M>>> {
    self.forms.get_mut(&self.active_form_id).expect("Activeフォームが見つかりません。")
}

pub fn send_key_event_to_active_form(&mut self, key: KeyEvent) -> FormKeyEventResult {
    let active_form =self.active_form_mut();
    
    // ここのself.modelの借用が問題になる
    active_form.update_model_from_widget(event.widget_id, self.model);
}

```

エラーの内容
```rust
error[E0499]: cannot borrow `self.model` as mutable more than once at a time
   --> tui-form\src\form_controller.rs:116:67
    |
112 |         let active_form = self.active_form_mut();
    |                           ---- first mutable borrow occurs here
...
116 |             active_form.update_model_from_widget(event.widget_id, &mut self.model);
    |                         ------------------------                  ^^^^^^^^^^^^^^^ second mutable borrow occurs here
    |                         |
    |                         first borrow later used by call


```

# エラーの原因
このエラー（`E0499`）は、Rust初心者が **「借用チェッカー（Borrow Checker）と戦う」** 際によく遭遇する、非常に古典的かつ重要なエラーです。

これは **「可変参照（\&mut）は、同時に1つしか存在できない」** という鉄の掟に触れたことを意味しています。

解説し、具体的な解決策を提示します。

-----

### エラーの原因：自分自身（`self`）の取り合い

コンパイラは以下のようにコードを見ています。

1.  **112行目:** `let active_form = self.active_form_mut();`

      * `active_form_mut()` は `&mut self` を受け取るメソッドです。
      * この瞬間、 **`self` 全体に対して「排他的なロック（貸出中）」** がかかります。
      * このロックの有効期限は、変数 `active_form` が使われなくなるまで続きます。

2.  **116行目:** `... .update_model_from_widget(..., &mut self.model);`

      * ここで引数として `&mut self.model` を渡そうとしています。
      * `self.model` は `self` の一部です。
      * しかし、`self` はすでに112行目で `active_form` に貸出中（ロック済み）です。
      * **結果:** 「`self` はもう貸出中だから、その一部である `model` をまた貸すことはできないよ！」と怒られます。

#### 図解イメージ

```text
[ self (コントローラー全体) ]
   ├── forms (フォームのリスト)  <-- 今、active_form がここを握っているつもりだが...
   └── model (データモデル)      <-- ここを借りたい！

   【Rustコンパイラの視点】
   112行目: active_form_mut(&mut self)
           → 「self全体」を借ります！(ロック開始) 🔒

   116行目: &mut self.model
           → 「selfの一部」を借りたい...
           → ❌ エラー！ self全体がまだロックされています！
```

-----

### なぜこれが起きるのか？（構造的理由）

あなたはこう思うかもしれません。「`active_form_mut` はフォームのリストしか触らないし、`model` は別のフィールドだから関係ないのでは？」と。

しかし、Rustの関数シグネチャ（定義）のレベルでは、コンパイラはそこまで細かく見ません。

  * `fn active_form_mut(&mut self) -> &mut Form`

この定義は、 **「戻り値（Form）が生きている間は、`self` 全体を借り続ける」** と宣言しています。そのため、戻り値である `active_form` が116行目で使われている以上、`self` 全体がまだ借用中とみなされるのです。

-----

### 解決策

この問題を解決する「定石」は、**借用を分離（Splitting Borrows）すること**です。
メソッド経由（`active_form_mut`）ではなく、**フィールドに直接アクセス**することで、コンパイラに「これとこれは別の場所を触っているから安全だ」と教えてあげる必要があります。

#### 修正案1：メソッドを使わず展開する（推奨）

もし `active_form_mut` の中身が単純な配列アクセスや `Option` の取り出しであれば、そのロジックを呼び出し元に展開します。

**変更前（エラー）:**

```rust
// self全体をロックしてしまう
let active_form = self.active_form_mut(); 
active_form.update_model_from_widget(event.widget_id, &mut self.model);
```

**変更後（修正案）:**

```rust
// フィールドごとに個別に借用する
let active_form =self.forms.get_mut(&self.active_form_id).expect("Activeフォームが見つかりません。");
active_form.update_model_from_widget(event.widget_id, &mut self.model);

```

この書き方であれば、コンパイラは以下のことを理解できます。

  * `forms` と `model` は `self` の中の別の場所にある。
  * だから同時に `&mut` で借りても安全だ！

#### 修正案2：メソッドの引数を見直す
`active_form_and_model_mut` メソッドを追加し、**フォームとモデルへの可変参照を同時に返すようにします** 。これにより、Rustの借用チェッカーが「別々のフィールドへの借用である」と認識できるようになります。

```rust
/// 追加メソッド 
/// フォームとモデルの両方を同時に借用する
pub fn active_form_and_model_mut(&mut self) -> (&mut Box<dyn DrawableForm<M, Target=FormWidget<M>>>, &mut M) {
    let form = self.forms.get_mut(&self.active_form_id).expect("Activeフォームが見つかりません。");
    (form, &mut self.model)
}

pub fn send_key_event_to_active_form(&mut self, key: KeyEvent) -> FormKeyEventResult {
    // forms と model を同時に借用
    let (active_form, model) = self.active_form_and_model_mut();
    let event = active_form.receive_key_event(key);
    if matches!(event.widget_result, WidgetKeyEventResult::HandledAndChanged(_)) {
        // ウィジェットの値が変更された場合、モデルを更新
        active_form.update_model_from_widget(event.widget_id, model);
    }
    event
}
```

### まとめ

  * メソッド `&mut self` は `self` 全体をロックします。
  * そのメソッドの戻り値を使っている間は、`self` の他のフィールド（`model`など）にも触れません。
  * 解決するには、**メソッドを使わず、ローカル変数でフィールドごとの参照（`&mut self.forms` と `&mut self.model`）を作ってから処理**してください。