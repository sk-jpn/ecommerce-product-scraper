# AGENTS.md

## 開発開始前の必須手順（全開発エージェント共通）

すべての開発エージェント（ChatGPT / Codex / Gemini Task / Antigravity / Claude Code）は、作業開始前に以下を実施すること。

1. 実際の制御端末、リポジトリルート、ブランチ、`HEAD`、`git status`（未追跡ファイルを含む）を確認する。ユーザーや他エージェントの未完了作業は破棄しない。
2. 対象の正規リモート（`origin`）から最新状態を取得する。通常の実行環境で通信できる場合は `git fetch origin` を実行し、ローカルと `origin/main` の差分を照合する。
3. サンドボックス等で GitHub 接続が制限される場合は、ユーザー認可済み Desktop Commander（DC）を開発端末（MacBook 15 等）に向け、まず `git ls-remote origin refs/heads/main` で実測する。必要かつ許可された場合のみ、その開発 clone 上で `git fetch origin` を実行する（`fetch` は Git メタデータを更新するため本番リポジトリでは実行しない。不明な端末・実行パスへ書き込まない）。
4. 実測した最新リモート SHA と開発側の `origin/main` を比較し、最新コミットを取得できたことを確認する（`ls-remote` の SHA 確認のみや古い参照を根拠に開始しない）。
5. 作業ツリーがクリーンかつ未 push の独自コミットがなく behind のみであれば、開発側の `main` を `ff-only` で最新化する。ahead・diverged・dirty・別エージェント実行中の場合は勝手に統合せず、安全な独立ブランチまたは Git worktree で対応するかユーザーへ報告する。
6. 同時開発時はタスクごとにブランチまたは Git worktree を分離する。リリース時のみ各プロジェクトの既存ルールと承認手順に従い、検証済み変更をローカル `main` に統合する。
7. リモート接続不可の場合は停止し、最新化の手動引継ぎを依頼する。`origin` 未設定のリポジトリでは未設定を明記し、正本を捏造したり `origin` を勝手に作成しない。
8. DC にも通常の認可と安全境界を適用し、ポリシー拒否は回避せず報告する。

禁止事項：
- `git reset --hard` による既存作業の消去
- 強制 push（`git push --force` / `--force-with-lease`）
- 他エージェントの未完了作業の上書き
- 本番稼働用リポジトリの直接編集

### ルールの共有先

| エージェント | 設定先 |
|---|---|
| Codex | `AGENTS.md` |
| Gemini Task | `AGENTS.md`（必読）＋ `GEMINI.md` |
| Antigravity | 共通ルールから `AGENTS.md` を参照 |
| ChatGPT | 保存メモリ＋`AGENTS.md` |
