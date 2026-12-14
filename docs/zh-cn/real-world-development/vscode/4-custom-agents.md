---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许开发者创建专门用于开发工作流中特定任务或领域的 AI助手。通过在存储库的 `.github/agents`文件夹中使用 Markdown文件定义智能体，可以为 Copilot提供专注的指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定工作。团队可将专业知识编码为可复用智能体，例如强制 [WCAG][wcag]合规性的可访问性智能体、遵循安全编码实践的安全智能体或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹中的 Markdown文件定义，也可定义在 `~/.copilot/agents`中。每个文件都有至少包含 `name`和 `description`的 YAMLfrontmatter，后接定义智能体行为、专业能力和指令的 Markdown提示。

### 自定义智能体与智能体技能的区别

自定义智能体与[智能体技能][agent-skills-concept]存在一定重叠：两者主要由 Markdown文件定义，并告诉 AI如何执行操作。最清晰的区分方式是：**自定义智能体是执行者，技能是工具**。

自定义智能体拥有自己的上下文窗口，并可编排技能（甚至其他智能体）来完成工作。本实验中的可访问性自定义智能体会根据可访问性指南审查并更新网站；执行过程中可调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 创建自定义智能体没有唯一“正确”方式。与所有 AI工具一样，应进行测试和迭代，以适配具体环境和场景。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## 场景

Tailspin Toys致力于确保所有用户（无论视觉能力或偏好如何）都能访问众筹平台。近期反馈表明，一些用户发现当前深色主题因文本与背景对比度不足而难以阅读。为解决可访问性问题，设计团队要求实现可开关的高对比度模式。

由于可访问性至关重要，需要尽快实现该功能。接下来将使用自定义智能体生成实现。

在本练习中，开发者将：

- 审查现有的可访问性自定义智能体。
- 在 Copilot Chat中使用可访问性智能体实现高对比度模式。

## 审查可访问性自定义智能体

项目已为可访问性创建自定义智能体。先审查其内容，了解它将如何引导 Copilot。

返回 codespace，打开终端并为可访问性工作切换到基于 `main`的新分支（练习 3的筛选 PR应保持独立）：

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name`和 `description`字段的 YAMLfrontmatter。

> [!CAUTION]
> 自定义智能体必须包含带 `name`和 `description`的 frontmatter。

3. 浏览后续章节，了解智能体包含：
   - 为可访问网站生成代码时的核心职责。
   - 可访问性最佳实践。
   - HTML、CSS 和 JavaScript代码示例。
   - 常见陷阱和错误列表。

## 在 Copilot Chat中使用自定义智能体

VS Code会在 Copilot Chat视图底部的智能体下拉菜单中显示 `.github/agents`中定义的所有自定义智能体。开发者可选择一个自定义智能体，将聊天会话限定为该智能体的指令和工具。

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat面板并选择 **New Chat**启动干净的对话。模式和模型选择因练习而异，相关步骤会明确说明。

1. 如果尚未选择 **Agent**，请在 Chat视图的智能体下拉菜单中选择它。

   ![Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 选择聊天视图底部的智能体下拉菜单（其中显示活动智能体，默认是 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向可访问性智能体发送以下提示：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat会开始工作：探索代码库、提出更改并编辑项目文件。每项编辑都会在聊天中与文件路径和差异一起显示。
6. 编辑完成后，**Files changed**指示器会更新，开发者可查看智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot会对存储库进行实际修改，包括编辑现有 Astro组件、CSS及相关测试。

开发者将在下一练习中审查并引导进行中的工作。

## 总结和后续步骤

本课探索了 GitHub Copilot中的[自定义智能体][custom-agents]：专门针对特定任务和领域的 AI助手。通过自定义智能体，开发者可将团队专业知识和标准编码为可复用智能体，引导 Copilot执行特定类型的工作。

开发者已探索：

- 自定义智能体如何定义。
- 如何在 Copilot Chat Agent mode中使用自定义智能体。

接下来，[监控并引导智能体的工作][next-lesson]：实时审查更改，并为同一会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE中创建自定义智能体][creating-custom-agents-ide]
- [VS Code中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot中的自定义智能体][awesome-copilot-agents]

| [← 上一课：使用 Playwright MCP服务器测试功能][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
