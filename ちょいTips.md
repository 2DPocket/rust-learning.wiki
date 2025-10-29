# 引数で受け取った変数を使用しない場合

第一引数の`hwnd`を使用しない場合、ワーニングになるので
`_hwnd`と先頭に`_`を付けると、ワーニングにならない。
```rust
fn overlay_window_paint(_hwnd: HWND, graphics: *mut GpGraphics) 
```

