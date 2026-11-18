# .NET ミューテーションテスト プラグイン

[English](https://github.com/tfsugjp/skills/wiki/dotnet-mutation-testing)

## 概要

.NET の利用側リポジトリにある既存の MSTest 単体テストに対して、Stryker.NET によるミューテーションテストを実行する `dotnet-mutation-testing` プラグインを追加します。通常の単体テストと共存させ、ビルドやテストのたびではなく、プルリクエストを作成する直前に 1 回だけ実行します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #113](https://github.com/tfsugjp/skills/issues/113) |
| サブ Issue | [Issue #114](https://github.com/tfsugjp/skills/issues/114) |
| サブ Issue | [Issue #115](https://github.com/tfsugjp/skills/issues/115) |
| サブ Issue | [Issue #116](https://github.com/tfsugjp/skills/issues/116) |
| サブ Issue | [Issue #117](https://github.com/tfsugjp/skills/issues/117) |

## 背景

ミューテーションテストは、単体テストが振る舞いの変化をどれだけ検出できるかを測ります。Stryker.NET はコードに小さな変更（ミュータント）を加えてテストを再実行し、生き残ったミュータントはアサーションの不足や弱さを示します。手法は [Microsoft Learn のミューテーションテスト](https://learn.microsoft.com/dotnet/core/testing/mutation-testing) に従います。

ミューテーションテストは多数のミュータントごとにテストを再実行するため、通常のテストよりはるかに遅くなります。Microsoft Learn の `PriceCalculator` サンプルを MSTest 4、net11、Stryker.NET 5.1.0 で試作したところ、小さなクラス 1 つで約 1 分半かかりました。ビルドのたびに実行するのは無駄で、プルリクエストごとに変更コードへ 1 回実行すれば有用な結果が得られます。

## 設計

- **独立したプラグイン。** `dotnet-azure-lessons` は工程別のルール集であり、ミューテーションテストは補助ツールとテンプレートを伴う手順なので、別プラグインにします。`dotnet-testing` と `pr-issue-workflow` からは、利用可能な場合に参照します。
- **固定したローカルツール。** `dotnet-stryker` はリポジトリのローカルツールマニフェストで固定し、既存の `.config/dotnet-tools.json` があればそれを使います。グローバルにはインストールしません。固定する前に `nuget-validate` でバージョンを検証します。
- **設定。** ルートの `stryker-config.json` に `thresholds`、生成コード（`*.Designer.cs`、`Migrations`）を除外する `mutate`、`stryker-config.json` を対象とする `since.ignore-changes-in` を記述します。PR のベースブランチはファイルに保存せず、`git fetch` の後に `--since:origin/<base>` で渡します。`StrykerOutput/` は `.gitignore` に追加します。利用側リポジトリにファイルを追加する前にユーザーに確認します。
- **ランナーの判定。** `global.json` はカレントディレクトリから解決されるため、VSTest と Microsoft.Testing.Platform（MTP）のどちらのモードかをリポジトリのルートで判定します。両モードとも検証済みです。
- **差分モードと全件実行への切り替わり。** 差分モードは変更コードだけを対象にし、未コミットの変更も含みます。テストプロジェクト内の C# 以外のファイル（`global.json` や `.csproj` など）が変更されると、Stryker はすべてのミュータントをテストします。補助ツールはこの切り替わりを検出して停止し、ユーザーに確認します。また実行時間の上限を設けます。
- **結果。** JSON レポートを固定の `--output` パスに出力します。補助ツールは Survived と NoCoverage のミュータント（ファイル、行、変異の種類、置換内容）を一覧にし、エージェントはリスクの高い生存ミュータントを検出する MSTest テストを提案します。スコア 100% は目指しません。合否は `thresholds.break` による Stryker の exit code だけで判定します。
- **毎回は実行しない。** `dotnet test`、pre-commit フック、毎回のビルドを行う CI には組み込みません。任意の CI テンプレートは `workflow_dispatch` と、ドラフトでない PR に対する `pull_request: types: [opened, reopened, ready_for_review]` を使い、`fetch-depth: 0` を指定します。Azure Pipelines 版は手動実行とし、`base` パラメーターに PR のターゲットブランチを指定します。どちらも補助ツールのコピー（`eng/mutation-run.cs`）を実行するので、CI でも全件実行への切り替わりでの停止、実行時間の上限、ランナーの判定が働きます。ベースブランチ名は検証済みの環境変数で渡し、スクリプトの本文には直接埋め込みません。
- **補助ツール。** 単一ファイルの C# アプリ（`dotnet run <file>.cs -- ...`）にして、利用側の .NET リポジトリにほかのランタイムを必要としないようにします。リポジトリのパスではなく、スキルのディレクトリから解決します。

## 実装フェーズ

1. スキルと補助ツール `mutation-run.cs` を追加します（Issue #114）。
2. 任意の GitHub Actions と Azure Pipelines のテンプレートを追加します（Issue #115）。
3. 両マーケットプレースに登録し、README、CHANGELOG、AGENTS.md、`docs/plan` を英語と日本語で更新します（Issue #116）。
4. `dotnet-azure-lessons` に相互参照を追加し、バージョンを上げて CHANGELOG に記録します（Issue #117）。

## 検証

- `SKILL.md` のすべてのコマンドを MSTest サンプルで実行します。全件実行、差分実行、しきい値割れ（exit code 2）、全件実行への切り替わりの検出、VSTest と MTP の両モード、生存ミュータントの要約を確認します。
- `scripts/validate_marketplaces.py` を実行し、英語と日本語の整合性を確認します。
- 実行できなかった確認は、失敗とは分けて報告します。
