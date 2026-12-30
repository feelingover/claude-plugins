# Claude Plugins Marketplace

Claude Code用のスキルを配布するMarketplaceリポジトリ。

## インストール

```bash
# マーケットプレイスを追加
/plugin marketplace add feelingover/claude-plugins

# プラグインをインストール
/plugin install claude-essentials
```

## 含まれるプラグイン

### claude-essentials

開発支援に役立つ2つのスキルを含むコレクション。

| スキル | 説明 |
|--------|------|
| twelve-factor-review | Laravel/PHPコードのTwelve-Factor App準拠レビュー |
| merge-readiness | PRを多観点で並列レビューし、PRコメントのチェックリストで指摘の解決状況を可視化してマージ可否を判定 |

## 使い方

スラッシュコマンドで呼び出すか、「12-Factorレビューして」「マージして良いか判断して」のように依頼します：

```bash
/twelve-factor-review
/merge-readiness 123
```

## ディレクトリ構成

```
claude-plugins/
├── .claude-plugin/
│   └── marketplace.json      # マーケットプレイス定義
├── plugins/
│   └── claude-essentials/    # プラグイン本体
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/           # スキル
│       └── README.md
└── README.md
```

## ライセンス

MIT
