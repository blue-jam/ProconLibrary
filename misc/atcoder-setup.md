# AtCoder 環境のセットアップ (atcoder-tools + VS Code)

このライブラリを使い、`atcoder-tools gen` でコンテストの雛形を作って VS Code でテスト・デバッグ・提出する手順です。

リポジトリで管理している設定ファイルは、他のマシンでも使っているので**書き換えません**。マシンごとの違いは、リポジトリの外に置くコピーで吸収します。

| リポジトリのファイル (そのまま) | 自分のマシンで編集するコピー |
| --- | --- |
| `.atcodertools.toml` | `~/.atcodertools.toml` |
| `misc/tasks.json` | `~/atcoder-workspace/.vscode/tasks.json` |
| `misc/launch.json` | `~/atcoder-workspace/.vscode/launch.json` |
| `bin/bundle-copy` | `~/.local/bin/bundle-copy` |

以下は macOS (Apple Silicon)、Homebrew の GCC 15、python.org 版の Python 3.12 を前提にしています。リポジトリは `~/ProconLibrary` にある想定です。別の場所に置いている場合は、本文の `ProconLibrary` のパスをすべて読み替えてください。

## 1. ツールを入れる

```bash
brew install gcc
python3 -m pip install --user atcoder-tools online-judge-verify-helper
```

`online-judge-verify-helper` は、提出用コードを1ファイルにまとめる `oj-bundle` のために入れます。

コマンドは `~/Library/Python/3.12/bin` に入るので、`~/.zshenv` に PATH を追加して、ターミナルを開き直します。

```bash
export PATH="$HOME/Library/Python/3.12/bin:$PATH"
```

`atcoder-tools` を `acc` で呼びたい場合は、`~/.zshrc` に alias を追加します。alias は対話シェルでだけ有効なので、`tasks.json` では `atcoder-tools` のまま使います。

```bash
alias acc='atcoder-tools'
```

AtCoder Library (ACL) を取得します。

```bash
cd ~/ProconLibrary
git submodule update --init
```

サブモジュールが空のままだと、ACL が見つからないか、`CPLUS_INCLUDE_PATH` 上にある別のコピー (古い版の可能性があります) が使われます。

## 2. atcoder-tools の設定

atcoder-tools が自動で読むのは `~/.atcodertools.toml` です。リポジトリの設定をコピーします。

```bash
cp -i ~/ProconLibrary/.atcodertools.toml ~/.atcodertools.toml
```

コピーした `~/.atcodertools.toml` の次の3か所を変更します。`compile_only_when_diff_detected` は `[compiler]` と `[tester]` の両方にあります。

```toml
[compiler]
compile_command='g++-15 -std=c++23 -O2 -Wno-cpp -I"$HOME/ProconLibrary" -o main main.cpp'
compile_only_when_diff_detected=false

[tester]
compile_only_when_diff_detected=false
```

変更の理由は次のとおりです。

- macOS の `g++` は Apple clang です。`.zshrc` などの alias は atcoder-tools には効かないので、`g++-15` と直接指定します。
- テンプレートが `#include "misc/template.hpp"` を使うので、`-I` でリポジトリを指定しないとコンパイルできません。
- `compile_only_when_diff_detected=true` のままだと、デバッグビルドで作った `main` がそのままテストされます。ヘッダだけを直した場合も再コンパイルされません。

ほかによく変える項目です。

| 項目 | 内容 |
| --- | --- |
| `template_file` | 雛形のテンプレート。既定は `~/ProconLibrary/misc/main.cpp.jinja` |
| `workspace_dir` | 問題フォルダを作る場所。変える場合は、この文書の `~/atcoder-workspace` も読み替える |
| `skip_existing_problems` | `true` なら、すでにある問題フォルダは上書きしない |
| `timeout_adjustment` | ローカル実行の制限時間にかける倍率 |

自分専用のテンプレートを使いたいときは、`main.cpp.jinja` をリポジトリの外にコピーして、`template_file` をコピー先にします。

## 3. 雛形を作る

```bash
atcoder-tools gen abc086
```

`~/atcoder-workspace/abc086/A/` のように、問題ごとに `main.cpp`、サンプル入出力、`metadata.json` ができます。

初回は `REVEL_SESSION` の入力を求められます。ブラウザで AtCoder にログインし、開発者ツールの Cookie 一覧から値をコピーして貼り付けてください。セッションは `~/.local/share/atcoder-tools/cookie.txt` に保存されます。この値はパスワードと同じように扱ってください。

過去問だけなら、`atcoder-tools gen abc086 --without-login` でログインなしでも作れます。

## 4. VS Code の設定

拡張機能は次の2つを入れます。

- C/C++ (`ms-vscode.cpptools`)
- CodeLLDB (`vadimcn.vscode-lldb`)

設定は `~/atcoder-workspace/.vscode/` に置きます。VS Code では**ライブラリではなく `~/atcoder-workspace` を開いて**ください。

