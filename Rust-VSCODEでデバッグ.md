RustをWindow + CodeLLBDでデバックする方法

以前は、ツールチェイン`stable-x86_64-pc-windows-msvc`のほうが良い！と書いたが、`CodeLLBD`のほうがかなりよいのでこちらを採用。

なにが良いかは、デバックのブレークポイント停止中の変数値の確認が`CodeLLBD`のうほうが確実に表示される。

1. CodeLLBD VSCODEの拡張機能インストール
1. ツールチェインをx86_64-pc-windows-gnuに変更
1. MSYS2(gcc)のインストール
1. launch.jsonの設定追加

# CodeLLBD VSCODEの拡張機能インストール
[CodeLLBD](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)

# ツールチェインをx86_64-pc-windows-gnuに変更
`CodeLLBD`では、ツールチェインは`x86_64-pc-windows-gnu`を使用する。

### x86_64-pc-windows-gnuツールチェインをインストール
`x86_64-pc-windows-gnu`ツールチェインをインストールし、使用するように設定。
```console
rustup target add x86_64-pc-windows-gnu
rustup set default-host x86_64-pc-windows-gnu
rustup default stable-x86_64-pc-windows-gnu
```

# MSYS2のインストール
x86_64-pc-windows-gnuでは、クレートをコンパイルするためにMSYS2(gcc)の環境が必要。

インストール方法は [こちら](https://qiita.com/koyukitukimino/items/df76f7fdb8512920d75b)を参考にする。

[Installing the MinGW-w64 toolchain](https://code.visualstudio.com/docs/cpp/config-mingw#_installing-the-mingww64-toolchain)も参考になる。

インストールしたら、`C:\msys64\ucrt64\bin`のパスを通す。

# launch.jsonの設定追加
```json
        {
            "name": "Debug Rust LLDB",
            "type": "lldb",
            "request": "launch",
            "program": "${workspaceFolder}/target/debug/sample.exe",
            "preLaunchTask": "rust: cargo build",            
            "args": [],
            "cwd": "${workspaceFolder}",
            "console": "integratedTerminal",
            "sourceLanguages": ["rust"],
            "env": {
                "RUST_BACKTRACE": "1"
            }        
        },  
```


