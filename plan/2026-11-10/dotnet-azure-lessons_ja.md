# .NET / Azure 教訓プラグイン

[English](https://github.com/tfsugjp/skills/wiki/dotnet-azure-lessons)

## 概要

過去のエージェントセッションで繰り返し受けた訂正を、.NET・Azure・PowerShell 開発で確認できるルールにした `dotnet-azure-lessons` プラグインを追加します。11 個の skill（工程で読み込まれる 9 個と、状況で読み込まれる 2 個）と、読み取り専用のレビューエージェントで、同じ誤りの再発を防ぎます。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #107](https://github.com/tfsugjp/skills/issues/107) |
| 子 | [Issue #108](https://github.com/tfsugjp/skills/issues/108) |
| 子 | [Issue #109](https://github.com/tfsugjp/skills/issues/109) |
| 子 | [Issue #110](https://github.com/tfsugjp/skills/issues/110) |
| 子 | [Issue #111](https://github.com/tfsugjp/skills/issues/111) |

## 背景

- 17 プロジェクトのエージェントセッションから、やり直しの依頼、ユーザーの訂正、reviewer・Copilot・Codex の指摘を抽出しました。重複をまとめると約 70 件です。
- さらに別のワークステーションの Claude Code と Codex のセッション（13 プロジェクト）と照合しました。外部待機の上限、fork PR とリリースの設定、パッケージのインストール確認、ユーザーの環境と同じコマンドでの確認、チェックリストの同期、スタック PR の付け替え、ユーザーが保留した範囲の尊重を追加し、履歴と矛盾するルールを修正し、スキル間で重複していたルールを 1 か所にまとめました。
- その後、macOS ワークステーションの Claude Code のセッション（13 プロジェクトディレクトリ、約 115 セッション。この端末の Codex 履歴は読んでいません）と照合しました。macOS での作業と、エージェントセッションが原因で失敗するコマンドを扱う 2 個の状況別 skill を追加しました。副作用の前の検証、仮説と確定した原因の区別、テストフレームワークの移行、付随ファイルと画像の確認、ランナーの費用、push 前のリモート確認のルールも追加し、完了チェックリストをルールごとの確認方法に置き換えました。
- 多かったのは、レビュースレッドと Issue の扱い（約 20 件）、UI と実機での確認、ドキュメントの更新漏れ、CI/CD のシークレットと対象プラットフォーム、Visual Studio Remote UI のバインディングです。
- ビルドやフェイクサーバーでのテストが通った時点で完了と報告し、その後に実 CLI や Experimental instance で不具合が見つかる例が多くありました。

## 設計

- 配置: 新しいプラグイン `plugins/dotnet-azure-lessons/` を、Claude/Copilot と Codex のマーケットプレイスに登録します。skill は MIT ライセンスのため英語で書き、計画書には日本語訳を付けます。
- 読み込まれる工程または状況で分けた skill:

| Skill | 読み込まれる場面 |
|---|---|
| `dotnet-architecture-design` | .NET / Azure のアーキテクチャ、ADR、対応バージョンを設計・改定するとき |
| `dotnet-coding` | 非同期 RPC、通知、コレクション、解析、CLI の C# を書くとき |
| `vs-extension-remote-ui` | VisualStudio.Extensibility の Remote UI の ViewModel や XAML を編集するとき |
| `powershell-scripting` | フィルター、ファイル出力、ツール検出を行う PowerShell スクリプトを書くとき |
| `dotnet-debugging` | 障害、CI の失敗、テストと異なる挙動を調査するとき |
| `dotnet-testing` | テストを書くとき、または変更が検証済みかを判断するとき |
| `dotnet-documentation` | コードに合わせて README、セットアップ手順、XML ドキュメント、Wiki を編集するとき |
| `dotnet-ci-cd` | GitHub Actions や Azure Pipelines の定義とパッケージングを編集するとき |
| `pr-issue-workflow` | レビュースレッド、コミット、push、マージ、Issue のクローズを扱うとき |
| `dotnet-macos-development` | macOS や Apple silicon で .NET / Azure プロジェクトをビルド、テスト、パッケージング、デバッグするとき |
| `agent-sandbox-troubleshooting` | エージェントセッション内のコマンドが、権限、sandbox、資格情報のエラーで失敗したとき |

- 各 SKILL.md には、使う場面を示す description、使わない場面（`windows-shell-safety`、`github-pull-request`、`github-plan-issues`、`azure-devops-pipelines`、`project-documentation`、`nuget-validate`、`native-container-cli` への引き渡し）、ルールを書きます。すべてのルールに確認方法と理由を付け、末尾に「完了を報告する前に該当する確認方法を点検する」という 1 行を置きます。完了チェックリストはルールの言い直しだったため、置きません。skill 間の参照は、番号ではなくルールの見出しで示します。
- すべてのコマンドで守るべきルール（たとえば権限ルールに一致するコマンドの形）は、skill が発動するかどうかに依存できません。`agent-sandbox-troubleshooting` は失敗した後の切り分けを扱い、常時守るコマンドのルールはユーザーまたはリポジトリのエージェント向け指示に置きます。
- エージェント `dotnet-lessons-reviewer.agent.md`: 差分に当てはまる skill を選び、各ルールの確認方法で差分を点検し、ファイルを編集せずに指摘を報告します。
- 抽出元セッションのプロジェクト名、ホスト名、ドメイン、URL は一般化し、公開しません。

## 実装フェーズ

1. 設計とコーディングの skill（#108）。
2. 検証系の skill（#109）。
3. PR/Issue 運用の skill とレビューエージェント（#110）。
4. マニフェスト、マーケットプレイス登録、リポジトリ文書（#111）。

## 検証

- `python3 scripts/validate_marketplaces.py` が成功する。
- プラグインのディレクトリで URL とプライベートなホスト名を検索し、何も見つからない。
- 各 skill の description に、工程または発動のきっかけになる症状と、固有の語を書き、使わない場面に隣接する skill を書くことで、1 つのプロンプトですべての skill が読み込まれないようにする。
- 完了と報告する前に、レビューエージェントで差分を確認する。
