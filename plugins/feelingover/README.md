# feelingover プラグイン

Claude Code用の個人スキル集。

## 含まれるスキル

| スキル | 説明 |
|--------|------|
| **twelve-factor-review** | Laravel/PHPコードのTwelve-Factor App準拠レビュー |
| **merge-readiness** | 観点別サブエージェントでPRを並列レビューし、指摘の修正・push・再レビュー・マージ可否判定まで自律的に行う（クラウド環境対応） |
| **memory-audit** | メモリを棚卸しし、恒久的な知識を `CLAUDE.md` に昇格させるドラフトPRを作る。ローカルのセッションではプロジェクトへの引き継ぎ文も出力（手動起動のみ、クラウド環境対応） |

## インストール方法

```bash
# マーケットプレイスを追加
/plugin marketplace add feelingover/claude-plugins

# プラグインをインストール
/plugin install feelingover@feelingover-plugins
```

## 使い方

スラッシュコマンドで呼び出すか、「12-Factorレビューして」「マージして良いか判断して」のように依頼します（`memory-audit` はスラッシュコマンドのみ）：

```bash
/feelingover:twelve-factor-review
/feelingover:merge-readiness 123   # PR番号を省略すると現在のブランチのPRが対象です
/feelingover:merge-readiness 123 --review-only   # コードを変更せず、指摘と判定だけ
/feelingover:memory-audit   # 対象リポジトリの中で実行します
```

## 2.2.1 での変更

`memory-audit` が、Claude Code の「cloud memory for local sessions」に対応しました。ローカルのセッションでは、ローカルのファイルか、アカウントに移ったメモリのどちらか1つを正本に決めて読みます。メモリを読めないときは、古いローカルのファイルで代用せず、「0件」と区別して報告します。

## 2.2.0 での変更

`memory-audit` を追加しました。メモリの各項目を「昇格・残す・削除候補・要確認」に分類して表で報告し、昇格分だけを `CLAUDE.md` に反映するドラフトPRを作ります。クラウドのスレッドではプロジェクトのメモリ、CLIではローカルの自動メモリが対象です。CLIで動かしたときは、「残す」の項目を、プロジェクトのスレッドにそのまま貼れる引き継ぎ文にもまとめます（リポジトリにはコミットしません）。メモリの編集・削除とマージは行いません。

## 2.1.1 での変更

`merge-readiness` は、レビューし終えたコミットが PR の最新 head と一致するときだけ「✅ マージ OK」を出すようになりました。レビュー後に push があれば増えた分を自動で再レビューし（2回まで）、追いつかなければ「⚠️ マージ要確認」にします。どのコミットを見た判定かは PR コメントに載ります。

## 2.1.0 での変更

`merge-readiness` が、対応方針とコミット・push の確認で止まらなくなりました。起動すると、PR の head ブランチへ修正を push するところまで進みます。仕様の判断や戻しにくい変更など、人にしか決められない指摘だけを「🙋 要判断」として最後にまとめて報告します。マージはこれまで通り行いません。

## 2.0.0 での変更

### プラグイン名

`claude-essentials` から `feelingover` に変わりました。インストール済みの環境では、次を実行すると新しい名前に移行します。

```bash
/plugin marketplace update feelingover-plugins
/plugin install feelingover@feelingover-plugins
```

プロジェクトスコープやローカルスコープに入れていた場合は、旧名のプラグインが残ることがあります。そのプロジェクトのディレクトリで、シェルから次を実行してください（ローカルスコープなら `project` を `local` に読み替え）。

```bash
claude plugin install feelingover@feelingover-plugins --scope project
claude plugin uninstall claude-essentials@feelingover-plugins --scope project
```

### 削除したエージェント

Claude Code 本体の機能で足りるようになったため、6つのエージェントを削除しました。代わりに次を使ってください。

| 削除したエージェント | 代わりに使うもの |
|-------------|------|
| code-security-reviewer | `/code-review`、`/security-review`、`/simplify` |
| bug-hunter-test-engineer | そのまま「テスト書いて」と依頼。動作確認は `/verify` |
| documentation-expert | そのまま「ドキュメント書いて」と依頼 |
| log-investigator | そのまま「ログを調べて」と依頼。ログが大量なら「サブエージェントで」と添える |
| tech-docs-researcher | そのまま「調べて」と依頼。深く調べるなら `/deep-research` |
| ux-interface-designer | `/design`、またはそのまま依頼 |

## ライセンス

MIT
