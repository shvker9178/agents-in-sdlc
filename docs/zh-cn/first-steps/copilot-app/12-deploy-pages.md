---
title: "第 12 课 - 使用 GitHub Pages 部署站点"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审查拉取请求并验证上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过使用 GitHub Pages 部署 Space Quiz，为它提供公开访问地址。Copilot 可以准备工作流并协助部署，但审查更改及确认站点已上线仍由你负责。

本课将：

- 请 Copilot 配置 GitHub Pages 部署。
- 合并前审查工作流和拉取请求。
- 跟踪部署并验证已发布的站点。

## 场景

Space Quiz 已经位于 GitHub 仓库中，但用户仍需要一种简单的方式来试用它。通过 GitHub Pages 发布这个单文件站点即可从公开 URL 访问，无需添加服务器或运行时依赖项。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示词之前，请审查批准设置和目标仓库。使用 **Approve all** 时，不应预期另一个确认提示。

在 `space-quiz` 的 Copilot app 会话中发送以下提示词：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认只有在仓库尚未包含 README 时才添加 README。
2. 审查拉取请求中的更改，包括工作流的构建、部署步骤、触发器和权限。
3. 确认工作流部署的是默认分支，而不是未合并的拉取请求。
4. 根据需要请求修正并审查更新后的差异。授权合并前，请等待所需的拉取请求检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示词授权智能体合并已审查的拉取请求、更改仓库的 Pages 设置并发布站点。请仅在完成审查并确认仓库与拉取请求后发送。

将 `<PR_NUMBER>` 替换为你审查过的拉取请求编号，然后发送以下单独的提示词：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求；成功运行的 GitHub Actions Deploy website，其中包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的上线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直至成功。
2. 打开报告的 URL，并确认 Space Quiz 可以加载。

如果智能体无法启用 Pages 或合并拉取请求，请按照其提供的具体说明操作。在部署成功且在线站点可以加载之前，不要认为任务已经完成。

## 总结与后续步骤

你的 Space Quiz 现在已作为在线站点提供，并且你已亲自验证部署，而不仅仅依赖智能体的报告。继续学习[第 13 课：审查与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
