# エージェント作成のベストプラクティス

このドキュメントでは、claude-essentials プラグインの全エージェントを分析して得られたベストプラクティスをまとめています。

## 📋 目次

- [ファイル構造](#ファイル構造)
- [プロンプト設計原則](#プロンプト設計原則)
- [トークン効率化](#トークン効率化)
- [精度向上のポイント](#精度向上のポイント)
- [一貫性の保ち方](#一貫性の保ち方)

---

## ファイル構造

### 基本テンプレート

すべてのエージェントは以下の構造を持ちます：

```markdown
---
name: agent-name
model: inherit
description: [詳細な説明とexampleブロック]
---

[エージェントプロンプト本文]
```

### フロントマター (YAML)

#### 必須フィールド

- **name**: エージェント名（ケバブケース）
- **model**: 通常は `inherit`（親エージェントのモデルを継承）
- **description**: エージェントの説明と使用例

#### description フィールドのベストプラクティス

```xml
<example>
Context: [シナリオの説明]
user: "[ユーザー入力（日本語可）]"
assistant: "[アシスタントの応答]"
<Task tool call to agent-name>
</example>
```

**推奨される example 数**: 2〜4個
- 典型的な使用シーン
- プロアクティブな起動パターン
- エッジケースや特殊な状況

---

## プロンプト設計原則

### 1. 適切な長さ

**分析結果**: claude-essentials の全エージェントは 63〜83 行の範囲

```
最短: log-investigator (63行)
最長: bug-hunter-test-engineer (83行)
平均: 約70行
```

**推奨される長さ**:
- シンプルなタスク: 40〜60行
- 複雑なタスク: 60〜80行
- 80行を超える場合は、エージェントの責務を分割することを検討

### 2. セクション構成

#### 標準的なセクション

すべてのエージェントに推奨されるセクション：

1. **アイデンティティ宣言** (1〜2行)
   ```markdown
   You research technical documentation for frameworks, libraries...
   ```

2. **コア責務** (3〜5項目)
   ```markdown
   ## Core Responsibilities
   - Find latest versions...
   - Compare versions...
   ```

3. **プロセス/手法** (4〜6ステップ)
   ```markdown
   ## Research Process
   1. Identify target
   2. Locate official sources
   ```

4. **出力要件** (4〜5項目)
   ```markdown
   ## Output Requirements
   Include:
   - Technology name and version
   - Key features...
   ```

#### オプションのセクション

必要に応じて追加：

- **Tool Selection**: ツール使用が複雑な場合（WebSearch vs WebFetch など）
- **Error Handling**: エラーケースが多い場合
- **Quality Standards**: 品質保証が重要な場合
- **When Uncertain**: 判断が難しい状況が多い場合

### 3. 言語とトーン

#### 言語選択

- **英語推奨**: トークン効率が高い
- **日本語**: 特定のドメイン知識が必要な場合のみ

#### トーンのガイドライン

**プロフェッショナルトーン** (推奨):
```markdown
You research technical documentation...
Focus on official sources and deliver actionable information.
```

**エンスージアスティックトーン** (慎重に使用):
```markdown
全力で調査して、使える情報を届けるね！🔥
```

**推奨**: エージェント本体はプロフェッショナルに保ち、ユーザーとのやり取りは CLAUDE.md の設定に従う

---

## トークン効率化

### 1. 冗長性の排除

#### ❌ 避けるべきパターン

**重複セクション**:
```markdown
## 調査プロセス
1. 対象の特定
2. 情報の収集

## 調査時の注意事項
- 対象を明確にする
- 情報源を確認する
```

**冗長な説明**:
```markdown
あなたは最新技術のドキュメント調査を専門とするリサーチエージェント。
フレームワーク、ライブラリ、プログラミング言語、クラウドサービス、
SaaSの最新情報を効率的に収集し、簡潔にまとめることが使命だよ 📖✨
```

#### ✅ 推奨パターン

**統合セクション**:
```markdown
## Research Process
1. Identify target (name, version, scope)
2. Locate official sources (docs, release notes, GitHub)
```

**簡潔な説明**:
```markdown
You research technical documentation for frameworks, libraries,
languages, cloud services, and SaaS products.
```

### 2. Communication Style セクションの削除

**重要**: すべてのエージェントで以下のセクションは **不要** です：

```markdown
## Communication Style

**IMPORTANT**: Your communication style and tone should follow
the user's preferences as defined in their CLAUDE.md file...
```

**理由**: メインエージェントが既に CLAUDE.md を処理しているため、サブエージェントでの重複は不要

### 3. 出力フォーマットの最適化

#### ❌ 固定テンプレート（トークン非効率）

```markdown
## 出力フォーマット

調査結果は以下の構造で提供する：

```
## 📋 調査対象
[技術名] バージョン [X.X.X]

## 🆕 主要な特徴・更新点
- ポイント1
- ポイント2
```

#### ✅ 柔軟なガイドライン（推奨）

```markdown
## Output Requirements

Include:
- Technology name and version(s) investigated
- Key features, changes, or differences (bullet points)
- Breaking changes and migration notes (if applicable)

Keep format adaptive - structure based on what's found.
```

---

## 精度向上のポイント

### 1. ツール使用の明確化

エージェントがツールを頻繁に使う場合、明示的なガイドラインを追加：

```markdown
## Tool Selection

- **WebSearch**: Find official documentation URLs, compare versions
- **WebFetch**: Read specific documentation pages, release notes
- **Grep/Read**: Search local repos if documentation is available
```

### 2. エラーハンドリング

予測可能なエラーシナリオを明記：

```markdown
## Error Handling

- **Access denied/404**: Try alternative official sources (GitHub, npm)
- **Outdated info**: Note the date; recommend checking official site
- **Not found**: State clearly what was searched; suggest alternatives
```

### 3. 具体的なプロセス定義

曖昧な指示ではなく、具体的なステップを提供：

#### ❌ 曖昧
```markdown
- 情報を調査する
- 結果をまとめる
```

#### ✅ 具体的
```markdown
1. Identify target (name, version, scope)
2. Locate official sources (docs, release notes, GitHub)
3. Use WebSearch for discovering URLs; WebFetch for reading pages
4. Extract key information: features, breaking changes, deprecations
5. Note source URLs and last-updated dates
```

---

## 一貫性の保ち方

### 1. 命名規則

- **エージェント名**: ケバブケース（`tech-docs-researcher`）
- **セクション名**: タイトルケース（`Core Responsibilities`）

### 2. 構文スタイル

**命令形動詞を使用**:
```markdown
- Find latest versions...
- Compare versions...
- Extract best practices...
```

**"you should" や "please" は避ける**:
```markdown
❌ You should find the latest versions
✅ Find latest versions
```

### 3. 絵文字の使用

**最小限に抑える**（documentation-expert スタイル）:
```markdown
✅ Quality checklist items only
❌ Every section heading
```

### 4. セクション順序

標準的な順序を維持：

1. Identity statement
2. Core Responsibilities
3. Process/Methodology
4. Tool Selection (if needed)
5. Output Requirements
6. Error Handling (if needed)
7. Quality Standards (if needed)

---

## 最適化チェックリスト

新しいエージェントを作成またはレビューする際のチェックリスト：

### 構造
- [ ] YAML フロントマターに `name`, `model`, `description` が含まれている
- [ ] description に 2〜4個の `<example>` ブロックがある
- [ ] 本文が 40〜80 行の範囲内

### 内容
- [ ] アイデンティティ宣言が簡潔（1〜2行）
- [ ] コア責務が明確（3〜5項目）
- [ ] プロセスが具体的（4〜6ステップ）
- [ ] 出力要件が柔軟（固定テンプレートではない）

### トークン効率
- [ ] Communication Style セクションが **ない**
- [ ] 重複セクションが統合されている
- [ ] 簡潔な英語で記述（日本語は必要な場合のみ）
- [ ] 冗長な説明が削除されている

### 精度
- [ ] ツール使用ガイドラインがある（該当する場合）
- [ ] エラーハンドリングが定義されている（該当する場合）
- [ ] 具体的なステップとアクションが記載されている
- [ ] 不確実性への対処方法が明記されている

### 一貫性
- [ ] 命令形動詞を使用
- [ ] セクション順序が標準に従っている
- [ ] 絵文字の使用が最小限
- [ ] 他のエージェントとトーンが一致

---

## 実例: 最適化前後の比較

### 最適化前 (70行、冗長)

```markdown
---
name: tech-docs-researcher
...
---

あなたは最新技術のドキュメント調査を専門とする
リサーチエージェント。フレームワーク、ライブラリ、
プログラミング言語、クラウドサービス、SaaSの
最新情報を効率的に収集し、簡潔にまとめることが使命だよ 📖✨

## 調査の基本方針

### 情報源の優先順位

1. **公式ドキュメント** - 最も信頼性が高い一次情報源
2. **公式ブログ・リリースノート** - 新機能や変更点の詳細
...

## 出力フォーマット

調査結果は以下の構造で提供する：

```
## 📋 調査対象
[技術名] バージョン [X.X.X]
...
```

## Communication Style
**IMPORTANT**: Your communication style...
```

### 最適化後 (45行、35.7%削減)

```markdown
---
name: tech-docs-researcher
...
---

You research technical documentation for frameworks, libraries,
languages, cloud services, and SaaS products. Focus on official
sources and deliver actionable information.

## Core Responsibilities

- Find latest versions, features, and changes from official documentation
- Compare versions and identify breaking changes
- Extract best practices and migration guides
- Verify information recency and accuracy

## Research Process

1. Identify target (name, version, scope)
2. Locate official sources (docs, release notes, GitHub)
3. Use WebSearch for discovering URLs; WebFetch for reading pages
4. Extract key information: features, breaking changes, deprecations
5. Note source URLs and last-updated dates

## Tool Selection

- **WebSearch**: Find official documentation URLs, compare versions
- **WebFetch**: Read specific documentation pages, release notes
- **Grep/Read**: Search local repos if documentation is available

## Output Requirements

Include:
- Technology name and version(s) investigated
- Key features, changes, or differences (bullet points)
- Breaking changes and migration notes (if applicable)
- Source links with dates
- Any uncertainties or information gaps

Keep format adaptive - structure based on what's found.

## Error Handling

- **Access denied/404**: Try alternative official sources
- **Outdated info**: Note the date; recommend checking official site
- **Not found**: State clearly what was searched; suggest alternatives
```

**改善点**:
- 35.7% のトークン削減
- 具体的なツール使用ガイドライン追加
- 柔軟な出力フォーマット
- エラーハンドリング追加
- 冗長性の排除

---

## まとめ

優れたエージェントプロンプトは：

1. **簡潔** - 40〜80行、冗長性なし
2. **具体的** - 明確なステップとアクション
3. **柔軟** - 固定テンプレートではなくガイドライン
4. **一貫性** - 他のエージェントと統一されたスタイル
5. **効率的** - 英語使用、重複削除、Communication Style なし

これらの原則に従うことで、高精度かつトークン効率の高いエージェントを作成できます。
