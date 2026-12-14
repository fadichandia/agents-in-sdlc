---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项及更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

开发者使用 GitHub Copilot CLI 完成了一个连续的 Tailspin Toys 工作流。开发者：

- 准备了 Codespace，安装 Copilot CLI，探索项目，并找到了预置的筛选 issue。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选 issue 开始，在 Plan mode 中明确实现方案，在 Autopilot mode 中构建，并在 Interactive mode 中审查。
- 使用自定义指令引导智能体，随后自定义现有 `quality-checks` 技能并使用它运行单元测试、lint 和类型检查。
- 添加 Playwright 模型上下文协议（MCP）服务器，并使用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查了完整筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索了用于上下文、模型、共享和可选云委派的斜杠命令。

## 开发者完成了什么

研讨会包含两个 PR里程碑，每个里程碑都位于更新后的 `main` 所创建的独立分支：

1. **星级评分：**在游戏卡片上显示现有 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流：**实现筛选，更新指令并应用于功能，自定义 `quality-checks` 报告，创建 QA 配置，并包含相关测试。

从规划筛选到创建 PR，开发者使用了同一个对话和分支。为了简化研讨会，这些工作合并到一个 PR 中。

## 不同类型的验证

开发者通过多种方式检查代码：自动化测试、自己的浏览器检查，以及 Copilot通过 MCP进行的浏览器探索。`quality-checks` 技能运行了单元测试、lint 和类型检查，并以新格式报告结果。QA 将这些结果与需求审查和测试覆盖率一起汇总，作为创建 PR 前的依据。

新增测试应解决真正的空白；若 QA运行无需新增测试，这仍然可能是正确结论。授权合并前应审查代码和证据，并在更改后刷新受影响的证据。

## 最佳实践

开发者提供给 Copilot 的上下文和工具会影响其工作。在本研讨会中，开发者更新了指令、自定义了技能、创建了 QA 配置并配置了 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求调整。指令用于设定标准，技能用于描述可重复任务，自定义智能体用于定义专用角色，MCP 服务器用于连接外部工具。应审查实际更改和工具结果，而不是只看智能体的总结。

根据任务匹配**模式和模型**。使用 **Plan** 在构建前思考实现方案，使用 **Interactive** 在专注更改时保持参与，使用 **Autopilot**处理范围明确的任务。常规编辑可选择更快的模型，复杂工作可选择能力更强的模型。

基础设施之外，上下文仍然同样重要。清晰说明想构建**什么**、**为什么**以及**如何构建**，会显著改变输出。

## 更多可探索内容

核心工作流已完成。以下是值得了解的其他 CLI 功能：

- `/review`：请代码审查智能体分析更改。
- `/rubber-duck`：讨论问题并获得另一种视角。
- `/fleet`：并行编排相互独立的子任务。
- `/worktree`：隔离独立任务。
- `/delegate`：将任务发送给 Copilot 云智能体。

## 后续步骤

提高任何工具的熟练度，最好的方法就是持续使用！可将它用于生产代码、个人项目，或多年来一直想做却没有开始的小应用。与团队分享经验，也向团队成员学习。最后，一如既往地探索文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列][foundry]。如需比较其他环境，请探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app] 或 [Copilot 云智能体研讨会][cloud]。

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
