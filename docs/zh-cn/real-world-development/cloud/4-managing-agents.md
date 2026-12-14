---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前面几项练习中，开发者请 Copilot 云智能体处理了三个不同任务，以改善用户体验并添加功能。虽然云智能体具备异步自主运行能力，监控这些任务仍然很重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在此 Mission control 中，开发者可以查看所有包含开放拉取请求（PR）的智能体任务、浏览已执行操作，甚至在会话进行中引导其工作。

在本课中，开发者将：

- 探索智能体页面以监控云智能体任务。
- 引导进行中的会话以请求附加功能。

## 场景

分配智能体创建高对比度模式后，团队认为此时也应添加浅色模式。由于智能体已经在更新网站样式并添加切换功能，顺便包含此功能比较合理。开发者希望引导智能体的工作，使其同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

查看分配给 Copilot 云智能体的所有任务的当前状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 注意主面板和左侧面板中的任务列表。应能看到已分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个运行中的任务，并审查 Copilot 已执行的任务，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建环境。
   - 设置 MCP 服务器。
   - 执行各种步骤以完成分配任务。

> [!NOTE]
> 列出的具体步骤会因 Copilot 工作状态和所采用的方法而异。

4. 注意右侧出现的拉取请求（PR）面板，可查看 PR 和已更改文件以进行附加监控。

## 引导云智能体

在智能体处理高对比度模式时，请它同时包含浅色模式切换。

1. 选择标题涉及添加高对比度模式的会话。标题可能因 Copilot 使用的名称及当前工作状态而异。

   ![Mission control 中的可访问性会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它表示已完成设置并开始工作。此时应开始看到类似以下内容的消息。
3. 在 **Steer active session while Copilot is working**对话框中输入以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中云智能体任务及引导活动会话对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 注意 Copilot 如何确认提示，并将其纳入工作流程。

## 让 Copilot 完成工作

与之前一样，Copilot 会处理更新后的任务，并在完成发送消息时正在执行的具体步骤后纳入新请求。

由于此过程需要几分钟，这是暂停并回顾已学内容的好时机。

## 总结和后续步骤

本课探索了 Copilot 智能体页面，即监控和引导 GitHub Copilot 云智能体任务的中心。通过此 Mission control，开发者可跟踪所有进行中和已完成任务、审查正在执行的工作，甚至重定向进行中的任务以调整范围或提供附加指导。

开发者探索了以下内容：

- 使用 Mission control 和智能体页面监控云智能体任务。
- 重定向进行中的会话以请求附加功能。

随着 Copilot 完成可访问性功能工作，接下来将把注意力转向[迭代审查 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
