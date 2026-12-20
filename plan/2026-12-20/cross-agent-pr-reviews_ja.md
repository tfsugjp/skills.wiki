# PR 作成前の相互レビュー

[English](https://github.com/tfsugjp/skills/wiki/cross-agent-pr-reviews)

## 追跡

親 [#148](https://github.com/tfsugjp/skills/issues/148)、実装 [#149](https://github.com/tfsugjp/skills/issues/149)、統合 [#150](https://github.com/tfsugjp/skills/issues/150)。

## 設計

GitHub または Azure Repos の PR 作成前に実装担当を判定し、もう一方のエージェントへ読み取り専用レビューを依頼する。Claude Code は Codex のレビューコマンドを `--wait` 付きで使用する。Codex は設定済み Claude レビュー MCP を使用する。PR のベースから先端までの差分を文書も含めて確認し、再帰的な依頼を防ぐ。失敗や未導入は報告して対応をユーザーに確認する。指摘を評価し、必要な修正と最終差分の検証を行う。

## PR スタック

| 層 | Head | Base | Issue | 依存 |
|---|---|---|---|---|
| 共通スキルとテスト | codex/149-cross-agent-review | main | #149、[PR #151](https://github.com/tfsugjp/skills/pull/151) | なし |
| PR 手順統合 | codex/150-pr-review-integration-ready | codex/149-cross-agent-review | #150、[PR #152](https://github.com/tfsugjp/skills/pull/152) | #149 |

実行環境の選択、読み取り専用、失敗時の報告、両 PR 手順を検証する。実環境の連携も可能な範囲で確認する。
