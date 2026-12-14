---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，开发者已与 GitHub Copilot 合作处理多个改善用户体验和添加功能的任务：开发者请 Copilot 为代码添加文档、为设计团队构建相关游戏功能，以及实现包括高对比度和浅色模式切换的可访问性功能。现在查看代码更改，并在必要时向 Copilot 提供反馈以改进其工作。

### 场景

正如前面多次强调的，生成式 AI 不会改变软件设计和 DevOps 的基本原则。始终应审查生成的代码并遵循正常的 DevOps 流程。因此，在为团队其余成员启用审查前，先审查 GitHub Copilot 为文档、相关游戏功能和可访问性功能提出的建议。

## 安全与 GitHub Copilot 云智能体

由于 Copilot 云智能体会异步且无人监督地执行任务，因此已设置安全约束以确保安全：

- Copilot 仅对存储库具有读取权限，对用于编写代码的分支仅具有写入权限。
- 云智能体在 GitHub Actions 中运行，并会创建独立的临时环境。
- GitHub Actions 工作流在运行前需要人工批准。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

从 GitHub Copilot 云智能体生成的第一个拉取请求开始：为代码添加文档。在 github.com 的标准 PR 界面中执行此任务。

> [!NOTE]
> 查看 PR 时可能会看到 Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 对外部资源（包括外部 MCP 服务器）的访问默认受限。如需，可[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回存储库。
2. 选择 **Pull Requests**打开拉取请求列表。
3. 打开标题类似 **Add missing documentation**或更具体名称的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，PR 会带有 **[WIP]** 标记。此时请等待 Copilot 完成；可能需要几分钟，可以先休息或回顾已学内容。

4. PR 准备就绪后，选择 **Files changed**标签页并审查更改。

   ![Files changed 标签页](../../../_images/shared-pr-files-changed.png)

5. 浏览更新后的代码，包括新建的 TSDoc 文档注释及其他文档。具体更改可能有所不同。

   审查时，请关注 TSDoc 文档注释、TypeScript约定和注释头。这些来自练习 2 开始时审查的自定义指令文件。

6. 更新审查无误后，返回 **Conversation**标签页并向下滚动。
7. 应会看到某些工作流正在等待批准。
8. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应进入 PR 检查队列。如果一切正常，应会看到单个 Astro 应用的项目检查通过。此过程可能需要几分钟。

## 向 GitHub Copilot 请求更改

与 PR 上的 Copilot 协作并非单向过程。开发者也可像标记团队成员一样在 PR 中或代码行内评论中标记 Copilot。Copilot 会看到评论并启动新会话处理更改。由于结果具有非确定性，本研讨会不提供固定提示文本。可考虑以下更新：

- 在每个代码文件顶部添加简要说明用途的注释头。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 创建 README，说明 Astro 应用结构。

1. 添加评论请求更改生成的文档，并像标记其他用户一样标记 **@copilot**。可使用上述建议，也可提出其他文档改进。
2. 选择 **View Session**观察 Copilot执行更新。注意 Copilot 会启动新会话进行修改。
3. 可选择 **Back to pull request**返回 PR。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，应会看到 PR 中出现新提交。
5. 选择 **Files changed**审查更改。

可继续迭代直至满意。满意后，可将 PR 从草稿变为准备审查，并合并到 main 分支。

![将 PR 变为准备审查](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为解决相关游戏详情页 issue 创建的 PR。

1. 在 GitHub.com 上返回存储库。
2. 选择 **Pull Requests**标签页。
3. 选择标题类似 **Show related games on the game details page**的 PR。
4. 选择 **Files changed**审查生成的代码。
5. 更新审查无误后，返回 **Conversation**标签页并向下滚动。
6. 应会看到某些工作流正在等待批准。
7. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流应进入检查队列。如果一切正常，应会看到单个 Astro 应用的项目检查通过。
9. **可选：**可在 Codespace 中切换到该分支并手动测试相关游戏功能。打开 Codespace终端并运行以下命令（将 `<branch-name>`替换为 Copilot 创建的分支名，例如 **copilot/fix-8**）：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot 已构建相关游戏功能。与之前一样，可迭代请求更新，例如调整相关游戏数量，或确保添加注释头和 TSDoc 文档注释（请注意，此任务是在更新自定义指令之前分配的！）。同样，可在 **Conversation**标签页添加评论进行请求，Copilot 会启动新会话处理。

## 审查可访问性功能

最后审查使用自定义可访问性智能体实现的可访问性功能。此 PR 应同时包含练习 3 分配的高对比度模式，以及练习 4 在 Mission control 中请求的浅色模式。

1. 在 GitHub.com 上返回存储库。
2. 选择 **Pull Requests**标签页。
3. 选择标题类似 **Add high contrast mode to website**的 PR。

> [!NOTE]
> 如果 Copilot仍在处理任务，PR 会带有 **[WIP]**标记。此时请等待 Copilot 完成。

4. 选择 **Files changed**审查生成的代码。
5. 审查实现时，特别关注：
   - 用于切换模式的切换 UI 组件。
   - 使用本地存储持久化用户偏好。
   - 高对比度和浅色模式的 CSS 或样式更改。
   - 可访问性属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript代码。

6. 更新审查无误后，返回 **Conversation**标签页并向下滚动。
7. 应会看到某些工作流正在等待批准。
8. 如果工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流应进入检查队列。如果一切正常，应会看到单个 Astro 应用的项目检查通过。
10. **可选：**可切换到此分支并在 Codespace中手动测试可访问性功能：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   然后启动应用，在浏览器中测试高对比度和浅色模式切换，确认功能符合预期，并在页面重新加载后仍保持设置。

可访问性自定义智能体帮助 Copilot 按照可访问性最佳实践实现这些功能。如果发现可访问性问题或改进项，可像前面的 PR 一样在评论中标记 **@copilot**请求更新。

## 可选练习——继续委派

如果能将真实待办事项交给云智能体并专注其他事务，效果最好。可向存储库中再添加一些 issue并分配给 Copilot，例如：

- 在游戏详情页创建支持者兴趣表。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

开发者已完成云智能体实践环境：

- **检查了此存储库附带的自定义指令文件**，以便观察其对云智能体输出的影响。
- **将 issue 分配给 Copilot 云智能体**，并观察其设置环境、规划并异步执行。
- **创建并使用自定义智能体**处理可访问性，并添加高对比度和浅色模式切换。
- **使用 Copilot 智能体页面作为 Mission control**，监控并在高对比度会话进行中引导工作。
- **审查并迭代云智能体的拉取请求**，使用 `@copilot`请求更改并批准工作流。

## 审查和后续步骤

已完成云智能体实践环境。如果希望继续探索，其他实践环境可补充这里练习的内容：

- [VS Code 实践环境](../../vscode/)——直接在 IDE 中探索 Copilot Chat Agent mode 和 MCP集成。
- [CLI 实践环境](../../cli/)——通过终端交付两个经过审查的更改，实践 Plan 和 Autopilot 模式、智能体技能、QA 自定义智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate`通往云智能体。

在自己的存储库中，可以尝试：

- 将重构或测试覆盖率 issue分配给云智能体。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
