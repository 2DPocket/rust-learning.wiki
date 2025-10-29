# 引数で受け取った変数を使用しない場合

第一引数の`hwnd`を使用しない場合、ワーニングになるので
`_hwnd`と先頭に`_`を付けると、ワーニングにならない。
```rust
fn overlay_window_paint(_hwnd: HWND, graphics: *mut GpGraphics) 
```

# Some(ref mut ...) VS as_mut()
```rust
if let Some(auto_clicker) = app_state.auto_clicker.as_mut() 
```

```rust
if let Some(ref mut auto_clicker) = app_state.auto_clicker 
```
### 結論
if let Some(auto_clicker) = app_state.auto_clicker.as_mut() の方が、現在のRustコミュニティではより一般的で推奨される書き方です。

### 解説
どちらの書き方も最終的に auto_clicker という名前で &mut AutoClicker 型の可変参照を取得でき、機能的には同じです。しかし、思想と可読性の面で違いがあります。

#### if let Some(auto_clicker) = app_state.auto_clicker.as_mut()
- Option<T> 型が持つ as_mut() メソッドを明示的に呼び出しています。
- as_mut() は &mut Option<T> を Option<&mut T> に変換するメソッドです。
- コードを読む人は「Option の中身を可変参照として借りたいのだな」と意図を直接的に理解できます。
- メソッドチェーンなど、他の Option のメソッドと組み合わせやすく、一貫性があります。
- Rustの公式ドキュメントや多くのクレートで標準的に使われているイディオム（慣用句）です。

#### if let Some(ref mut auto_clicker) = app_state.auto_clicker
- こちらはパターンマッチの ref mut という束縛（binding）機能を使っています。
- app_state.auto_clicker の中身が Some であった場合に、その中身への可変参照を auto_clicker という変数に束縛します。
- ref や ref mut はパターンマッチの強力な機能ですが、このケースでは as_mut() ほど意図が直接的ではないと感じる開発者もいます。
- より複雑なパターンマッチの中では非常に便利ですが、単純に Option の中身を借りたいだけであれば as_mut() の方がシンプルです。
