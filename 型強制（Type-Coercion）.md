# Rustの型強制（Type Coercion）

[cite\_start]**型強制**とは、ある型を別の型へ**コンパイラが暗黙的かつ自動的に変換**する機能です [cite: 4][cite\_start]。これにより、プログラマが明示的な型変換コードを書く手間が省け、コードの簡潔さや柔軟性が向上します [cite: 4]。

[cite\_start]例えば、`let i: i8 = 10;` というコードでは、数値リテラルの `10` はデフォルトで `i32` 型ですが、変数 `i` の型が `i8` と明示されているため、`i8` へと型強制されます [cite: 5]。

# 型強制が起こる場所 (Coercion Sites)

[cite\_start]Rustコンパイラは、プログラムの特定の場所で必要に応じて型強制を試みます [cite: 6][cite\_start]。これを「型強制サイト」と呼びます。具体的には、以下のような場所が対象となります [cite: 7, 13]。

  * [cite\_start]**変数の代入時** (`let`束縛) [cite: 10]
  * [cite\_start]**関数の引数** [cite: 8]
  * [cite\_start]**関数の戻り値** [cite: 9]
  * [cite\_start]**配列リテラルやタプルの要素** [cite: 11]
  * [cite\_start]**式やブロックの最後の値**（`return`キーワードやセミコロンがない場合） [cite: 12]

**▼ 具体例**

1.  **配列リテラル**: `[U; [cite_start]N]` 型の配列では、各要素が型 `U` へと強制されます [cite: 15]。
    ```rust
    // 各要素の数値リテラルが i32 型に強制される
    let arr: [i32; [cite_start]3] = [1, 2, 3]; [cite: 16]
    ```
2.  **繰り返し構文の配列**: `[U; [cite_start]N]` 型の配列では、繰り返される式が型 `U` へと強制されます [cite: 17]。
    ```rust
    // 繰り返される `0` が i32 型に強制される
    let repeated_arr: [i32; 3] = [0; [cite_start]3]; [cite: 22]
    ```
3.  [cite\_start]**タプル**: タプルの各要素は、タプルの型定義で指定された対応する型へと強制されます [cite: 23]。
    ```rust
    // 1 は i32 へ、2.0 は f64 へ、"hello" は &str へとそれぞれ強制される
    [cite_start]let tuple: (i32, f64, &str) = (1, 2.0, "hello"); [cite: 24]
    ```
4.  [cite\_start]**括弧付きの式**: 括弧内の式は、全体の式の型へと強制されます [cite: 25]。
    ```rust
    // 5 が i32 型に強制される
    [cite_start]let x: i32 = (5); [cite: 26]
    ```
5.  [cite\_start]**ブロック**: ブロック全体の型が `U` である場合、ブロックの最後の式が型 `U` へと強制されます [cite: 27]。これは `if/else` などの制御フロー構文でも同様です。
    ```rust
    let y: i32 = {
        let temp = 5;
        temp // この temp の値が i32 型に強制される
    [cite_start]}; [cite: 28, 29, 30, 31]
    ```

# 型強制の種類

型強制は大きく分けて、以下の種類があります。

# 1\. Deref型強制

`Deref`トレイトを実装した型（主にスマートポインタ）は、その参照先の型へと型強制されます。これにより、スマートポインタをあたかも内側のデータへの直接の参照のように扱うことができます。

**推移性 (Transitivity)**

[cite\_start]`Deref`による型強制は推移的です [cite: 34][cite\_start]。つまり、`T3` が `T2` に、`T2` が `T1` に型強制できる場合、`T3` は `T1` へと直接型強制できます [cite: 35, 36, 37]。

**▼ サンプルコード**

`Deref`トレイトを実装することで、`T3` -\> `T2` -\> `T1` という型強制を実現する例です。

```rust
use std::ops::Deref;

// T1構造体
struct T1 {
    value: i32,
[cite_start]} [cite: 42, 43, 44]

// T2構造体 (T1をラップ)
[cite_start]struct T2(T1); [cite: 46]

// T3構造体 (T2をラップ)
[cite_start]struct T3(T2); [cite: 48]

// T2は Deref によって &T1 になれる
[cite_start]impl Deref for T2 { [cite: 50]
    [cite_start]type Target = T1; [cite: 51]
    [cite_start]fn deref(&self) -> &Self::Target { [cite: 52]
        [cite_start]&self.0 [cite: 53]
    }
}

// T3は Deref によって &T2 になれる
[cite_start]impl Deref for T3 { [cite: 57]
    [cite_start]type Target = T2; [cite: 58]
    [cite_start]fn deref(&self) -> &Self::Target { [cite: 59]
        [cite_start]&self.0 [cite: 60]
    }
}

// &T1 を引数に取る関数
[cite_start]fn print_t1(t1: &T1) { [cite: 64]
    [cite_start]println!("T1 value: {}", t1.value); [cite: 66]
}

fn main() {
    [cite_start]let t1 = T1 { value: 42 }; [cite: 67]
    [cite_start]let t2 = T2(t1); [cite: 68]
    [cite_start]let t3 = T3(t2); [cite: 69]

    // 本来は &T1 型を渡すべき関数に &T3 型の変数を渡せる
    // &T3 -> &T2 -> &T1 という推移的な型強制が働く
    [cite_start]print_t1(&t3); [cite: 71, 78]
}
```

