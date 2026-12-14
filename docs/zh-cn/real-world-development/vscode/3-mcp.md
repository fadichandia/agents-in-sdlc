---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：Agent mode][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

开发者已使用 Agent mode构建筛选功能。在创建拉取请求前，应确认它确实可在浏览器中运行。无需亲自点击应用，可连接 **Playwright MCP服务器**并让 Copilot驱动真实浏览器测试功能，然后发布分支并创建 PR。

在本练习中，开发者将：

- 了解模型上下文协议（Model Context Protocol，MCP）以及 MCP服务器如何为 Copilot提供新工具。
- 将 Playwright MCP服务器添加到工作区。
- 请 Copilot使用该服务器在浏览器中手动测试筛选功能。
- 发布分支并为筛选工作创建拉取请求。

## 什么是模型上下文协议（MCP）？

当 Agent mode能够超越编辑器与外部交互时，其能力会大幅增强。模型上下文协议（MCP）就是 Copilot实现这一目标的方式：它为智能体提供与外部工具和服务通信的标准方式。

![展示 Agent mode内部工作以及其如何与上下文、大型语言模型和工具（包括 MCP服务器与 VS Code扩展提供的工具）交互的图](../../../_images/ex1-mcp-diagram.png)

[模型上下文协议（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)让 AI智能体能够与外部工具和服务通信。通过 MCP，AI智能体可实时通信、访问最新信息（使用资源），并代表开发者执行操作（使用工具）。

这些工具和资源通过 MCP服务器访问；MCP服务器充当 AI智能体与外部工具和服务之间的桥梁。MCP服务器负责管理 AI智能体与外部工具（如现有 API或本地工具，例如 npm 包）之间的通信。每个 MCP服务器代表一组可供智能体访问的工具和资源。

常见 MCP服务器包括：

- **[GitHub MCP 服务器](https://github.com/github/github-mcp-server)**：提供管理 GitHub存储库的 API，使智能体可以创建存储库、更新存储库以及管理 issue和拉取请求。
- **[Playwright MCP服务器](https://github.com/microsoft/playwright-mcp)**：使用 Playwright提供浏览器自动化能力，可导航网页、填写表单和选择按钮。

还有许多其他 MCP服务器可提供不同工具和资源。GitHub提供了 [MCP注册表](https://github.com/mcp)，以提高生态系统的可发现性和贡献便利性。

> [!CAUTION]
> MCP服务器应像项目中的其他依赖项一样对待。使用前，请仔细审查源代码、验证发布者并考虑安全影响。只使用可信服务器，并谨慎授予对敏感资源或操作的访问权限。

## 审查 MCP配置

`.vscode/mcp.json`文件配置 VS Code工作区中可用的 MCP服务器。

1. 在 codespace中打开 `.vscode/mcp.json`。
2. 应会看到已为开发者配置的 `github`服务器：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

项目模板附带此 `github`条目，这就是上一练习中 Copilot能够读取待办事项的原因。它使用[远程 GitHub MCP服务器][remote-github-mcp-server]，因此无需本地安装；VS Code通过 HTTP连接到服务器，首次使用其工具时会与 GitHub认证。

## 添加 Playwright MCP服务器

现在添加第二个服务器。[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可控制的浏览器，这正是测试功能所需。

1. 在 `.vscode/mcp.json`中，在 `github`旁边添加 `playwright`条目，使文件如下：

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. 保存文件。

与远程 `github`服务器不同，`playwright`是**本地**服务器：VS Code通过运行 `npx @playwright/mcp@latest`在开发者机器上启动它。`--headless`标志让 Playwright在没有可见窗口的情况下运行浏览器，这在没有桌面的 codespace中是必需的。

> [!NOTE]
> Tailspin Toys项目已在端到端测试中使用 Playwright，因此 Playwright所需浏览器通常已安装。如果 Copilot报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

## 启动并信任服务器

VS Code会按需启动 MCP服务器：Copilot首次需要服务器工具时，VS Code会启动服务器并请求开发者确认信任。

1. 在 `.vscode/mcp.json`中，`playwright`条目上方会出现 **Start**操作。选择它以立即启动服务器并确认配置正确。
2. 如果 VS Code请求确认是否信任服务器，请审查配置并选择信任，以允许服务器启动。

手动启动是可选的；如果跳过此步骤，下一步 Copilot首次需要工具时，VS Code会启动服务器并提示信任。

## 测试筛选功能

[Playwright MCP服务器][playwright-mcp-server]为 Copilot提供可驱动的真实浏览器。智能体可打开页面、导航、应用筛选器并读取结果，然后向开发者总结发现，而无需开发者亲自操作。这是确认功能符合预期的最快方式之一。

Playwright MCP服务器在内部基于页面的[可访问性树][playwright-mcp-server]工作，而不是依赖截图。智能体会像辅助技术一样，基于结构化、带标签的元素（按钮、链接、列表项）进行推理，因此快速功能检查也可兼作轻量可访问性检查。

服务器已连接且应用正在运行后，请 Copilot执行刚构建的筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot会通过 Playwright MCP服务器启动浏览器，逐步执行并报告发现。将摘要与 issue中的验收标准进行比较；如果发现异常，请发送后续问题或让 Copilot修复代码，再创建拉取请求。

> [!NOTE]
> 此测试要求应用在 `http://localhost:4321`运行。如果已停止开发服务器，请先启动，再发送提示。首次使用 Playwright MCP服务器时，Copilot可能需要下载浏览器；若报告缺少浏览器，请让它运行 `npx playwright install chromium`后重试。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求（PR），供团队审查。第一步是发布 `filtering-vscode`分支。

1. 打开 codespace中的 **Source Control**面板并审查 Copilot进行的更改。
2. 选择 **+**图标暂存更改。
3. 使用 **Sparkle**按钮生成提交消息。

   ![Source Control面板展示 Copilot更改的截图](../../../_images/ex3-source-control-changes.png)

4. 选择 **Publish**将分支推送到存储库。

## 创建拉取请求

创建拉取请求的方法有多种，包括 github.com 和 GitHub命令行界面（CLI）。既然正在使用 GitHub Copilot，不妨让它创建 PR！Copilot可查找相关 issue并创建与其关联的 PR。

1. 打开 Copilot Chat面板并选择 **New Chat**启动新会话。
2. 确保智能体下拉菜单中选择了 **Agent**，以允许 Copilot使用 GitHub工具。
3. 请 Copilot创建 PR：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 根据需要选择 **Continue**以允许 Copilot收集信息并执行操作。首次使用 GitHub工具时，可能会提示登录 GitHub；按照提示允许即可。
5. 注意 Copilot如何搜索 issue、找到正确 issue并创建 PR。
6. 选择 Copilot生成的链接审查拉取请求，但请**暂不合并**。

## 总结和后续步骤

恭喜！在本练习中，开发者：

- 学习了模型上下文协议（MCP）以及 MCP服务器如何为 Copilot扩展新工具。
- 将 Playwright MCP服务器添加到工作区。
- 使用它在浏览器中手动测试筛选功能，并在交付前确认结果。
- 发布分支并为筛选工作创建了拉取请求。

开发者使用 MCP服务器**测试**了功能；但 MCP只是扩展 Copilot的一种方式。接下来，[创建自定义智能体][next-lesson]，以简化可访问性审查等专注任务。

## 资源

- [什么是 MCP，为什么大家都在讨论它？][mcp-blog-post]
- [Microsoft Playwright MCP服务器][playwright-mcp-server]
- [GitHub MCP服务器][github-mcp-server]
- [GitHub MCP注册表][mcp-registry]
- [VS Code中的 MCP服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
