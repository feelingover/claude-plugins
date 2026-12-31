# メモリの場所

上から順に確かめ、最初に当てはまったものを使う。どれにも当てはまらなければ「見つからない場合」へ。

## 1. クラウドのスレッド: メモリ用ツール

`mcp__memory__memory_list` と `mcp__memory__memory_read` があれば使う（遅延読み込みなら `ToolSearch` で読み込む）。

1. `memory_list` を引数なしで呼び、フォルダの一覧と説明を見る
2. プロジェクトのメモリと説明されているフォルダを対象にする（例: `/channel_private/`）。`/account/` のような個人のメモリは、プロジェクトのものではないので読まない
3. `path_prefix` を指定して全件を列挙し（続きがあれば `cursor` で最後まで）、1件ずつ `memory_read` で読む

会話に埋め込まれた `MEMORY.md` の写しは古いことがあるので、必ずツールで読み直す。

## 2. CLI: ローカルの自動メモリ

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

自動メモリがオフでも、保存済みのファイルがあれば対象にする。`autoMemoryDirectory` は複数のプロジェクトで共有されていることがあるので、別のリポジトリの項目が混ざっていないか注意する。

## 見つからない場合

ディレクトリやフォルダが無い、空、または読み取りを拒否されたら、次を報告して終了する。

- 確かめた場所と、それぞれの結果
- 場所を知っていれば、パスを添えてもう一度実行してほしいこと

名前が似た別プロジェクトのディレクトリを代わりに使わない。`CLAUDE.md` や Git の履歴から、メモリの内容を推測しない。
