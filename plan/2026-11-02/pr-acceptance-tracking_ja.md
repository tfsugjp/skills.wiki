# PR の受け入れ基準と追跡リンク

[English](https://github.com/tfsugjp/skills/wiki/pr-acceptance-tracking)

## 概要

GitHub と Azure DevOps のプルリクエストを作成・更新する際、受け入れ基準と追跡リンクを正確に維持します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #103](https://github.com/tfsugjp/skills/issues/103) |
| 子 Issue | [Issue #104](https://github.com/tfsugjp/skills/issues/104) |
| 子 Issue | [Issue #105](https://github.com/tfsugjp/skills/issues/105) |

## 背景

PR を関連付けても、検証済みの受け入れ基準にチェックが付かないことがあります。各基準の達成は証拠に基づいて判断します。

## 設計

既存の PR スキルと Azure Boards への引き継ぎを改良します。関連する Issue または Work Item を読み、各基準を実装・検証の証拠と照合し、達成が確認されたチェック項目だけを更新して保存結果を読み戻します。未達成・未確認の基準と無関係な内容は保持します。PR の関連付けを確認します。チェック項目の更新は Issue のクローズや Work Item の状態遷移を許可するものではありません。

GitHub Issue の詳細が長い場合や、よりリッチな記録が必要な場合は、調査・設計・計画や図などの補足資料を Issue Artifacts として添付します。Issue 本文には要約と受け入れ基準を残して Artifact にリンクし、承認済みの Wiki 登録も継続します。Artifact の作成や検証ができない場合は、黙って省略せず必要な作業が未完了であると報告します。

## 実装段階

1. GitHub PR の受け入れ基準と Issue の関連付け手順を更新します。
2. Azure Repos と Boards の Work Item 基準および PR 関連付け手順を更新します。
3. 対象のミラー、日英ドキュメント、メタデータを同期します。
4. GitHub Issue の作成・更新と受け入れ基準確認に Artifact の作成、発見、更新、検証を組み込みます。

## 検証

スキルのメタデータとリポジトリの検証を実行し、一部達成、証拠不足、複数の追跡項目を含むケースを分離環境で確認します。静的・模擬検証と実サービスでの検証を区別します。
