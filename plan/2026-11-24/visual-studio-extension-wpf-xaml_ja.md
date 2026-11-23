# Visual Studio 拡張機能と WPF XAML プラグイン

[English](https://github.com/tfsugjp/skills/wiki/visual-studio-extension-wpf-xaml)

## 概要

2つのプラグインを追加します。`visual-studio-extension` は `VisualStudio.Extensibility` と Remote UI による out-of-process の Visual Studio 拡張機能開発の知見を、`wpf-xaml` は WPF と Remote UI XAML の規則を収録します。元資料は特定プロジェクト向けの GitHub Copilot エージェント定義2つです。これをリポジトリの Rule / Check / Why 形式の再利用可能なスキルに変換します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #120](https://github.com/tfsugjp/skills/issues/120) |
| sub-issue | [Issue #121](https://github.com/tfsugjp/skills/issues/121) |
| sub-issue | [Issue #122](https://github.com/tfsugjp/skills/issues/122) |
| sub-issue | [Issue #123](https://github.com/tfsugjp/skills/issues/123) |
| sub-issue | [Issue #124](https://github.com/tfsugjp/skills/issues/124) |

## 背景

元のエージェント定義には、out-of-process の Visual Studio 拡張機能で実際に起きた失敗が記録されています。Extensibility SDK のアナライザーによるビルドエラー、旧 VSSDK プロパティ経由の F5 デプロイ、Experimental Instance に残った古い ID、Remote UI のバインドが何も言わずに失敗する問題、内側のコントロールにテーマが当たらない問題、終了時の競合です。ただし、そのままでは公開できませんでした。

- `name` フィールドのないエージェント定義で、ツール一覧が VS Code のツール名になっています。
- 1つの製品の発行者、VSIX ID、クラス、回帰テストの名前が書かれています。
- 重複したセクションがあり、いくつかの規則は互いに、または既存の `vs-extension-remote-ui` スキルと矛盾しています。

## 設計

- **2つのプラグイン。** `visual-studio-extension` 0.1.0 は Visual Studio 固有のスキルを収録します。`wpf-xaml` 0.1.0 は WPF の規則を収録し、WPF だけのプロジェクトでも単体で導入できるようにします。
- **visual-studio-extension のスキル。**
  - `vs-extensibility-project`: out-of-process 優先と in-process に戻す条件、コードによるコマンド定義、Extensibility SDK のビルドエラー、XAML の `EmbeddedResource` 化、テストプロジェクトの TFM、VSIX マニフェスト、オプション（設定）画面。
  - `vs-extension-deployment`: SDK が管理する F5、追加してはいけない旧 VSSDK プロパティ、LoaderLock MDA、承認ゲート付きの Experimental 重複 ID の掃除、パッケージ後の VSIX の検証、End-to-End のハッシュ比較。
  - `vs-extension-lifecycle`: 冪等な Dispose とワーカーの終了順序。
  - `vs-extension-remote-ui-theming`: `DynamicResource` による Visual Studio テーマキー、状態ごとの前景色と背景色の対、Visual Studio スタイルへのコントロールの載せ替え。
  - `vs-extension-oauth`: MSAL のパブリッククライアントによるサインイン。プロバイダーの設定値は認証が作業範囲に入るときだけ聞きます。
  - エージェント `vs-extension-reviewer`: 読み取り専用（`read`、`search`）。差分を該当するスキルに振り分け、参照先のスキルが導入されていなければそのことを報告します。
- **wpf-xaml スキル。** 適用判定（WPF と .NET MAUI、WinUI 3、UWP の区別）、MVVM、スレッド、仮想化、リソース、テーマ、アクセシビリティ。Remote UI での例外を明記します。
- **既存スキルが正本のまま。** `dotnet-azure-lessons/vs-extension-remote-ui` は Remote UI のバインド、選択、レイアウトの規則の正本のままにします。シリアライズの落とし穴と `CanContentScroll` / 仮想化のトレードオフを追加し、`dotnet-azure-lessons` を 0.1.2 にします。
- **プラグインをまたぐ参照は名前で。** 各プラグインは単体で導入でき、相対リンクはプラグインのルートを出られないため、関連スキルはプラグイン名とともに「導入されている場合」として名前で示します。
- **元資料からの改善。**
  - 製品固有の識別子を削除し、バージョンの固定値を「リポジトリで固定した TFM と SDK」に一般化します。
  - 重複している string-resources、テーマ、データコントラクトのセクションをそれぞれ1つの規則にまとめます。
  - 元資料自身が選択行を壊すと警告している、暗黙の `TextBlock` への前景色設定を削除します。
  - Remote UI では CommunityToolkit の `[RelayCommand]` が `IAsyncCommand` にならないこと、`[ObservableProperty]` のフィールドに `[property: DataMember]` が必要なことを明記します。
  - `StaticResource` の優先、`Freeze`、マージされたディクショナリが Remote UI の共有リソースには当てはまらないことを明記します。
  - テストフレームワークの選択などリポジトリの方針は例として扱います。
  - Microsoft Learn に記載のない主張には「observed in practice」と付けます。
  - Experimental Instance 全体のリセットには別の承認が必要、というゲートを維持します。

## 実装フェーズ

1. `visual-studio-extension` のスキルとレビューアーエージェントを追加します（Issue #121）。
2. `wpf-xaml` スキルを追加します（Issue #122）。
3. `vs-extension-remote-ui` を拡張し、`dotnet-azure-lessons` を 0.1.2 にします（Issue #123）。
4. 両プラグインを両方の marketplace に登録し、AGENTS.md、README、CHANGELOG、`docs/plan` を英語と日本語で更新します（Issue #124）。

## 検証

- `scripts/validate_marketplaces.py` を実行します。
- 新規・変更ファイルに元資料の製品固有の識別子が残っていないか検索します。
- レビューアーエージェントと AGENTS.md に書いたスキルがすべて存在することを確認します。
- API に関する主張を Microsoft Learn で確認し、「observed in practice」と付けたものを記録します。
- PR を作成する前にレビューアーエージェントで差分をレビューします。