このコードでは、コンパイラが `&t3` を `print_t1` 関数に渡す際、以下の手順を自動的に行います。

1.  [cite\_start]`T3` に実装された `Deref` トレイトにより、`&T3` を `&T2` に型強制します [cite: 80]。
2.  [cite\_start]`T2` に実装された `Deref` トレイトにより、その `&T2` をさらに `&T1` に型強制します [cite: 82]。
    結果として、`print_t1` 関数は期待通りの `&T1` を受け取ることができます。

# 2\. ポインタ型強制

参照や生ポインタの間で、安全な方向への型強制が行われます。

  * [cite\_start]`&mut T` から `&T` へ (可変参照から不変参照へ) [cite: 84, 85]
  * [cite\_start]`&T` から `*const T` へ (不変参照から不変の生ポインタへ) [cite: 88, 89]
  * [cite\_start]`&mut T` から `*mut T` へ (可変参照から可変の生ポインタへ) [cite: 90, 91]
  * [cite\_start]`*mut T` から `*const T` へ (可変の生ポインタから不変の生ポインタへ) [cite: 86]

> [cite\_start]**生ポインタ (`*const T` / `*mut T`) について** [cite: 92, 93]
> [cite\_start]生ポインタは、メモリ安全性の保証がない低レベルなポインタです [cite: 94][cite\_start]。そのため、その値の読み書き（デリファレンス）には `unsafe` ブロックが必要です [cite: 94]。
> [cite\_start]\* `*const T`: 指し示す先の値を変更できない、不変な生ポインタ [cite: 94]。
> [cite\_start]\* `*mut T`: 指し示す先の値を変更できる、可変な生ポインタ [cite: 94]。
>
> ```rust
> fn main() {
>     [cite_start]let mut x: i32 = 42; [cite: 100]
>     let ptr: *mut i32 = &mut x; [cite_start]// &mut T から *mut T への型強制 [cite: 101]
>     let const_ptr: *const i32 = &x; [cite_start]// &T から *const T への型強制 [cite: 102]
> ```

> ```
> [cite_start]unsafe { [cite: 103]
>     *ptr = 58; [cite_start]// *mut ポインタを通して値を変更 [cite: 104]
>     [cite_start]println!("Value through mut: {}", *ptr); [cite: 105, 106]
>     [cite_start]println!("Value through const: {}", *const_ptr); [cite: 107, 108]
> }
> ```
>
> }
>
> ```
> ```

# 3\. アンサイジング型強制 (Unsizing Coercion)

[cite\_start]コンパイル時にサイズのわかっている型（Sized Type）を、実行時にサイズが決まる動的サイズ型（Dynamically Sized Type, DST）に変換する型強制です [cite: 112]。

  * **`[T; [cite_start]N]` (配列) から `[T]` (スライス) へ** [cite: 113]
    [cite\_start]固定長の配列への参照を、可変長のデータを扱えるスライスへの参照に変換します [cite: 114]。

    ```rust
    let array: [i32; [cite_start]3] = [1, 2, 3]; [cite: 115]
    // &[i32; 3] (配列への参照) から &[i32] (スライスへの参照) へ型強制
    [cite_start]let slice: &[i32] = &array; [cite: 116]
    ```

  * [cite\_start]**具体的な型 `T` から `dyn Trait` (トレイトオブジェクト) へ** [cite: 117]
    [cite\_start]具体的な型を、その型が実装しているトレイトを介して動的に扱う「トレイトオブジェクト」に変換します [cite: 118]。これにより、実行時に異なる型を同じように扱えるようになります。

      * `&T` から `&dyn Trait` へ
      * `Box<T>` から `Box<dyn Trait>` へ

    <!-- end list -->

    ```rust
    [cite_start]trait MyTrait { [cite: 119]
        [cite_start]fn describe(&self) -> String; [cite: 121]
    }

    [cite_start]struct Person { [cite: 123]
        [cite_start]name: String, [cite: 124]
        [cite_start]age: i32, [cite: 128]
    }

    [cite_start]impl MyTrait for Person { [cite: 130]
        [cite_start]fn describe(&self) -> String { [cite: 131]
            [cite_start]format!("{}は{}歳です。", self.name, self.age) [cite: 133]
        }
    }

    let p = Person {
        [cite_start]name: "Taro".to_string(), [cite: 138]
        [cite_start]age: 20, [cite: 139]
    [cite_start]}; [cite: 136, 137]

    // &Person から &dyn MyTrait へ型強制
    [cite_start]let t: &dyn MyTrait = &p; [cite: 141]
    [cite_start]println!("{}", t.describe()); [cite: 142]

    // Box<Person> から Box<dyn MyTrait> へ型強制
    [cite_start]let b = Box::new(p); [cite: 144]
    [cite_start]let c: Box<dyn MyTrait> = b; [cite: 145]
    ```

[cite\_start]これらの規則により、Rustコンパイラは適切な型強制を自動的に行い、コードの安全性と柔軟性を両立させています [cite: 32]。

**参考資料**

  * [cite\_start][Coercions - The Rustonomicon (日本語版)](https://doc.rust-jp.rs/rust-nomicon-ja/coercions.html) [cite: 146]
  * [cite\_start][Type coercions - The Rust Reference (英語版)](https://doc.rust-lang.org/reference/type-coercions.html#coercion-sites) [cite: 147]