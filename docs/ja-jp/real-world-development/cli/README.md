---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-06-30
description: "Copilot CLI のモード、カスタマイズ、MCP、pull request 自動化を学びながら、Tailspin Toys の変更を作成、検証、提供します。"
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** は、ターミナルで GitHub Copilot をエージェント型のコーディング アシスタントとして利用できるようにします。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続できます。すべてコマンド ラインから行えるため、グラフィカル エディターに切り替えずに作業の流れを保てます。

ワークショップは、次の一連の Tailspin Toys ワークフローに沿って進めます。

1. GitHub Codespacesでプロジェクトを準備し、Copilot CLI をインストールして操作に慣れます。
2. 星評価の変更を行い、ブラウザーで確認して最初の pull request をマージします。
3.フィルターの Issue を基に、Plan モードで方針を決め、Autopilot モードで構築し、Interactive モードで確認します。
4.リポジトリの instructions を更新し、フィルター実装に適用します。
5.既存の `quality-checks` skill をカスタマイズし、プロジェクトチェックに使用します。
6.Playwright Model Context Protocol (MCP) サーバーを追加し、ブラウザーでフィルターを確認します。
7.品質保証 (QA) カスタムエージェントを作成し、要件、カバレッジ、検証結果を確認します。
8.フィルターの完全な変更を確認し、Agent Merge を使って PR を作成します。
9.コンテキスト、モデル、共有、オプションのクラウド委任に使うスラッシュコマンドを確認します。

ワークショップでは 2 件の PR を作成します。星評価とフィルターです。フィルターと品質のワークフローでは、instructions、skill、QA プロファイル、テストを共有しながら進めます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証する |
| [2. 星評価を追加する][ex2] | 最初の変更 | 星評価と null のフォールバックを表示し、最初の PR をマージする |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で構築して Interactive モードで確認する |
| [4. カスタム instructions で Copilot をガイドする][ex4] | コンテキスト | instructions を確認・更新し、フィルターに適用する |
| [5. `quality-checks` skill をカスタマイズして使用する][ex5] | 繰り返し可能なチェック | 既存の skill を確認し、レポート形式を変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー確認 | CLI に MCP を設定し、フィルターの動作を確認する |
| [7. QA エージェントを作成して使用する][ex7] | 要件とカバレッジ | 専門エージェントを作成・選択し、最終的な検証結果を収集する |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 変更全体を確認し、PR を作成して Agent Merge を使用する |
| [9. スラッシュコマンド][ex9] | CLI 機能 | コンテキスト、モデル、共有、クラウドエージェントへの委任を確認する |
| [10. まとめと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認する |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいた Backer Concierge を構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] ターミナル / コマンド ライン操作の基本的な知識
- [ ] インストール済みで設定済みの Git

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
