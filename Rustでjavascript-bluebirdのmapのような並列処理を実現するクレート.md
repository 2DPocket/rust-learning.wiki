### javascript bluebirdのmapはを実現するクレートはあるか

はい、あります。Rustの非同期エコシステムでは、`futures`クレート（または`tokio-stream`）の**StreamExtトレイト**が、Bluebirdの`map`（特に`concurrency`オプション付き）と非常によく似た機能を提供します。

あなたが説明しているのは「並行性（concurrency）を制限したストリーム処理」というパターンです。

### 1\. `futures::stream::StreamExt` (最も直接的な方法)

Bluebirdの`map`に最も近いのは、イテレータをストリームに変換し、`map`で非同期タスク（`Future`）を作成し、`buffered()`または`buffer_unordered()`で並行実行数を制限する方法です。

  * `map()`: 各要素から非同期タスク（`Future`）を**作成します**（この時点では実行されません）。
  * `buffered(n)`: 最大`n`個のタスクを同時に実行（poll）します。タスクが完了すると、すぐに次のタスクを開始します。**結果の順序は元の順序を維持します。**
  * `buffer_unordered(n)`: `buffered`と同じですが、完了した順に結果を返します（順序を維持しません）。多くの場合、こちらの方が高速です。
  * `for_each_concurrent(n)`: 結果を集める必要がなく、各タスクを実行するだけでよい場合（副作用が目的の場合）に使います。

`tokio`を使っている場合、`tokio-stream`クレートを追加すると、`futures`の`StreamExt`が使えるようになります。

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
tokio-stream = "0.1"
futures = "0.3" # tokio-streamが依存関係に含んでいますが、明示してもOK
```

#### 🧑‍💻 サンプルコード (Tokio)

100個のタスクを、同時に最大5個ずつ実行する例です。

```rust
use std::time::Duration;
use tokio::time::sleep;
// StreamExtトレイトをインポートすることが重要
use tokio_stream::{self as stream, StreamExt};

// 1つの非同期タスク（ダミー）
async fn process_item(item: i32) -> String {
    println!("[{}] タスク開始", item);
    // 1秒かかる非同期処理をシミュレート
    sleep(Duration::from_secs(1)).await;
    println!("[{}] タスク完了", item);
    format!("processed: {}", item)
}

#[tokio::main]
async fn main() {
    let items = 0..100; // 100個のアイテム
    let concurrency_limit = 5; // 同時に実行する最大数

    println!("--- Stream処理開始 (buffered) ---");

    let stream = stream::iter(items)
        .map(process_item); // 1. Futureを作成

    // 2. 最大5個ずつ並行実行し、結果をVecに集める
    //    buffered() は順序を維持します
    let results = stream
        .buffered(concurrency_limit)
        .collect::<Vec<String>>()
        .await;

    println!("--- Stream処理完了 ---");
    // 順序が維持されていることを確認
    // println!("結果: {:?}", results);

    // --- 別解: 順序不問の場合 (buffer_unordered) ---
    // let items = 0..100;
    // let results_unordered = stream::iter(items)
    //     .map(process_item)
    //     .buffer_unordered(concurrency_limit)
    //     .collect::<Vec<String>>()
    //     .await;
    // println!("順序不問の結果: {:?}", results_unordered);
}
```

このコードを実行すると、最初に「タスク開始 0」から「タスク開始 4」までが一気に出力され、その後、どれかが完了するたびに「タスク完了 X」「タスク開始 5」...と、常に5個のタスクが動いている状態が維持されるのがわかります。

-----

### 2\. `tokio::sync::Semaphore` (より手動な方法)

ストリーム処理の形を取らない場合や、より複雑な制御が必要な場合は、`Semaphore`（セマフォ）を使って手動で並行実行数を制限することもできます。

セマフォは、同時に利用できる「許可（permit）」の数を制限する仕組みです。

```rust
use std::sync::Arc;
use std::time::Duration;
use tokio::sync::Semaphore;
use tokio::time::sleep;

async fn process_item(item: i32) {
    println!("[{}] タスク開始", item);
    sleep(Duration::from_secs(1)).await;
    println!("[{}] タスク完了", item);
}

#[tokio::main]
async fn main() {
    let items = 0..100;
    let concurrency_limit = 5;

    // 5個の「許可」を持つセマフォを作成
    let semaphore = Arc::new(Semaphore::new(concurrency_limit));
    let mut tasks = Vec::new();

    for item in items {
        // セマフォの「許可」を1つ非同期に待機して取得
        // 5個すべて使用中の場合、ここで .await が待機状態になる
        let permit = semaphore.clone().acquire_owned().await.unwrap();

        // 許可が取れたらタスクをスポーン
        let task = tokio::spawn(async move {
            process_item(item).await;
            // タスク完了時、permitがdropされ、「許可」がセマフォに自動で返却される
            drop(permit);
        });
        tasks.push(task);
    }

    // すべてのタスクが完了するのを待つ
    for task in tasks {
        task.await.unwrap();
    }

    println!("--- 全タスク完了 ---");
}
```

### まとめ

  * **Bluebird.mapの直接的な代替:** `stream.map(async_fn).buffered(n)` です。
  * **柔軟な制御:** `tokio::sync::Semaphore` を使います。