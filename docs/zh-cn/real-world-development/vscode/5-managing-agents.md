---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

将 GitHub Copilot置于 Agent mode后，它会自主工作：探索代码库、提出更改、编辑文件并运行命令。由于工作正在开发者机器上实时发生，VS Code中的 Copilot Chat可实时显示每次工具调用和文件编辑。开发者可在聊天中逐项审查差异、接受或拒绝更改，并使用后续提示在不离开编辑器的情况下精细调整或扩展工作。

在本练习中，开发者将：

- 实时监控可访问性智能体的工作。
- 审查并接受建议的文件编辑。
- 在会话进行中引导智能体添加高对比度之外的浅色模式切换。

## 场景

[练习 4][previous-lesson]中使用的可访问性自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了附加请求：希望添加浅色模式切换，供觉得默认主题过暗的用户使用。无需重新开始对话，可在现有会话中引导智能体扩展工作。

## 监控 Copilot进度

Copilot Chat视图会展示智能体执行的每一步，包括读取的文件、运行的命令和提出的编辑。每项文件编辑都会在聊天中以内联差异和 **Keep** / **Undo**控件显示。

1. 返回练习 4中的 Copilot Chat视图。
2. 智能体工作时，滚动聊天查看每次工具调用。应能看到文件读取、文件编辑以及它请求运行的终端命令。
3. 智能体提出文件编辑时，差异会内联显示：
   - 选择 **Keep**接受更改。
   - 选择 **Undo**恢复更改，让智能体重新尝试。
4. 可打开聊天顶部的 **Files changed**指示器，查看此会话中智能体修改的完整工作集。

> [!NOTE]
> 如果工具调用请求权限（例如运行终端命令），智能体会暂停并显示 **Allow**提示。只批准开发者确信安全的命令。

5. 等待智能体完成高对比度模式实现。应会看到最终消息，总结所做更改。

## 引导智能体添加浅色模式

高对比度模式已就位后，开发者将继续同一对话，添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留之前工作的所有上下文，包括修改过的组件、使用的样式方法以及设置的本地存储模式。

1. 在 Copilot Chat输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会从之前的位置继续，探索已进行的更改并为浅色模式提出新增修改。
3. 与审查高对比度更改一样，逐项审查新编辑。对每项差异使用 **Keep**或 **Undo**。
4. 如果智能体偏离目标，例如尝试以不希望的方式重构切换 UI，可选择聊天输入框旁的 **Stop**停止，然后发送澄清后的后续消息。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示请求调整（“simplify the CSS — use CSS variables instead of duplicating selectors”）、纠正方向（“don't add a third toggle, integrate light mode into the existing settings panel”）或扩展范围（“also add keyboard shortcuts for both toggles”）。

## 审查工作集

提交工作前，快速检查智能体涉及的所有内容。

1. 打开 VS Code中的 **Source Control**视图。
2. 审查已更改文件的完整列表。应会看到对 Astro组件、样式及相关测试的更新。
3. 打开几个已更改文件并逐一查看差异。确认自定义智能体要求的可访问性模式已体现在实现中，包括 ARIA属性、键盘导航、语义化 HTML和本地存储持久化。
4. 满意后，在 Source Control面板中暂存并提交更改。发布操作将在[下一课][next-lesson]完成。

## 总结和后续步骤

开发者使用 Copilot Chat Agent mode实时监控并引导进行中的会话：逐项审查文件编辑、接受或拒绝更改，并发送后续提示在不丢失上下文的情况下扩展工作。

在本课中，开发者探索了：

- 实时监控智能体工作。
- 接受或拒绝单个文件编辑。
- 使用后续提示在会话进行中引导智能体。

在[下一课][next-lesson]中，开发者将把可访问性工作作为拉取请求发布，并审查本地自定义智能体在整个实验中产生的更改。

## 资源

- [VS Code中的 Copilot Chat][copilot-chat-vscode]
- [使用 Agent mode][agent-mode]

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
