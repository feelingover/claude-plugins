# GitHub 操作の手順（REST）

クラウド環境の GitHub プロキシは GraphQL を拒否するため、`gh pr view`・`gh pr list`・`gh pr checkout`・`gh pr comment` などは失敗する。`gh api` の REST ならクラウドでもローカルでも同じように動く。`{owner}/{repo}` は `gh` がカレントリポジトリから自動で埋める。`<...>` は実際の値に置き換える。

`gh` が無いか認証されていない環境で、GitHub の MCP ツールがあるなら、同じ内容をそのツールで行う。

## PR を探す・概要を取る

```bash
# 現在のブランチを head とするオープンな PR（一覧を見るときは select を外す）
gh api "repos/{owner}/{repo}/pulls?state=open&per_page=100" \
  --jq ".[] | select(.head.repo.full_name == .base.repo.full_name and .head.ref == \"$(git branch --show-current)\") | [.number, .title, .head.ref] | @tsv"

# 概要（head_repo と base_repo が違えば fork からの PR。head_repo が null なら fork が削除済み）
gh api "repos/{owner}/{repo}/pulls/<PR>" --jq '{number, title, body, html_url, state, merged, draft,
  base: .base.ref, head: .head.ref, head_sha: .head.sha,
  head_repo: .head.repo.full_name, base_repo: .base.repo.full_name}'
```

## 作業ツリーの準備

```bash
git status --porcelain            # 空なら現在のツリー、空でなければ別の worktree で作業する
git fetch origin "+refs/heads/<base>:refs/remotes/origin/<base>"
git fetch origin "+refs/heads/<head>:refs/remotes/origin/<head>"

# 現在のツリーが空のとき
git switch <head> 2>/dev/null || git switch -c <head> origin/<head>
git merge --ff-only origin/<head>

# 未コミットの変更があるとき
git worktree add --detach "<一時ディレクトリ>/pr-<PR>" origin/<head>
```

- fork の PR は `git fetch origin refs/pull/<PR>/head` のあと、`git worktree add --detach "<一時ディレクトリ>/pr-<PR>" FETCH_HEAD` で読むだけにする
- `--ff-only` が失敗したら、ローカルに未push の別コミットがある。消さずに worktree の方で作業する
- worktree のパスがすでに使われていたら、未push の修正が残っているかもしれないので消さず、`pr-<PR>-2` のように空いているパスで作る
- 終わったら `git rev-parse HEAD` が概要の `head_sha` と一致することを確かめる
- 差分は `git diff origin/<base>...HEAD` で取る。`no merge base` と出たら shallow clone なので `git fetch --unshallow origin` してからやり直す
- 作った worktree は Step 6 でも使うので、CI 待ちの暫定ではない最終の判定を出してから `git worktree remove` で片付ける。未push のコミットが残っていれば消さずに残し（消すとたどれなくなる）、その場所を最終報告に書く

## push

```bash
git push origin HEAD:refs/heads/<head>
```

- リモートが進んでいて拒否されたら、`git fetch` して `git merge --no-edit origin/<head>` で取り込み、テストを通してから push し直す。コンフリクトの正しい解決が明らかでなければ `git merge --abort` して残件にする。取り込んだ変更は未レビューなので、レビュー済み SHA は動かさず、Step 5 で自分の修正と一緒にレビューする
- ネットワークエラーなら間隔を空けて最大4回まで再試行する
- 403 など権限による拒否は再試行も迂回もしない。別のブランチや別の PR に逃がさず、残件として報告する

## head が進んだとき

最新の head がレビュー済み SHA と一致しないときに、未レビューの分だけをレビューする手順。始める前に、この PR 用の作業ツリー（head ブランチを開いているツリーか、PR 用に作った worktree）にいることを確かめる。違うツリーにいるか worktree が無ければ、下のコマンドは実行せず「作業ツリーの準備」からやり直す（無関係なブランチに PR の head を取り込まないため）。

```bash
git fetch origin "+refs/heads/<base>:refs/remotes/origin/<base>"
git fetch origin "+refs/heads/<head>:refs/remotes/origin/<head>"
# 先に、取得した最新 head で範囲を決める（手元の HEAD で見ると、force push されていても古いコミットのまま判定してしまう）
git merge-base --is-ancestor <レビュー済みSHA> origin/<head> && echo 追加分だけ || echo 全体
git merge --ff-only origin/<head>     # 作業ツリーを最新の head に合わせる
git rev-parse HEAD origin/<head>      # 2つが一致してからレビューを始める
```

- fork の PR は `git fetch origin refs/pull/<PR>/head` で取得し、`origin/<head>` を `FETCH_HEAD` に読み替える
- `--ff-only` が失敗したとき、または成功しても HEAD が `origin/<head>` と一致しないとき（head が巻き戻された、手元に未push のコミットがある）は、手元のコミットは消さず、「作業ツリーの準備」の要領で最新の head から新しい worktree を作って続ける。未push の修正が手元に残るなら、注意点に書く
- 「追加分だけ」なら、`perspectives.md` の「再レビューの指示」に従って増えた差分をレビューする
- 「全体」（force push で履歴が書き換わった、レビュー済み SHA が不明・手元に無い）なら、Step 1 からレビューし直す。書き換えで修正が消えていることがあるので、「修正済み」の指摘は前回のチェックを引き継がず、今のコードで確かめる

## PR の状態

```bash
gh api "repos/{owner}/{repo}/pulls/<PR>" --jq '{state, merged, draft, mergeable, mergeable_state, head_sha: .head.sha}'

# CI（Checks と、旧来の commit status の両方を見る）。<head_sha> は上で取った値を使う
gh api "repos/{owner}/{repo}/commits/<head_sha>/check-runs?per_page=100" --paginate \
  --jq '.check_runs[] | [.name, .status, .conclusion, .details_url] | @tsv'
gh api "repos/{owner}/{repo}/commits/<head_sha>/status" --jq '{total_count, state, statuses: [.statuses[] | {context, state}]}'

# レビュー（古い順に並ぶ）
gh api "repos/{owner}/{repo}/pulls/<PR>/reviews?per_page=100" --paginate --jq '.[] | [.user.login, .state, .submitted_at] | @tsv'
```

| 見るもの | 読み方 |
|------|------|
| コンフリクト | `mergeable` が `false` か `mergeable_state` が `dirty` ならあり。`mergeable` が `null` なら GitHub が計算中なので、数秒待って1回だけ取り直し、それでも `null` なら不明とする |
| CI | `conclusion` が `failure`・`timed_out`・`cancelled`・`action_required`・`startup_failure` なら失敗、`status` が `completed` 以外なら実行中。commit status は `total_count` が 0 なら「なし」とみなす（0件でも `state` は `pending` になる）。1件以上なら `failure`・`error` は失敗、`pending` は実行中。push 直後は CI がまだ登録されていないことがあるので、CI 設定があるのに0件なら実行中とみなす |
| レビュー | レビュアーごとに、`COMMENTED` を除いた最新の状態を見る。誰かが `CHANGES_REQUESTED` のままなら変更要求あり |
| 必須の承認・チェック | `mergeable_state` が `blocked` なら不足、`behind` なら base の取り込みが必要（どちらも ⚠️） |

失敗した GitHub Actions のログは、`details_url` の `/job/` の後ろの数字を使って `gh api "repos/{owner}/{repo}/actions/jobs/<job_id>/logs"` で取る。
