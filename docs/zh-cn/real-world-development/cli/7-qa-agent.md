---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建一个 QA 自定义智能体，整合 issue 需求、quality-checks 技能和 Playwright MCP。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开发者已使用 `quality-checks` 技能运行自动检查，并使用 Playwright MCP 在浏览器中观察筛选体验。接下来将把这些能力整合到具有明确定义 QA 流程的自定义智能体中。

在本课中，开发者将：

- 探索自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查可复用的质量保证配置。
- 选择 QA 智能体，并根据筛选 issue 审查其发现。

## 场景

Tailspin Toys 希望在创建拉取请求（PR）之前，对需求、代码质量、自动检查、测试覆盖率和浏览器行为进行一致审查。自定义智能体可协调这一 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是在 Markdown 配置中定义的 Copilot 专用版本。配置描述智能体的用途、指令和可用工具。本研讨会将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择该智能体。

已使用的自定义项各司其职：存储库指令描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置说明 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要另起对话。

## 创建 QA 配置

打开功能 PR 前，开发者将请 Copilot 创建可复用的 QA 配置。该配置将定义 QA 执行的检查及必须遵守的边界。

1. 返回 Codespace，并确认筛选对话处于 Interactive mode。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置

使用新智能体前，先审查配置，确认 Copilot 已捕获预期的 QA 工作流和边界。这样可避免在只想验证功能时，智能体因为配置不完整或权限过大而修改功能。

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必需字段；`name` 为可选字段，但添加该字段可提供清晰的显示名称。
3. 阅读配置中的指令，确认 QA 从需求开始、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 报告支持性证据、修改实现代码前先询问，以及不提交更改或创建拉取请求。
5. 如果生成的配置遗漏了任何职责或边界，请在继续前请默认智能体修订。

## 针对 issue运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置后，恢复同一个筛选对话，再选择 QA，以便它使用 issue 和规划决策等现有上下文。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 刚创建智能体后，它可能不会出现在可用智能体列表中。但智能体确实存在，可使用上述命令激活。

2. 使用以下提示请 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体开始工作！
4. 完成后阅读它提供的报告！

## 总结和后续步骤

开发者已在工作流中添加可复用的专用角色，并审查了其工作。在本课中，开发者：

- 探索了自定义智能体如何结合指令、技能和 MCP 工具。
- 创建并检查了可复用的质量保证配置。
- 选择了 QA 智能体，并根据筛选 issue审查了其发现。

现在已经具备实现、技能更新、QA 配置、测试和验证报告，可以进行审查。接下来，[将这些内容整合到功能 PR，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
