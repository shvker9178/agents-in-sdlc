---
title: "実世界での開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成したアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を体験します。エージェントを使い、変更の計画、コードの作成、動作のテスト、pull request のレビュー、作業の管理を反復的に行います。

## シナリオ

ボードゲームを開発者向けテーマでクラウドファンディングする架空の企業 Tailspin Toys の新しい開発者になったものとして進めます。チームのバックログは GitHub Issues に登録済みで、フィルターやページネーションなどの機能改善、アクセシビリティやコーディング標準などの品質改善を選択できます。

## 環境を選択する

GitHub Copilot は作業環境を問いません。構築に使用する環境を選択してください。各ワークショップは独自のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェントアシスタントを使用します。Plan モードと Autopilot モード、instructions、skills、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを使って作業します。

### [GitHub Copilot app][app]

デスクトップ app でエージェントセッションを並列実行し、セッションモードを切り替え、Canvas で共同作業し、GitHub Issues と pull request を管理します。

### [GitHub Copilot クラウドエージェント][cloud]

GitHub Issues を非同期エージェントに割り当てます。作業をガイドし、進行状況を監視し、エージェントが作成する pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespacesで GitHub Copilot を使用します。エディターを離れずに、Copilot Chat の agent mode、MCP サーバー、カスタムエージェントを操作します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
