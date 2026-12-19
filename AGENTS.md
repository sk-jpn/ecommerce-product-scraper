# AGENTS.md

## 開発開始前の必須手順（全開発エージェント共通）

すべての開発エージェント（ChatGPT / Codex / Gemini Task / Antigravity / Claude Code）は、作業開始前に以下を実施すること。

1. `git status` で未コミット変更を確認する。
2. `git fetch origin` で最新のリモート状態を取得する。
3. ローカルと `origin/main` の差分を確認する。
4. 最新の `origin/main` を基準として開発を開始する。
5. 未コミット変更や未pushコミットが存在する場合は、消失させず、既存作業を保護すること。
6. 同時開発時はタスクごとにブランチまたは Git worktree を分離すること。
7. GitHub への接続が制限されている場合は、ローカルランナー経由で最新状態を確認すること。
8. 最新状態を確認できない場合は、その旨を明示し、古いコードを前提とした修正・デプロイを行わない。

禁止事項：
- `git reset --hard` による既存作業の消去
- 強制 push（`git push --force` / `--force-with-lease`）
- 他エージェントの未完了作業の上書き
- 本番稼働用リポジトリの直接編集

### ルールの共有先

| エージェント | 設定先 |
|---|---|
| Codex | `AGENTS.md` |
| Gemini Task | `AGENTS.md` を作業開始時に必読指定 |
| Antigravity | 共通ルールから `AGENTS.md` を参照 |
| ChatGPT | 保存メモリ＋`AGENTS.md` |
| ローカルランナー | プログラムによる強制検証（古いコミットからのデプロイ拒否） |
