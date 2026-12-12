# PR の分割と作業記録

[English](https://github.com/tfsugjp/skills/wiki/stacked-pr-tracking)

[#132](https://github.com/tfsugjp/skills/issues/132) · [#133](https://github.com/tfsugjp/skills/issues/133) · [#134](https://github.com/tfsugjp/skills/issues/134) · [#135](https://github.com/tfsugjp/skills/issues/135) · [#136](https://github.com/tfsugjp/skills/issues/136)

## 目的と方針

レビュー対象を絞るため、設計・ADR、実装とテスト、利用者向け文書を依存順に分ける。GitHub では stacked PR を、Azure Repos では親のソースを子のターゲットにする構成を使う。各 PR と Issue または Work Item の関連を検証し、未完了の親を閉じない。

作業項目、自動テスト、手動テストを本文で分ける。作業項目ごとに検証してコミットし、確認済みの項目をチェックしてコミット ID とテスト結果をコメントする。検証だけなら対象のコミットを参照する。履歴変更時は対応関係と結果を再確認する。task.md は明示指定時のみ扱う。

常時読み込む指示には原則と作業段階ごとの参照先だけを残す。実装開始・再開と進捗記録には `github-work-tracking` または `azure-devops-work-tracking` を使い、計画・Wiki・PR の手順は必要な段階で読む。共通部分の文字数、クライアント固有の指示、スキル参照の整合性を確認する。

## 実装順と検証

1. GitHub の Issue と PR の検証を更新し、一時リポジトリで記録と後片付けを確認する。
2. Azure Boards、Repos、Wiki のリンクと対象ブランチ変更手順を照合する。
3. 共通ルールと初期化テンプレートを揃え、プラグイン検証と回帰テストを行う。
4. 日英のガイドと変更履歴を照合する。

## PR スタック #141

| レビュー・マージ順 | 対象 | Issue | PR | 作業ブランチ | マージ先 | 依存先 |
|---|---|---|---|---|---|---|
| 1 | GitHub | [#133](https://github.com/tfsugjp/skills/issues/133) | [#137](https://github.com/tfsugjp/skills/pull/137) | `codex/133-github-stack` | `main` | — |
| 2 | Azure DevOps | [#134](https://github.com/tfsugjp/skills/issues/134) | [#138](https://github.com/tfsugjp/skills/pull/138) | `codex/134-azure-stack` | `codex/133-github-stack` | #137 |
| 3 | 共通ルール | [#135](https://github.com/tfsugjp/skills/issues/135) | [#139](https://github.com/tfsugjp/skills/pull/139) | `codex/135-shared-policy` | `codex/134-azure-stack` | #138 |
| 4 | 日英文書 | [#136](https://github.com/tfsugjp/skills/issues/136) | [#140](https://github.com/tfsugjp/skills/pull/140) | `codex/136-workflow-docs` | `codex/135-shared-policy` | #139 |
