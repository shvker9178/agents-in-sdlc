---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot クラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot クラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)**を使用すると、GitHub Copilot はクラウドで非同期に作業できます。GitHub で作業を割り当てると、クラウドエージェントがバックグラウンドでリポジトリを調査し、変更を加えて pull request を作成します。

これらの演習では、クラウドエージェントに適用するカスタム instructions を追加し、GitHub Issue を割り当てて実装を依頼します。カスタムエージェントで作業方針を調整し、エージェントダッシュボードでセッションを監視・操作し、pull request を確認して結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成します |
| [1. カスタム instructions][ex1] | コンテキスト | クラウドエージェントが従うカスタム instructions を追加します |
| [2. クラウドエージェント][ex2] | 非同期エージェント | GitHub Issue を Copilot クラウドエージェントに割り当てます |
| [3. カスタムエージェント][ex3] | 特殊用途エージェント | カスタムエージェントを確認して使用します |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し、操作します |
| [5.反復改善][ex5] | レビュー | PR を確認し、Copilot の作業を反復改善して次のステップを選択します |

## 前提条件

参加前に次を確認してください。

- [ ] アクティブな **Copilot Student、Pro、Pro+、Business、または Enterprise** プランを持つ GitHub アカウント
- [ ] 自分のアカウントまたは組織で Copilot クラウドエージェントが有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は [GitHub Education][callout-student-plan-education] から GitHub Copilot を無料で利用できます。**Copilot Student** プランには、エージェント、MCP、コードレビュー、Copilot CLI の機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> クラウドエージェントは **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除きます。Copilot Business または Enterprise では、管理者が組織で有効にする必要があります。

> [!NOTE]
> このハーネスでは MCP を扱いません。Copilot で MCP サーバーを使用するには、[CLI ハーネス](../cli/)または [VS Code ハーネス](../vscode/)を参照してください。

## 始める

**[演習 0: 前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
