---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

GitHub Copilot 中的[自定义智能体][custom-agents-concept]允许开发者创建专门用于开发工作流中特定任务或领域的 AI 助手。通过在存储库的 `.github/agents`文件夹中使用 Markdown 文件定义智能体，可以为 Copilot 提供专注的指令、最佳实践、编码模式和领域知识，引导它更有效地执行特定类型的工作。团队可将专业知识编码为可复用智能体：例如强制 [WCAG][wcag]合规性的可访问性智能体、遵循安全编码实践的安全智能体，或维护一致测试模式的测试智能体。

自定义智能体由项目 `.github/agents`文件夹中的 Markdown 文件定义，也可定义在 `~/.copilot/agents`中。每个文件都有至少包含 `name`和 `description`的 YAML frontmatter，后接定义智能体行为、专业能力和指令的 Markdown 提示。

### 自定义智能体与智能体技能的区别

自定义智能体与[智能体技能][agent-skills-concept]存在一定重叠：两者主要由 Markdown 文件定义，并告诉 AI 如何执行操作。最清晰的区分方式是：**自定义智能体是执行者，技能是工具**。

自定义智能体拥有自己的上下文窗口，能够编排技能（甚至其他智能体）来完成工作。本实验中的可访问性自定义智能体会根据可访问性指南审查并更新网站；执行过程中可调用拉取请求工作流技能或运行和管理测试的技能。

> [!NOTE]
> 创建自定义智能体没有唯一“正确”方式。与所有 AI 工具一样，应进行测试和迭代，以适配具体环境和场景。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

开发者将在自定义智能体中探索：

- 如何定义自定义智能体。
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保所有用户（无论视觉能力或偏好如何）都能访问众筹平台。近期反馈表明，一些用户发现当前深色主题因文本与背景对比度不足而难以阅读。为解决可访问性问题，设计团队要求实现可开关的高对比度模式。

由于可访问性至关重要，需要尽快实现该功能。接下来将使用自定义智能体生成实现。

## 审查可访问性自定义智能体

项目已为可访问性创建自定义智能体。先审查其内容，了解它将如何引导 Copilot。

返回 codespace，并审查可访问性自定义智能体文件：

1. 打开 `.github/agents/accessibility.md`。
2. 注意包含 `name`和 `description`字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含带 `name`和 `description`的 frontmatter。

3. 浏览后续章节，了解智能体包含的内容：
   - 生成可访问网站时的核心职责。
   - 可访问性最佳实践。
   - HTML、CSS 和 JavaScript 代码示例。
   - 常见陷阱和错误列表。

## 创建并分配 issue

Mission control 是处理环境中所有智能体的中心位置。开发者可在这里将任务分配给 Copilot 云智能体、监控任务，甚至重定向任务并提供附加指导。现在分配任务，让 Copilot 创建高对比度模式。

1. 打开存储库。
2. 选择 **Issues**标签页。
3. 选择 **New issue**。
4. 选择 **Blank issue**创建新 issue。
5. 将 **Title**设置为 `Add high contrast mode to website`。
6. 将 **Description**设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. 选择 **Create**。
8. 在右侧选择 **Assign to Copilot**。
9. 从自定义智能体列表中选择 **Accessibility agent**。

   ![在云智能体分配中突出显示自定义智能体和无障碍智能体的截图](../../../_images/ex5-select-custom-agent.png)

10. 选择 **Assign**。
11. Copilot 会在后台处理任务！

## 总结和后续步骤

本课探索了 GitHub Copilot 中的[自定义智能体][custom-agents]：它们是针对特定任务和领域量身定制的专用 AI 助手。通过自定义智能体，团队可将专业知识和标准编码为可复用智能体，引导 Copilot 更有效地执行特定工作。

开发者已探索：

- 自定义智能体如何定义。
- 如何将任务分配给自定义智能体。

当 Copilot 正在实现高对比度模式时，接下来将把注意力转向[在 Mission control 中监控和引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [准备在组织中使用自定义智能体][org-custom-agents]
- [准备在企业中使用自定义智能体][enterprise-custom-agents]

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
