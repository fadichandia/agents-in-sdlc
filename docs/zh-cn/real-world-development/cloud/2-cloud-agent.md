---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

很少有组织不在与技术债斗争。未解决的安全问题、需要更新的旧代码，或因缺少实现时间而长期搁置的功能请求，都可能成为技术债。GitHub Copilot 云智能体可执行更新代码和添加功能等任务，并以自主方式工作。智能体完成工作后，会生成供人工开发者审查的草稿 PR，从而卸载重复任务、加快开发过程，并让开发者专注于更宏观的问题。

开发者将探索以下内容：

- 自定义用于生成代码的环境。
- 确保操作安全执行。
- 明确限定 issue 范围的重要性。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 希望处理一些技术债务。最初创建网站的承包商留下的文档状态不佳——准确地说，文档几乎完全缺失。第一步是让 Copilot 为应用中所有导出函数添加 TSDoc 文档注释。

设计团队还希望改进游戏发现体验。开发者希望每个游戏详情页都显示相关游戏，即同一类别中的其他游戏，便于继续浏览。团队暂不要求完善实现，只需要可用于 UX验收测试的可用版本。此功能当前是阻塞项，但还有优先级更高的 issue。

以上都是容易被降级处理的任务，非常适合分配给 Copilot 云智能体。云智能体可异步执行这些任务，开发者则可处理其他工作，之后再审查 Copilot 的工作并确认一切符合预期。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务，方式与人类开发者相似。与人类协作一样，这可通过多种方式完成，包括[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度、设置环境并开始处理任务。开发者可在会话进行中或完成后查看其中的操作；当方案准备好供审查时，Copilot 会在拉取请求中通知开发者。

## 明确限定指令范围的重要性

GitHub Copilot 不具备神奇能力，开发者仍需进行思考。即使看似简单的操作，在深入后也可能涉及复杂性，因此应[谨慎限定 Copilot 云智能体的任务范围][cloud-agent-best-practices]。应将其视为 AI结对编程伙伴：分阶段工作、学习、实验并调整。添加生成式 AI 不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习已介绍自定义指令及其对 Copilot 的指导作用。如果已完成自定义指令实践，应查看 `.github/copilot-instructions.md`的实际效果；如果尚未完成，现在是快速查看的好时机。在向云智能体分配工作前，请只读查看存储库中的指令文件，以便稍后发现它们的影响。

在存储库的 GitHub Web UI 或已运行的 codespace 中打开以下文件：

- `.github/copilot-instructions.md`：审查 **Code standards**部分，尤其是 TypeScript约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意将这些指令限定到 `**/*.test.ts`文件的 `applyTo`frontmatter。

在下一节将 `Code lacks documentation` issue 分配给云智能体时，请观察生成的拉取请求中是否出现 TSDoc 文档注释、TypeScript约定和注释头——这些来自指令文件。后续审查 PR 时会再次强调。

## 为 Copilot 云智能体设置开发环境

无论由谁创建代码，都通常需要特定环境并运行设置脚本，以确保一切处于良好状态。将任务分配给 Copilot 时也是如此：Copilot 将以类似软件工程师的方式执行任务。

Copilot 云智能体使用 [GitHub Actions][github-actions]作为工作环境。开发者可创建[特殊设置工作流][setup-workflow]来定制环境，该工作流在 `.github/workflows/copilot-setup-steps.yml`中配置，并在 Copilot 开始工作前运行，使其可访问所需开发工具和依赖项。本实验已预先配置该工作流，以使实验流程顺畅并提供学习机会。它会确保 Copilot 可以访问 Node.js、项目依赖项、端到端测试所需浏览器，以及用于单个 Astro应用的已迁移并填充数据的 SQLite数据库：

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

该文件表面上看与其他工作流文件相同，但有以下关键点：

- 它包含名为 `copilot-setup-steps`的单个作业。Copilot 开始处理拉取请求前，此作业会先在 GitHub Actions 中执行。
- `workflow_dispatch`触发器允许从存储库的 **Actions** 标签页手动运行工作流。在等待 Copilot运行之前，可借此测试工作流是否成功。

## 添加文档

人人都理解文档的重要性，但大多数项目要么文档过时，要么完全缺失。这类技术债常无人处理，会降低生产力，使维护代码库或引入新开发者更加困难。幸运的是，Copilot 擅长创建文档，这是适合分配给 Copilot 云智能体的 issue。智能体会在后台生成所需文档，后续练习将返回审查其工作。

1. 在新浏览器标签页中打开存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**打开新 issue 对话框。
4. 选择 **Blank issue**。
5. 将 **Title**设置为 `Code lacks documentation`。
6. 将 **Description**设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create**创建 issue。
8. 在右侧选择 **Assign to Copilot**打开分配对话框。

   ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

10. 选择 **Pull Requests**标签页。
11. 打开新生成的拉取请求（PR），其标题可能类似 `[WIP]: Code lacks documentation`。如果列表中未立即出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，应会看到 Copilot 已创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会出现在 PR 中。期间，Copilot 正在创建环境（运行前述工作流）、分析项目并确定解决问题的最佳方法。

13. 审查列表及其计划完成的任务。
14. 向下滚动拉取请求时间线，应会看到 Copilot 已开始处理 issue 的更新。
15. 选择 **View session**。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 如果未立即看到更新指示器，可能需要刷新窗口。

16. 注意可以滚动查看实时会话以及 Copilot 的解决过程，包括探索代码、理解状态、暂停思考并决定适当计划，以及创建代码。

此过程可能需要几分钟。Copilot 云智能体的主要目标之一是异步执行任务，让开发者可以处理其他事务。接下来将利用这一特性：将另一项任务分配给云智能体，同时编写代码为应用添加功能。

## 在游戏详情页添加相关游戏区域

前面已强调，GitHub Copilot 云智能体的优势之一是分工：开发者可专注一组任务，而智能体处理另一组任务。为设计团队添加相关游戏区域可能不会耗时很长，但节省的时间仍可用于其他任务。接下来将任务分配给 Copilot 云智能体！

1. 返回 github.com 上的存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**使用空白模板。
5. 将 **Title**设置为 `Show related games on the game details page`。
6. 将 **Description**设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. 选择 **Create**。
8. 在右侧选择 **Assign to Copilot**。

   ![将 Copilot 分配给 issue](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

不久，issue 首条评论下方会出现一组 👀，表示 Copilot 正在处理！

![Copilot 使用眼睛表情符号表示正在工作](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 现在正在处理第二项请求！Copilot 云智能体的工作方式与软件工程师相似，因此无需持续监控，只需在完成后审查即可。现在继续创建并使用自定义智能体。

## 总结和后续步骤

本课探索了 [GitHub Copilot 云智能体][copilot-agents]。通过云智能体，可将 issue 分配给 Copilot，使其异步执行任务。开发者可使用 Copilot处理技术债、创建新功能或协助从一个框架迁移代码。

开发者已探索以下概念：

- 自定义用于生成代码的环境。
- 确保操作安全执行。
- 明确限定任务范围的重要性。
- 将 issue 分配给 Copilot。

云智能体正在后台执行任务，现在可专注于创建和使用自定义智能体。[Copilot 云智能体也可使用 MCP 服务器][cloud-agent-mcp]，并可使用前面练习中探索的自定义指令。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
