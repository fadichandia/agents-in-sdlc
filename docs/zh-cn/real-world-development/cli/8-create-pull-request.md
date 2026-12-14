---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、指令、技能更新、QA 配置和测试，然后创建 PR并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、质量保证（QA）配置和测试现已保存在同一个分支上。接下来一起审查这些更改并创建拉取请求。星级评分拉取请求（PR）由开发者自行合并；这次将允许 **Agent Merge** 管理流程。

> [!NOTE]
> 通常应将功能、指令更新、技能更新和 QA 智能体拆分为多个独立 PR。为了简化研讨会，开发者已将完整筛选和质量工作流保存在同一个对话和分支中，所有工作都进入此 PR。

在本课中，开发者将：

- 了解 Agent Merge 的用途以及它如何自动化合并生命周期。
- 棪查完整功能更改和验证证据。
- 创建筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，开发者已使用 Copilot 规划、实现和验证功能。Tailspin Toys 希望自动化剩余 PR 工作，同时将合并授权保留在开发者手中。

## 介绍 Agent Merge

**Agent Merge** 自动执行落地拉取请求所需的剩余工作。启用后，Copilot 会处理阻碍 PR 的问题，包括修复失败的持续集成（CI）检查、回复审查评论和必要时 rebase，然后在存储库允许时启用 GitHub 自动合并。

截至目前，开发者自行选择了 **Merge pull request**。Agent Merge 可接管该职责。启用前应审查工作并确认它已准备就绪。

## 使用 Agent Merge 管理 PR

所有代码已创建，现在一起审查、创建 PR，并让 Agent Merge 管理其余流程。

1. 返回 Codespace。
2. 输入 `/agent`打开智能体对话框。
3. 从选项列表中选择 **Default**，然后按 <kbd>Enter</kbd>。
4. 使用 `/pr create`创建新 PR。
5. 使用 `/pr agentmerge`激活 Agent Merge。
6. Copilot 会监视 PR 上的持续集成流程。所有检查成功后，它会执行合并。
7. 确认 Copilot 显示类似 “PR #14 was squash-merged successfully.” 的消息。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或缺失权限。如果被阻止，请阅读报告的原因，并在存储库允许时手动完成已审查的合并。

## 总结和后续步骤

开发者已自动化开发过程的多个环节，包括生成代码、测试和验证代码，以及现在的拉取请求流程。开发者：

- 了解了 Agent Merge 的用途以及它如何自动化合并生命周期。
- 检查了完整功能更改和验证证据。
- 创建了筛选 PR。
- 仅在审查后启用 Agent Merge，并确认 PR 已合并。

接下来，[探索更多 Copilot CLI 斜杠命令][next-lesson]，以管理上下文、选择模型、共享会话，以及可选的云委派。

## 资源

- [使用 Copilot CLI 管理拉取请求][manage-prs]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
