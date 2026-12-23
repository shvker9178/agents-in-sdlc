---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你在连续的 Tailspin Toys 工作流中使用了 GitHub Copilot CLI：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到预置的筛选问题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求（PR）。
- 从筛选问题出发，在计划模式中确定方法，在自动驾驶模式中实现，并在交互模式中审查。
- 使用自定义指令引导智能体，自定义现有的 `quality-checks` 技能，并运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并为筛选 PR 授权 Agent Merge。
- 探索用于上下文、模型、共享和可选云委派的斜杠命令。

## 交付成果

研讨会包含两个 PR 里程碑，每个里程碑都在更新后的 `main` 分支上使用独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选与质量工作流：** 实现筛选、更新指令并应用于功能、自定义 `quality-checks` 报告、创建 QA 配置，并包含相关测试。

从规划筛选到打开 PR，你始终使用相同的对话和分支。为了简化研讨会流程，我们将这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、自己的浏览器检查，以及 Copilot 经 MCP 进行的浏览器探索。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 会将这些结果与需求审查和测试覆盖率结合起来，再放到 PR 中。

新增测试应弥补真正的不足；无需新增测试且 QA 运行正常时，仍然可能是正确的。授权合并前，请审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。可在不同对话中复用这些自定义项，并根据团队需求调整。指令用于设定标准，技能用于描述可重复的任务，自定义智能体用于定义专家角色，MCP 服务器用于连接外部工具。应审查实际更改和工具结果，而不只看智能体的总结。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前思考方案，使用 **Interactive** 在重点更改中保持参与，使用 **Autopilot** 处理范围明确的任务。日常编辑可选择更快的模型，复杂工作可选择能力更强的模型。

上下文仍然和基础设施同等重要。清楚说明要构建什么、原因以及实现方式，会显著改变输出。

## 更多探索

你已经掌握了核心工作流。以下是一些值得了解的其他 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得另一种观点。
- 使用 `/fleet` 并行编排独立子任务。
- 使用 `/worktree` 隔离独立任务。
- 使用 `/delegate` 将任务委派给 Copilot 云智能体。

## 后续步骤

熟练使用任何工具的最好方法就是持续使用！可将它用于生产代码、兴趣项目，以及你心里酝酿多年的小应用。与团队分享你的经验，也向他们学习。并且，一如既往地继续探索文档。

如果想从终端扩展 Tailspin Toys，可以继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot 云智能体研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
