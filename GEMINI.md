# GEMINI.md

## 開発開始前の必須手順（全開発エージェント共通）

作業開始前に必ずルート `AGENTS.md` の「開発開始前の必須手順（全開発エージェント共通）」を読むこと。制御端末・ルート・ブランチ・`HEAD`・`git status`（未追跡含む）を確認し、通常環境では `git fetch origin`、GitHub 接続制限時は認可済み Desktop Commander（DC）で開発端末上の `git ls-remote origin refs/heads/main`（必要かつ許可された場合のみ開発 clone で `git fetch origin`）を実行して最新 `origin/main` を基準に作業する。既存作業の消去（`git reset --hard`）・強制 push・他エージェントの未完了作業の上書き・本番稼働用リポジトリの直接編集を禁止し、最新状態を確認できない場合は停止して手動引継ぎを依頼する。
