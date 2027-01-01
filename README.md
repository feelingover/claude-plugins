# Claude Plugins Marketplace

Claude Code用のスキルを配布するMarketplaceリポジトリ。

## インストール

```bash
# マーケットプレイスを追加
/plugin marketplace add feelingover/claude-plugins

# プラグインをインストール
/plugin install feelingover@feelingover-plugins
```

## 含まれるプラグイン

### feelingover

個人用のスキル集。

| スキル | 説明 |
|--------|------|
| twelve-factor-review | Laravel/PHPコードのTwelve-Factor App準拠レビュー |
| merge-readiness | PRを多観点で並列レビューし、指摘の修正・pushからマージ可否判定まで自律的に実行。進み具合はPRコメントのチェックリストで可視化 |
| memory-audit | メモリを棚卸しし、恒久的な知識を `CLAUDE.md` に昇格させるドラフトPRを作成。ローカルのセッションではプロジェクトへの引き継ぎ文も出力（手動起動のみ） |

## 使い方

スラッシュコマンドで呼び出すか、「12-Factorレビューして」「マージして良いか判断して」のように依頼します（`memory-audit` はスラッシュコマンドのみ）：

```bash
/feelingover:twelve-factor-review
/feelingover:merge-readiness 123
/feelingover:memory-audit
```

## ディレクトリ構成

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json      # マーケットプレイス定義
├── plugins/
│   └── feelingover/          # プラグイン本体
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/           # スキル
│       └── README.md
└── README.md
```

## ライセンス

MIT
