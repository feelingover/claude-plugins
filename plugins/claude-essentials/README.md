# Claude Essentials Plugin

Claude Code用の便利なスキルのコレクション。

## 含まれるスキル

| スキル | 説明 |
|--------|------|
| **twelve-factor-review** | Laravel/PHPコードのTwelve-Factor App準拠レビュー |
| **merge-readiness** | 観点別サブエージェントでPRを並列レビューし、指摘をPRコメントのチェックリストにして解決・マージ可否判定まで行う |

## インストール方法

```bash
# マーケットプレイスを追加
/plugin marketplace add feelingover/claude-plugins

# プラグインをインストール
/plugin install claude-essentials
```

## 使い方

スラッシュコマンドで呼び出すか、「12-Factorレビューして」「マージして良いか判断して」のように依頼します：

```bash
/twelve-factor-review
/merge-readiness 123   # PR番号を省略すると現在のブランチのPRが対象です
```

## 2.0.0 で削除したエージェント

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
