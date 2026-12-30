---
name: merge-readiness
description: |
  PRをマージできる状態に持っていくスキル。観点別のサブエージェントで並列レビューし、指摘をPRコメントのチェックリストで可視化しながら、対応方針の確認 → 修正 → マージ可否判定までを一気通貫で行う。
  「マージして良いか判断して」「マージ準備できてる？」「PRをレビューして修正まで」「レビューして対応して」「レビューから修正まで一気に」「merge-readiness」などで使用する。
argument-hint: "[PR番号]"
---

# Merge Readiness

PRをマージできる状態に持っていくスキル。レビューは観点ごとのサブエージェントを並列で走らせて多面的に見る。指摘は **PRコメント上のチェックリスト** にして、解決の進み具合とマージまでの残件を可視化する（チェックリストは手段で、ゴールはマージ可否の判断）。

## 実行方針

- Step 3（対応方針の確認）と Step 5（コミット確認）以外では停止せず、次の Step へ連続して進む。スキルの完了は Step 6 の PR コメント最終更新時点
- 指摘の番号は `#N` ではなく「指摘N」と書く（`#N` は GitHub が Issue リンクに変換するため）
- センシティブ情報（シークレット・内部 URL 等）の具体値は PR コメントに書かず、カテゴリと問題の種類だけ書く
- **マージは実行しない**。最終判断はユーザーが行う

## Step 0: 対象 PR の特定

1. `$ARGUMENTS` の数値を PR 番号とする。無ければ `gh pr view --json number` で現在のブランチの PR を使い、それも無ければ `gh pr list` を見せてユーザーに選んでもらう
2. `gh pr view <PR> --json number,title,body,baseRefName,headRefName,isCrossRepository,files,url` で概要を取得する
3. `TaskCreate` で Step 1〜6 のタスクを作り、各 Step の開始・完了時に `TaskUpdate` する

## Step 1: 観点別の並列レビュー

[`references/perspectives.md`](references/perspectives.md) の観点ごとに、`Agent` ツール（`subagent_type: general-purpose`）を **1メッセージで並列に** 起動する。

- 起動する観点: correctness / security / design / tests は常に、project-rules は `CLAUDE.md` か `.claude/rules/` があるときだけ
- 各サブエージェントには PR 番号・観点の説明・出力フォーマットを渡し、diff の取得（`gh pr diff <PR>`）と周辺コードの読み込みはサブエージェント側で行わせる（メインのコンテキストを節約するため）

## Step 2: 指摘の統合と PR コメント投稿

1. 同じ PR に既存の `<!-- merge-readiness -->` コメントがあれば読み込み、[`references/comment-format.md`](references/comment-format.md) の「再実行時の扱い」に従って前回の状態を引き継ぐ
2. 全観点の結果を統合する。同じ箇所・同じ問題の指摘は1件にまとめ、観点タグを併記する（例: `[correctness][tests]`）
3. 重大度順（🔴 → 🟡 → 🔵）に並べ、「指摘1」から番号を振る
4. [`references/comment-format.md`](references/comment-format.md) のテンプレートで、全指摘を未チェック（`- [ ]`・⏳ 未決定）にしたコメントを作り、同ファイルの「投稿・更新手順」で PR に投稿する
5. 会話上にも件数と内訳（重大度別・観点別）を報告する

指摘が0件なら Step 3〜5 を飛ばして Step 6 へ進む。

## Step 3: 対応方針の確認

`AskUserQuestion` で重大度順に最大4件ずつ方針を確認し、全件決まるまで繰り返す。選択肢は次を基本とする。

| 選択肢 | 意味 | チェックリスト |
|--------|------|---------------|
| 修正する | この PR で直す | 修正後に `[x]` |
| 仕様なのでそのまま | 意図した実装で変更不要 | すぐ `[x]`（理由を添える） |
| 別タスクで対応する | 別 Issue / 別 PR で扱う | `[ ]` のまま |
| この PR では対応しない | スコープ外として見送る | `[ ]` のまま |

決まったら、チェックリストの対応欄を更新してコメントを PATCH する。

## Step 4: 修正の実装

「修正する」が0件ならこの Step を飛ばす。

1. 修正前に、現在のブランチが PR の `headRefName` と一致し、未コミットの変更が無いことを確かめる。満たさなければ `gh pr checkout <PR>` を提案してユーザーに確認する
2. 「修正する」の指摘を重大度順に1件ずつ直す。**1件直すたびに** チェックリストを `[x]`・✅ 修正済み（未push）に更新して PATCH する
3. 全件直したら、プロジェクトのテスト・リント（`CLAUDE.md`・`package.json`・`Makefile`・`pyproject.toml` 等から特定する）を実行する。失敗したら原因の修正を直すか取り消し、取り消した指摘は「この PR では対応しない」（理由: 検証を通らなかった）に戻す

## Step 5: コミット＆プッシュの確認

`git status` で修正が残っていれば、`AskUserQuestion` でコミット＆プッシュするか確認する。

- する: 修正したファイルだけをステージングし（`git add -A` は使わない）、慣習的コミットメッセージでコミットして `git push origin HEAD` する（`isCrossRepository` が true の fork PR は、`gh pr checkout` が設定した push 先へ `git push` する）。チェックリストの ✅ 修正済みにコミット SHA（先頭7桁）を追記する
- しない: ✅ 修正済み（未push）のまま残す

## Step 6: マージ可否判定と最終更新

`gh pr view <PR> --json isDraft,mergeable,reviewDecision,statusCheckRollup` で PR の最新状態を取り直し、未チェック（`[ ]`）で残った指摘の重大度と合わせて判定する。`mergeable` が `UNKNOWN` なら GitHub が計算中なので、少し待って1回だけ取り直す。

上から順に見て、最初に当てはまったものを判定とする。

| 判定 | 条件（いずれか） |
|------|------|
| ❌ マージ NG | 🔴 が残っている / CI が失敗している / コンフリクトしている（`CONFLICTING`） / 変更要求が出ている（`CHANGES_REQUESTED`） |
| ⚠️ マージ要確認 | 🟡 が残っている / 修正が未push / CI が実行中 / 必須レビューが未承認（`REVIEW_REQUIRED`） / ドラフト / `mergeable` が `UNKNOWN` のまま |
| ✅ マージ OK | 上記のどれにも当てはまらない（🔵 だけ残っていてもよい） |

CI の完了は待たずに、その時点の状態で判定して注意点に書く。

変更が docs・テスト・`.claude/` などコード以外だけなら、🔴 が残っていても本番リスクが無ければ ⚠️ に緩めてよい（理由を注意点に書く）。

判定・サマリー・注意点・モデルIDをコメントに反映して最終 PATCH し、会話上で PR コメントの URL と判定を報告して完了とする。
