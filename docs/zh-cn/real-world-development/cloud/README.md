---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 让 GitHub Copilot 在云端异步工作。开发者在 GitHub 上分配工作，云智能体将在后台获取任务并探索存储库、进行更改和创建拉取请求，因此开发者可以继续处理其他事务。

在这些练习中，开发者将添加云智能体遵循的自定义指令，分配 GitHub issue 并让智能体实现相应工作。开发者还将审查并使用自定义智能体来调整智能体的实现方式，从智能体仪表板监控和引导会话，最后审查其拉取请求并迭代改进结果。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 前置准备][ex0] | 设置 | 创建存储库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云智能体遵循的自定义指令 |
| [2. 云智能体][ex2] | 异步智能体 | 将 issue 分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控和引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查拉取请求，迭代 Copilot 的工作并选择后续步骤 |

## 前置准备

参加研讨会前，请确保具备以下条件：

- [ ] 已开通有效 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划的 GitHub 帐户
- [ ] 已为帐户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？通过 [GitHub Education][callout-student-plan-education] 验证学生身份后可以免费获得 GitHub Copilot。**Copilot Student** 计划包含智能体、MCP、代码审查和 Copilot CLI 等本研讨会使用的功能，因此使用该计划也可完成所有实践环境。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 云智能体适用于 **Copilot Student、Pro、Pro+、Business 和 Enterprise**，所有付费计划均可使用，Copilot Free 除外。使用 Copilot Business 或 Enterprise 时，管理员必须为组织启用该功能。

> [!NOTE]
> 本实践环境未涵盖 MCP。如需了解如何在 Copilot 中使用 MCP 服务器，请参阅 [CLI 实践环境](../cli/) 或 [VS Code 实践环境](../vscode/)。

## 开始

**[从练习 0：前置准备开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
