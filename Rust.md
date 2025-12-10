# Rust
- [The Rust Programming Language 日本語版](https://doc.rust-jp.rs/book-ja/title-page.html)
- https://doc.rust-jp.rs/edition-guide/introduction.html
- https://qiita.com/muumu/items/8cdcc79fa881912adf51
- rust 裏本
    - https://doc.rust-lang.org/nomicon/
    - https://doc.rust-jp.rs/rust-nomicon-ja/index.html （日本語）
- [List of Resources to learn Rust - Roadmap From Beginner to Advanced Level](https://github.com/ImplFerris/LearnRust)
- [Rust APIガイドライン (非公式日本語訳)](https://sinkuu.github.io/api-guidelines/about.html)
- [Rust Blog](https://blog.rust-lang.org/index.html)
- [Rust Language Cheat Sheet](https://cheats.rs/)
- [Rust SpeedSheet](https://speedsheet.io/s/rust)
- [Rust Compiler Development Guide](https://rustc-dev-guide.rust-lang.org/getting-started.html)
- [the Rust programming language users forum](https://users.rust-lang.org/)
- [Rust By Example 日本語版](https://doc.rust-jp.rs/rust-by-example-ja/meta/doc.html)
- [Rustlings](https://github.com/rust-lang/rustlings?tab=readme-ov-file#watch-mode)
- [Dev rust](https://dev.to/t/rust)
# VSCODE
- vscode: https://code.visualstudio.com/docs/languages/rust
- rust-analyzer: https://rust-analyzer.github.io/manual.html#configuration

## 参考
https://zenn.dev/23prime/articles/74cda5a096a3b3


## ヒントがうざい
```json
{
    "rust-analyzer.inlayHints.chainingHints": false,
    "rust-analyzer.inlayHints.parameterHints": false,
    "rust-analyzer.inlayHints.typeHints": false,
    "rust-analyzer.inlayHints.hideNamedConstructorHints": false
}
```

## 拡張機能
- rust-analyzer
- CodeLLDB
- [Microsoft C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)

## Rustfmt
https://rust-lang.github.io/rustfmt/?version=v1.6.0&search=

## debug

### debug 開始
- Ctl + Shift + P > Rust Analyzer: Debug
- F5で実行には「CodeLLDB」拡張機能が必要

## Code navigation
Code navigation features are available in the context menu in the editor.

- Go to Definition F12 - Go to the source code of the type definition.
- Peek Definition Alt+F12 - Bring up a Peek window with the type definition.
- Go to References Shift+F12 - Show all references for the type.
- Show Call Hierarchy Shift+Alt+H - Show all calls from or to a function.
- Go to Symbol in File - Ctrl+Shift+O
- Go to Symbol in Workspace - Ctrl+T

