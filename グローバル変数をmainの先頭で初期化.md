### rustでグローバル変数をmainの先頭で初期化して、以後は読み込み専用とする場合、rustのガイダンス的に適格なコーディング方法は


ご質問の「`main`の先頭で初期化し、以後は読み取り専用とするグローバル変数」を実現する、最も適格でモダンな方法は、`once_cell` クレートの **`OnceCell`** を使うことです。

これは、「一度だけ書き込み可能、以後は（不変の）読み取り専用」という要件を、`unsafe` を使わずに安全に実現するために設計されています。

-----

### 1\. 推奨方法: `once_cell::sync::OnceCell`

`OnceCell` は、中身が空の「セル」を提供します。`set` メソッドで一度だけ値を書き込むことができ、2回目を試みるとエラー（またはパニック）になります。`get` メソッドは不変の参照 `&T` を返すため、読み取り専用を保証できます。

#### ステップ1: Cargo.toml に `once_cell` を追加

```toml
[dependencies]
once_cell = "1.19.0"
```

#### ステップ2: 実装サンプル

```rust
use once_cell::sync::OnceCell;

// 1. グローバルな「空のセル」を定義
//    sync::OnceCell はスレッドセーフ版です
static GLOBAL_CONFIG: OnceCell<String> = OnceCell::new();

fn main() {
    println!("プログラム開始");

    // 2. mainの先頭で、値を計算・決定
    let config_value = "mainで初期化された設定値".to_string();

    // 3. set() を使ってグローバル変数に一度だけ書き込む
    //    もし2回呼ばれたら .unwrap() がパニックし、
    //    「mainの先頭で一度だけ」というルールを強制できる
    GLOBAL_CONFIG.set(config_value)
        .expect("エラー: GLOBAL_CONFIG は既に初期化されています");

    println!("main: グローバル変数の初期化完了");

    // --- 以後、プログラムのどこからでも読み取り専用でアクセス ---
    
    do_something();
    
    std::thread::spawn(|| {
        use_global_config_in_thread();
    }).join().unwrap();
}

// 他の関数は .get() で安全に読み取るだけ
fn do_something() {
    // .get() は Option<&String> を返す
    // ここでは main で初期化済みと分かっているので unwrap() してよい
    let config = GLOBAL_CONFIG.get().expect("バグ: mainでの初期化前です");
    
    println!("do_something: 読み取り: {}", config);
    // config は &String 型なので、変更はコンパイルエラーになる
    // config.push_str("変更"); // -> コンパイルエラー
}

fn use_global_config_in_thread() {
    let config = GLOBAL_CONFIG.get().unwrap();
    println!("別スレッド: 読み取り: {}", config);
}
```

#### なぜこれが適格か？

  * **`unsafe` が不要:** Rustの安全性を一切損ないません。
  * **「一度だけ」を強制:** `set` を2回呼ぶと失敗するため、意図しない再初期化を防げます。
  * **「読み取り専用」を保証:** `get` が不変参照 `&T` しか返さないため、`main` 以外での変更をコンパイルレベルで防げます。
  * **スレッドセーフ:** `sync::OnceCell` は複数スレッドから同時に読み取られても安全です。

-----

### 2\. 次善の方法: `once_cell::sync::Lazy`

もし「初期化のロジック自体が自己完結している（`main` から値を受け取る必要がない）」のであれば、`Lazy` が使えます。

```rust
use once_cell::sync::Lazy;

static GLOBAL_CONFIG: Lazy<String> = Lazy::new(|| {
    // このクロージャは、GLOBAL_CONFIGに
    // "初めてアクセスされた時" に一度だけ実行される
    println!("--- [初期化処理] 実行 ---");
    "設定ファイルを読み込んだ値".to_string()
});

fn main() {
    println!("プログラム開始");
    // mainの先頭で意図的に初期化をトリガーする
    println!("main: 1回目のアクセス: {}", *GLOBAL_CONFIG);
    
    println!("main: 2回目のアクセス: {}", *GLOBAL_CONFIG); // 初期化処理は走らない
}
```

これは「`main` の先頭で**初期化をトリガー**する」方法ですが、「`main` の中で**決定した値**をセットする」という要件には `OnceCell` の方が適しています。

-----

### 3\. 別解: 「グローバル変数」を使わない方法 (Rustの思想)

Rustのガイダンスとして、テクニカルライターの立場から言えば、\*\*「そもそもグローバル変数に頼らない設計」\*\*が最も推奨されます。

依存関係は、グローバルに隠すのではなく、**引数として明示的に渡す**べきです。スレッド間で共有する場合は `Arc` (アトミック参照カウント) を使います。

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    // 1. mainのローカル変数として初期化
    let config_value = "mainで初期化された設定値".to_string();
    
    // 2. Arc に入れて、スレッド間で安全に共有できるようにする
    let config = Arc::new(config_value);

    // 3. 必要な関数やスレッドに "クローン" を渡す
    // (Arc::cloneは安価。データ本体はコピーされず、参照カウンタが増えるだけ)
    
    do_something(Arc::clone(&config));
    
    let config_for_thread = Arc::clone(&config);
    thread::spawn(move || {
        use_config_in_thread(config_for_thread);
    }).join().unwrap();

    println!("main: 最後の参照: {}", config);
}

// 依存関係を引数で明示的に受け取る
fn do_something(config: Arc<String>) {
    println!("do_something: 読み取り: {}", config);
    // configは Arc<String> なので、中身のStringは変更不可
}

fn use_config_in_thread(config: Arc<String>) {
    println!("別スレッド: 読み取り: {}", config);
}
```

#### なぜこれが適格か？

  * **依存関係の明示:** `do_something` が `config` に依存していることが、関数のシグネチャ `(config: Arc<String>)` から一目瞭然です。
  * **テスト容易性:** グローバル変数を参照しないため、テスト時にダミーの `config` を渡すのが容易です。
  * **安全な不変性:** `Arc<T>` は `&T` と同様に、デフォルトで中身を不変として扱うため、「読み取り専用」が保証されます。

-----

### まとめ

1.  **要件に最も忠実な方法:**
    `static GLOBAL_CONFIG: OnceCell<String>` を定義し、`main` で `GLOBAL_CONFIG.set(...)` を呼ぶ。
2.  **Rustの設計思想として最も推奨される方法:**
    グローバル変数を使わず、`main` で `Arc<String>` を作り、各関数やスレッドに引数として渡す。