```bash
mkdir -p ~/atcoder-workspace/.vscode
cp -i ~/ProconLibrary/misc/tasks.json ~/ProconLibrary/misc/launch.json ~/atcoder-workspace/.vscode/
open -a "Visual Studio Code" ~/atcoder-workspace
```

`launch.json` はコピーしたままで使います。

### tasks.json

コピーした `tasks.json` を次の内容に置き換えます。元のファイルとの違いは、設定ファイルと `bundle-copy` の場所、デバッグビルドの `-I` です。

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "atcoder-tools test",
            "type": "shell",
            "command": "atcoder-tools",
            "args": ["test", "--dir", "${fileDirname}", "--config", "${userHome}/.atcodertools.toml"],
            "group": { "kind": "test", "isDefault": true },
            "presentation": { "reveal": "always", "panel": "shared", "clear": true },
            "problemMatcher": []
        },
        {
            "label": "copy generated code",
            "type": "shell",
            "command": "${userHome}/.local/bin/bundle-copy",
            "args": ["${fileDirname}"],
            "group": { "kind": "build", "isDefault": true },
            "presentation": { "reveal": "silent", "panel": "shared" },
            "problemMatcher": []
        },
        {
            "label": "build for debug",
            "type": "shell",
            "command": "g++-15",
            "args": [
                "-g",
                "-D_GLIBCXX_DEBUG",
                "-std=c++23",
                "-Wno-cpp",
                "-I${userHome}/ProconLibrary",
                "-o",
                "${fileDirname}/main",
                "${fileDirname}/main.cpp"
            ],
            "problemMatcher": "$gcc",
            "presentation": { "reveal": "silent", "panel": "shared" }
        }
    ]
}
```

### c_cpp_properties.json (補完とエラー表示)

`~/atcoder-workspace/.vscode/c_cpp_properties.json` を新しく作ります。

```json
{
    "version": 4,
    "configurations": [
        {
            "name": "Mac",
            "compilerPath": "/opt/homebrew/bin/g++-15",
            "cppStandard": "c++23",
            "intelliSenseMode": "macos-gcc-arm64",
            "includePath": ["${workspaceFolder}/**", "${env:HOME}/ProconLibrary"]
        }
    ]
}
```

### 提出用コピーのスクリプト

`bin/bundle-copy` には特定のマシンのパスが書かれているので、自分用のスクリプトを作ります。

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/bundle-copy <<'EOF'
#!/bin/bash
set -euo pipefail

DIR="${1:-.}"
CXX=g++-15 "$HOME/Library/Python/3.12/bin/oj-bundle" -I "$HOME/ProconLibrary" "${DIR}/main.cpp" | pbcopy
echo "Bundled code copied to clipboard."
EOF
chmod +x ~/.local/bin/bundle-copy
```

`CXX=g++-15` を付けないと、`oj-bundle` は Apple clang を見つけて `A fake g++ is detected` で失敗します。

## 5. コンテスト中の使い方

問題フォルダの `main.cpp` を開いた状態で操作します。

| やりたいこと | 操作 |
| --- | --- |
| サンプルをテストする | コマンドパレット (`Cmd+Shift+P`) → `Tasks: Run Test Task` |
| デバッグする | ブレークポイントを置いて `F5`。標準入力は、ターミナルにサンプルを貼り付ける |
| 提出用コードをコピーする | `Cmd+Shift+B`。AtCoder の提出欄に貼り付ける |

テストをキーで実行したい場合は、`keybindings.json` に次を追加します。

```json
{ "key": "ctrl+alt+t", "command": "workbench.action.tasks.test" }
```

ターミナルからは `atcoder-tools test -d ~/atcoder-workspace/abc086/A` で同じテストを実行できます。

## 6. ライブラリを使う

`main.cpp` でヘッダを include すると、提出用コピーの際に中身が展開されます。

```cpp
#include "misc/template.hpp"

const ll INF = 1LL << 60;
#include "graph/dijkstra.hpp"
```

`bellman`、`dijkstra`、`dinitz`、`edmondskarp`、`fordfulkerson`、`maordering` は `INF` を定義していないので、上のように include より前で定義してください。

## 困ったとき

| 症状 | 確認すること |
| --- | --- |
| `'misc/template.hpp' file not found` | `~/.atcodertools.toml` の `compile_command` に `g++-15` と `-I` があるか |
| `atcoder-tools: command not found` | `~/.zshenv` の PATH。追加後は VS Code を終了して起動し直す |
| `'INF' was not declared` | include より前で `INF` を定義しているか |
| 修正がテストに反映されない | `compile_only_when_diff_detected` が2か所とも `false` か |
| `bits/stdc++.h` の警告が大量に出る | `CPLUS_INCLUDE_PATH` に自作の `bits/stdc++.h` がないか |
| 複数テストケース形式の問題で雛形がおかしい | `main.cpp.jinja` はこの形式に対応していないので、`main` のループは手で書く |
