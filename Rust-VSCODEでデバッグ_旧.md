やはり、デバックはCodeLLBDがよい。下記は覚え書きとして残しておく。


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
<img width="2946" height="349" alt="image" src="https://github.com/user-attachments/assets/044c79aa-e242-44d1-a590-03b972c3ab99" />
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
<img width="2136" height="301" alt="image" src="https://github.com/user-attachments/assets/1b12ae78-4656-46ef-98cc-634a28a45c10" />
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
<img width="667" height="782" alt="image" src="https://github.com/user-attachments/assets/c202f9dd-381c-43c3-a366-8c8a6f55c0ae" />

`rust: cargo build`を選択
<img width="576" height="124" alt="image" src="https://github.com/user-attachments/assets/e64c3ba3-005f-42a3-9db0-b7e4d0d2046e" />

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
<img width="1526" height="1049" alt="image" src="https://github.com/user-attachments/assets/2839ac96-2f59-48d1-a0c1-b9e8c25d14ea" />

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
<img width="1089" height="224" alt="image" src="https://github.com/user-attachments/assets/7ccae467-9dfb-4b26-b4a2-1e7a29340f07" />


## インラインのDebugコマンド

<img width="422" height="278" alt="image" src="https://github.com/user-attachments/assets/a32a40e4-3594-4ed2-a56b-4a5e7314c8fe" />
の時にコンパイラがLLDBが起動される。

C/C++にしたい。
<img width="1773" height="1194" alt="image" src="https://github.com/user-attachments/assets/f027141d-8d52-48c7-86a2-9389ad2118f3" />



以上！！！
