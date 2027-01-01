# メモリの場所

メモリは「プロジェクトメモリ」「アカウントに移ったメモリ」「ローカルの自動メモリ」の3種類で、互いに別物。ツールの有無だけで種類を決めず、次の順で**正本を1つ**に決める。ほかの場所に残っていたものは件数だけを報告し、項目に混ぜない。

| 順 | 確かめること | 正本 |
|---|---|---|
| 1 | `memory_list` があり、プロジェクトのメモリと説明されたフォルダ（例: `/channel_private/`）がある | プロジェクトメモリ（§1） |
| 2 | `memory_list` があり、`/repos/<ID>/` のフォルダが1つだけあるか、セッションの指示でこのリポジトリ用と示されたフォルダがある | アカウントのメモリ（§1） |
| 3 | `memory_list` はあるが、1と2のどちらか決められない | 決めない。見えたパスを報告して止まる |
| 4 | `memory_list` が無く、ローカルにファイルがあり、移動の形跡が無い（§3） | ローカル（§2） |
| 5 | `memory_list` が無く、移動の形跡がある。またはメモリを使えないという通知がある | 読めない。「見つからない場合」へ |

`memory_list` か `memory_read` が失敗したら、ローカルのファイルで代用せず、「読めない」として報告する。

## 1. メモリ用ツール

`mcp__memory__memory_list` と `mcp__memory__memory_read` を使う（遅延読み込みなら `ToolSearch` で読み込む）。クラウドのスレッドだけでなく、クラウドメモリを有効にしたローカルのセッションにもある。

1. `memory_list` を引数なしで呼ぶ。環境によって、フォルダの一覧と説明が返る場合と、`/repos/<ID>/…` のようなファイルのパスが返る場合がある。後者は、パスの先頭からフォルダを読み取る。フォルダの説明が無いことを「見つからない」とみなさない。1件も返らなければ、セッションの指示でフォルダが示されているときだけ「0件」とし、それ以外は決めずに止まる
2. 上の表で対象のフォルダを1つ選ぶ。別のリポジトリのフォルダと、リポジトリを問わない個人のメモリ（`/account/` など）は読まない
3. 対象のフォルダの全件を列挙し（`path_prefix` や `cursor` は、ツールにあれば使い、続きを最後まで読む）、1件ずつ `memory_read` で読む。列挙した件数と読めた件数が合わなければ、報告に書く

会話に埋め込まれた `MEMORY.md` の写しは古いことがあるので、必ずツールで読み直す。

## 2. ローカルの自動メモリ

次の順でディレクトリを決め、`MEMORY.md` か `*.md` が実在することを確かめる。

1. セッションの指示に自動メモリのディレクトリが書かれていれば、そのパス
2. 設定の `autoMemoryDirectory`。優先順は、管理設定、`.claude/settings.local.json`、`.claude/settings.json`、`~/.claude/settings.json`（設定ファイル全体を表示せず、この値だけを取り出す）
3. 既定の場所 `~/.claude/projects/<project>/memory/`（`CLAUDE_CONFIG_DIR` があれば、`~/.claude` をその値に置き換える）。`<project>` は、メインの作業ツリーの絶対パスの英数字以外を `-` に置き換えたもの。`CLAUDE_CODE_PROJECT_DIR_NAME` と `CLAUDE_CONFIG_DIR` が両方あれば、前者の値を使う

```bash
common=$(git rev-parse --path-format=absolute --git-common-dir)   # worktree からでも、メイン側の .git を指す
root=$(dirname "$common")
name=$(printf '%s' "$root" | sed 's/[^A-Za-z0-9]/-/g')
[ -n "$CLAUDE_CONFIG_DIR" ] && [ -n "$CLAUDE_CODE_PROJECT_DIR_NAME" ] && name=$CLAUDE_CODE_PROJECT_DIR_NAME
ls -la "${CLAUDE_CONFIG_DIR:-$HOME/.claude}/projects/$name/memory/"
```

自動メモリがオフでも、移動の形跡が無ければ、保存済みのファイルを対象にする。`autoMemoryDirectory` は複数のプロジェクトで共有されていることがあるので、別のリポジトリの項目が混ざっていないか注意する。

## 3. 移動の形跡

クラウドメモリへ移ったフォルダには、`<設定ディレクトリ>/.cloud-memory-backups/<ハッシュ>/` に記録が残る。公式に説明の無い内部の形式なので、**止まるかどうかの判断にだけ**使い、中のファイルをメモリとして読まない。

```bash
# 上の続き。name は §2 で求めたもの。autoMemoryDirectory を使っている場合は判定できない
c="${CLAUDE_CONFIG_DIR:-$HOME/.claude}"
h=$(printf 'projects/%s/memory' "$name" | { sha256sum 2>/dev/null || shasum -a 256; } | cut -d' ' -f1)
if [ -d "$c/.cloud-memory-backups/$h" ]; then echo "記録あり"
elif [ -d "$c/.cloud-memory-backups" ]; then echo "このフォルダの記録なし（ほかのフォルダの記録はある）"
else echo "記録なし"; fi
```

クラウドメモリをオフに戻した後も、記録が残ることがある。`/memory` が「Memory for this folder: local files」と表示していることをユーザーが確かめたら、ローカルを正本にしてよい。

## 見つからない場合

次のどれかを区別して報告し、終了する。「読めない」を「0件」と書かない。

- **0件**: 正本を読めて、中身が空だった
- **見つからない**: 確かめた場所のどこにも無く、移動の形跡も無い
- **読めない**: ツールが失敗した、移動の形跡があるのにツールが無い、または読み取りを拒否された。`/memory` の表示を確かめることと、移動の後に `git init` したフォルダでは使えなくなる不具合報告（anthropics/claude-code#121459）があることを伝える

どの場合も、確かめた場所とそれぞれの結果を書く。見つからない場合は、場所を知っていれば、パスを添えてもう一度実行してほしいことも伝える。`.cloud-memory-backups/` の中は、パスを渡されても最新のメモとして扱わない。

名前が似た別プロジェクトのディレクトリを代わりに使わない。`CLAUDE.md` や Git の履歴から、メモリの内容を推測しない。
