---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用它在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

前面已经强调，编写代码不仅仅是编写代码。开发者需要处理数据、外部服务，并让 Copilot 可以使用更多自动化能力。此时会用到 MCP 服务器。MCP 服务器让 Copilot 突破 CLI 的内置能力，获得更多工具和服务。

在本课中，开发者将：

- 理解模型上下文协议（Model Context Protocol，MCP）以及 Copilot CLI 如何使用它。
- 如果尚未提供 Playwright MCP 服务器，则添加该服务器。
- 请智能体驱动浏览器并探索筛选功能。

## 场景

虽然单元测试和端到端测试很重要，但验证用户界面（UI）更新必须实际与 UI 交互。开发者希望允许 Copilot 像用户一样使用正在开发的网站，从而进一步自动化更改并提高对更新符合预期的信心。

## 什么是模型上下文协议（MCP）？

[模型上下文协议（MCP)][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信。通过 MCP，AI 智能体可实时与外部工具和服务通信，因而可以访问最新信息并代表开发者执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。每个 MCP 服务器代表一组可供 AI 智能体访问的工具和资源。

常见的 MCP 服务器包括：

- **[GitHub MCP 服务器][github-mcp]**：提供管理 GitHub 存储库、issue 和拉取请求的 API。
- **[Playwright MCP 服务器][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

目前还有许多其他 MCP 服务器。GitHub 提供了 [MCP 注册表][mcp-registry]，用于提高生态系统的可发现性和贡献便利性。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前，请审查其源代码、验证发布者，并考虑安全影响。

## 添加 Playwright MCP 服务器

如果尚未提供 Playwright MCP 服务器，请添加该服务器，以便 Copilot 可以像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 中已配置 Playwright MCP，请跳过以下设置步骤并继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器对话框：

   ```plaintext
   /mcp add
   ```

3. 在 name 字段输入 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd>确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中粘贴以下内容：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP 服务器。
7. 按 <kbd>Esc</kbd>退出 MCP 对话框。

## 请 Copilot 使用 Playwright 探索功能

之前已手动确认功能符合预期。现在使用 Copilot 中可用的 Playwright MCP 服务器完成相同验证！

1. 使用以下提示，让 Copilot 使用 Playwright MCP 服务器验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 实际上不必明确要求 Copilot 使用 MCP 服务器，因为它通常会自行判断并使用。但已知应使用该工具时，适当提示也不会有害，有助于获得更一致的结果并节省部分 token。

2. 观察 Copilot 在浏览器中执行的各个步骤，以确认功能正常。
3. 阅读报告，确保一切符合预期。

Copilot 将启动服务器、使用 Playwright 与网站交互、停止服务器并提供报告。

## 总结和后续步骤

恭喜，开发者已使用 Playwright MCP 服务器在 Copilot CLI 中的真实浏览器里探索功能！回顾一下，开发者：

- 学习了模型上下文协议（MCP）及 Copilot CLI 如何使用它。
- 在需要时添加了 Playwright MCP 服务器。
- 请智能体驱动浏览器并探索筛选功能。

接下来，[创建 QA 自定义智能体][next-lesson]，让技能和浏览器工具在专用角色中协同工作。

## 资源

- [什么是 MCP，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
