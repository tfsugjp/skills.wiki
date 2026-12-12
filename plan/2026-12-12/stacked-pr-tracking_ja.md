# PR の分割と作業記録

[English](https://github.com/tfsugjp/skills/wiki/stacked-pr-tracking)

[#132](https://github.com/tfsugjp/skills/issues/132) · [#133](https://github.com/tfsugjp/skills/issues/133) · [#134](https://github.com/tfsugjp/skills/issues/134) · [#135](https://github.com/tfsugjp/skills/issues/135) · [#136](https://github.com/tfsugjp/skills/issues/136)

## 目的と方針

レビュー対象を絞るため、設計・ADR、実装とテスト、利用者向け文書を依存順に分ける。GitHub では stacked PR を、Azure Repos では親のソースを子のターゲットにする構成を使う。各 PR と Issue または Work Item の関連を検証し、未完了の親を閉じない。

作業項目、自動テスト、手動テストを本文で分ける。作業項目ごとに検証してコミットし、確認済みの項目をチェックしてコミット ID とテスト結果をコメントする。検証だけなら対象のコミットを参照する。履歴変更時は対応関係と結果を再確認する。task.md は明示指定時のみ扱う。

## 実装順と検証

1. GitHub の Issue と PR の検証を更新し、一時リポジトリで記録と後片付けを確認する。
2. Azure Boards、Repos、Wiki のリンクと対象ブランチ変更手順を照合する。
3. 共通ルールと初期化テンプレートを揃え、プラグイン検証と回帰テストを行う。
4. 日英のガイドと変更履歴を照合する。
