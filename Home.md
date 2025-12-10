Wikiでは、独学したRustの知識をまとめています。
AIによる補完や編集も活用しています。
AIへの質問の回答等も含まれます。

<details>
<summary>お勉強</summary>

- [[可変変数、不変変数]]
- [[可変変数（内部状態の変更）]]
- [[所有権]]
- [[参照と借用]]
- [[変数の可変性と参照の可変性の関係]]
- [[文字列スライス]]
- [[「文」と「式」]]
- [[ 関数の基本 ]]
- [[構造体 (Struct)]]
    - [[構想体　メソッドと関連関数]]
    - [[構造体　メソッド呼び出し（自動参照外しと自動参照）]]
- [[パターンマッチング (match式 基本偏)]]
    - [[パターンマッチング (match式 enum偏)]]
    - [[パターンマッチング (match式 構造体偏)]]
    - [[パターンマッチング（ダブル参照（参照の参照））]]
    - [[パターンマッチング (参照型の分配)]]
    - [[パターンマッチング if let]]
    - [[パターンマッチング (タプル偏)]]
- [[ジェネリクス]]
    - [[ジェネリクス　型推論　その１]]
    - [[ジェネリクス　型推論　その２]]
- [[トレイトを理解する（基本編）]]
    - [[トレイトを理解する（トレイト境界編）]]
    - [[トレイトを理解する（Self型編）]]
    - [[トレイトを理解する（ジェネリックトレイトと関連型）]]
    - [[トレイトを理解する（トレイトの継承）]]
    - [[トレイト境界＋ジェネリクスのシンタックスシュガー]] 
    - [[トレイト 改めてトレイトとは]]
- [[自動参照外し]]     
- [[enum（列挙型）を理解する]]
- [[型のエイリアス]]
- [[Option＜T＞]]
    -[[Optionと所有権：matchとtakeを使いこなす]]
- [[ライフタイム]]
    - [[ライフタイムの指定　その１]]
    - [[ライフタイムエラー　その１]]
    - [[ライフタイムエラー　その２]]
    - [[ライフタイムエラー　その３]]
- イテレータとクロージャ
    - [[Iterator（イテレータ）]]
    - [[IntoIterator（イントゥ・イテレータ）]]
    - [[クロージャ　FnMutとFnOnceとFn　その１]]
    - [[クロージャ　FnMutとFnOnceとFn　その２]]
- [[ベクタとイテレータ：所有権と借用に関する注意点]]
- [[スマートポインタ]]
    - [[再帰的なデータ構造とスマートポインタBox＜T＞]]
    - [[スマートポインタRc＜T＞　複数所有権を実現する方法]]
    - [[Arcが必要となる具体的なユースケース]]
</details>

<details>
<summary>ジェネリクスとトレイト</summary>

### 基本
- [[自動参照外し]]
- [[構造体　メソッド呼び出し（自動参照外しと自動参照）]]
- [[ジェネリクス　型推論　その１]]
- [[ジェネリクス　型推論　その２]]
- [[参照と実体は型が違う]]
### 型推論とトレイト境界
- [[ジェネリック　型推論とトレイト境界　その１]]
- [[ジェネリック　型推論とトレイト境界　その２]]
- [[ジェネリクス　引数の型と参照　W（実態）と&W（借用）どっち]]
- [[ジェネリクス　ジェネリクス関数に&strを渡すとエラーになる]]

</details>

<details>
<summary>パターン</summary>

- [[便利なパターン一覧]]
- [[AsRefパターン]]

</details>

<details>
<summary>プログラミング</summary>

- [[ダーティフラグ]]

</details>


<details>
<summary>参考サイトリンク</summary>

[Rust チュートリアル⑥　高度な型〜高度な関数とクロージャまで](https://qiita.com/osorezugoing/items/66fc3406e3aff046f0a2)

</details>

<details>
<summary>並列処理・マルチスレッド</summary>

[[mpsc]]

</details>

<details>
<summary>GDI, GDI+</summary>

[Crate windows ドキュメント](https://microsoft.github.io/windows-docs-rs/doc/windows/index.html)

</details>

- [The Rust Programming Language 日本語版](https://doc.rust-jp.rs/book-ja/title-page.html#the-rust-programming-language-%E6%97%A5%E6%9C%AC%E8%AA%9E%E7%89%88)
- [[Rust VSCODEでデバッグ]]

# Tips
- [[ちょいTips]]
- [[静的ディスパッチと動的ディスパッチの使い分け]]
- [[Derefトレイト詳解：参照外しと型強制の仕組み]]
- [[型強制（Type Coercion）]]
- [[暗黙的な参照外し（Deref Coercion）]]
- [[Some(ref mut ...) VS as_mut()]]
- [[useのself as xxx]]
- [[Rc Re＜Cell＜T＞＞ と Rc：：get_mut]]
- [[グローバル変数をmainの先頭で初期化]]
- [[Rustでjavascript bluebirdのmapのような並列処理を実現するクレート]]
- [[ilterの戻り値の型impl Iterator＜＞とiterの戻り値の型Iter＜＞の違い]]
- [[引数で&Vec＜&str＞ と&[&str]のどっちがいい？関数内はfor文でしか使用しない]]
- [[自己参照エラー]]
- [[ラッパーとデリゲーション]]
- [[use宣言の最後にあるas _]]
- [Result::and_then](https://x.com/rustoftheday/status/1988806624262475906)
- [[ブランケット実装とは]]
- [[共通フィールド用の構造体を定義する]]
- [[インスタンスのビルターパターン]]
- [[関数引数のトレイト境界指定　＆dyn vs impl vs ジェネリクス+where]]
- [[マーカートレイト（Marker Trait）]]
- [[PhantomData]]
    - [[PhantomDataの使いどころ　その1]]
- [[ジェネリクスか関連型か]]    
- [[構造体フィールドのトレイト境界指定（ジェネリクス vs Box）]]
- [[Option 「if let some」 vs  「and_then」]]
- [[自分自身（self）の取り合い]]
- [[トレイトオブジェクトは、ダイナミックディスパッチを行う]]