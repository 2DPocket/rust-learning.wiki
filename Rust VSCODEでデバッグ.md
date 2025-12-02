下記のCodeLLBDでデバック中の変数の値が表示されない件は、解決した。
[CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)の[Windows](https://github.com/vadimcn/codelldb/wiki/Windows)を見るとwindowsのRustupのデフォルトのtoolchainが`x86_64-pc-windows-msvc`らしい。このtoolchainではLLDBのフォーマットに一致しないために変数の値が表示されないらしい。toolchainを`x86_64-pc-windows-gnu`にすれば解決する。

## ツールチェインをx86_64-pc-windows-gnuに変更
[The rustup book](https://rust-lang.github.io/rustup/installation/windows.html)の手順に従う

```console
rustup set default-host x86_64-pc-windows-gnu
```
しかし、x86_64-pc-windows-gnuをインストールされていないとエラーになるので、その場合
```
rustup target add x86_64-pc-windows-gnu
```
でインストールする

これをやってもダメでした。
![image.png](https://image.docbase.io/uploads/b47cdb17-107a-420d-8ba3-acef407f6ad3.png =WxH)
ツールチェインが`msvc`を使っているようだ。。。

ツールチェインの状態を`rustup show`で確認。
```console
 rustup show

Default host: x86_64-pc-windows-gnu
rustup home:  C:\Users\yuji0\.rustup

installed targets for active toolchain
--------------------------------------

x86_64-pc-windows-gnu
x86_64-pc-windows-msvc

active toolchain
----------------

stable-x86_64-pc-windows-msvc (default)
rustc 1.82.0 (f6e511eec 2024-10-15)
```
active toolchainが`msvc`になっている、これを`gun`にする必要がある。
**なので、最終的に以下のコマンドを実行する必要がある**
```console
rustup target add x86_64-pc-windows-gnu
rustup set default-host x86_64-pc-windows-gnu

rustup default stable-x86_64-pc-windows-gnu
```
最後の
```console
rustup default stable-x86_64-pc-windows-gnu
```
でもし、`stable-x86_64-pc-windows-gnu`がインストールされていない場合は、自動にインストールされる。

インストールを個別にやるには
```console
rustup install stable-x86_64-pc-windows-gnu
もしくは
rustup toolchain install stable-x86_64-pc-windows-gnu
```

ツールチェインの状態を再度確認
```console
rustup show

Default host: x86_64-pc-windows-gnu
rustup home:  C:\Users\yuji0\.rustup

installed toolchains
--------------------

stable-x86_64-pc-windows-gnu (default)
stable-x86_64-pc-windows-msvc

active toolchain
----------------

stable-x86_64-pc-windows-gnu (default)
rustc 1.84.0 (9fc6b4312 2025-01-07)
```

### x86_64-pc-windows-msvcに戻す
```console
rustup set default-host x86_64-pc-windows-msvc
rustup default stable-x86_64-pc-windows-msvc
```

`stable-x86_64-pc-windows-gun`をアンインストールするなら
```console
rustup uninstall stable-x86_64-pc-windows-gnu
もしくは
rustup toolchain uninstall stable-x86_64-pc-windows-gnu
```

<mark>~~でも、やっぱりC/C++のほうがよさそう。。。~~</mark>C/C++だとメッセージがDebugConsoleに出力されるが、文字化けしてしまう。。。。[これで設定変更すればいいのか！！！](#printlnの結果がdebug-consoleに出力される)


## デバッグ
VSCodeでRustをデバッグしたら変だった。
![image.png](https://image.docbase.io/uploads/248ce96e-6a34-4fbd-8bba-bcf3c24fac6d.png =WxH)
ステップ実行で、変数の値を確認しようとしたら
```
{data_ptr:"hellosrc/main.rs", length:5}
```
となっている。。。。

今の環境はCodeLLDB拡張機能をつかっていた。
どうもWindowsだとCodeLLDBではダメっぽい。[C/C++拡張機能](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)でないとダメっぽい 
    https://stackoverflow.com/questions/70723735/cannot-debug-rust-in-visual-studio-code
且つ、cargoコマンドでデバックモードでbuildする必要があるようだ。

### launch.jsonの設定
```json
        {
            "name": "Debug Rust",
            "type": "cppvsdbg",
            "request": "launch",
            "program": "${workspaceFolder}/target/debug/fm.exe",
            "preLaunchTask": "rust: cargo build",            
            "args": [],
            "cwd": "${workspaceFolder}",
            "externalConsole": true,  // VSCODEの内部ターミナル（下段に表示されるやつ）だとTUIが正常に表示されない！！！！ので、trueにする。
        },        
```

ここで注意、
```json
            "preLaunchTask": "rust: cargo build",            
```
とcargoのbuildタスクを実行する必要がある。
で、事前にこのタスクを設定する必要がある。

`Configure Tasks..`を選択
![image.png](https://image.docbase.io/uploads/cf0aa53f-6e2c-4444-87e9-cf899996a84d.png =WxH)

`rust: cargo build`を選択
![image.png](https://image.docbase.io/uploads/36d13561-31a6-4dc1-9b85-6af2009dc2d5.png =WxH)

すると`tasks.json`ファイルが出来る。
そして、こここの`label`に書かれている値を`preLaunchTask`に設定する。
```json
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "cargo",
			"command": "build",
			"problemMatcher": [
				"$rustc"
			],
			"group": "build",
			"label": "rust: cargo build"
		}
	]
}
```
## println!の結果がdebug consoleに出力される
文字化けもする。。。
![image.png](https://image.docbase.io/uploads/bf226165-acce-4f0a-a824-f9fd2f9b3167.png =WxH)
`launch.json`の設定で`console`を追加するとterminalに出力されるようになる
```json:launch.json
        {
            "name": "Debug Rust",
            "type": "cppvsdbg",
            "request": "launch",
            "program": "${workspaceFolder}/target/debug/docbase.exe",
            "preLaunchTask": "rust: cargo build",      
            "args": [],
            "cwd": "${workspaceFolder}",
            "console": "integratedTerminal" // これ!!
        }        
```
![image.png](https://image.docbase.io/uploads/ec8211ed-3cfa-4f8c-8d4b-563e025ff095.png =WxH)


## インラインのDebugコマンド

![image.png](https://image.docbase.io/uploads/da7f5726-1fd7-4e92-aa14-9d99486fc828.png =WxH)
の時にコンパイラがLLDBが起動される。

C/C++にしたい。
![image.png](https://image.docbase.io/uploads/2d9fde56-9543-4baa-b913-3177fdb46a00.png =WxH)



以上！！！
