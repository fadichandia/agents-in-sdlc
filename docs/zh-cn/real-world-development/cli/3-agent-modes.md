---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 确定实现方案，使用 Autopilot 根据 issue 构建筛选功能，并使用 Interactive mode 审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

开发者已在项目中添加了一个小功能。但更大的更改需要更完善的流程。幸运的是，GitHub Copilot CLI 可与组织现有流程配合，确保构建正确的内容并采用正确的方式。这是按典型智能体驱动开发流程工作的一系列课程中的第一课：开发者将从 issue 开始生成新功能，确保代码有效、功能符合预期，并最终成功合并。

> [!NOTE]
> 继续筛选功能工作流时，将使用同一个对话和分支。通常不同类型的文件应使用不同分支或拉取请求，但这里会采用简化方式，以便开发者专注于核心概念。

在本课中，开发者将：

- 从 GitHub issue 开始一次新的 Copilot 对话。
- 在 Plan mode 中明确需求。
- 使用 Autopilot mode 实现新功能。
- 审查代码。
- 在转发的浏览器中手动验证功能。

继续完善此功能时，开发者还将更新存储库指令、自定义现有 `quality-checks` 技能、添加 MCP 验证、创建 QA 智能体并创建功能 PR。

## 场景

Tailspin Toys 的目录正在扩大，访问者需要按类别和发行商筛选游戏。待办事项 issue 描述了该功能，但类别筛选条件的组合方式等细节在编码前需要达成一致。开发者将使用 Plan mode解决这些决策，然后使用 Autopilot 在限定范围内实现功能。

## 背景

在开发流程中引入 AI 编码智能体不会改变基本方法，反而会使这些方法更加重要。大多数开发者遵循以下流程：

1. 从描述待办工作的 issue 开始。
2. 制定需要构建内容的计划。
3. 构建并审查代码。
4. 运行测试以验证代码。
5. 手动验证新功能。
6. 创建拉取请求（PR）。
7. 代码审查完成且持续集成流程成功后合并代码。

> [!NOTE]
> 具体流程会因团队和组织而异，但大多数流程都属于上述主题的变体。

坚持这种标准流程，可确保 AI 生成的代码符合需求，并像人工编写的代码一样接受相同程度的审查。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 可循环切换模式：

- **Interactive**：开发者与智能体协作。智能体建议更改，并在继续前等待开发者输入。
- **Plan**：智能体首先制定计划，不允许编辑项目文件。
- **Autopilot**：智能体自主工作，包括编写代码、运行测试并迭代，直到认为任务完成。

先进入 Plan mode，审查计划，再使用 Autopilot 实现。

## 从 issue 开始

开始筛选工作前，返回 Codespace，确保存储库和终端已准备就绪。

1. 返回 Codespace。如果 Codespace 已停止，请先重启。
2. 确认星级评分 PR 已合并。
3. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
4. 更新 `main`，然后为筛选工作创建分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

6. 按 <kbd>Tab</kbd> 两次打开 **Issues** 标签页。
7. 按 <kbd>A</kbd> 显示所有 issue。
8. 使用方向键突出显示标题为 **Allow users to filter games by category and publisher** 的 issue。
9. 按 <kbd>C</kbd> 将 issue 添加到提示，并返回 **Session** 标签页。

注意提示现在以 `#7`（或相近编号）开头。使用 `#` 可将 GitHub issue 或拉取请求（PR）纳入上下文。

## 规划筛选功能

规划可让开发者在交给 Copilot 前明确功能实现或任务执行的方法。对于复杂任务，花一点时间规划始终是好主意。切换到 Plan mode，并请 Copilot 制定计划。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd> 切换到 Plan mode。确认提示下方的模式指示器显示 **Plan**。
2. 在上一步添加的 issue 引用后输入以下提示：

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot 会开始制定计划：先探索项目，再确定最佳实现方案。

3. 在此过程中，Copilot 可能询问筛选能力应如何工作。根据自己的偏好回答，没有唯一“正确”答案。
4. 计划完成后，按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划。
5. 上下滚动以审查计划。
6. 如果计划的某部分不符合自己的决策，请请 Copilot 修改。

## 批准 Autopilot

计划已经编写并审查完毕，现在可以实现它。让 Copilot 使用 Autopilot 完成工作。

Autopilot 会迭代解决问题，直到认为任务完成。

1. 选择 **Accept plan and build on autopilot (recommended)**，或已安装版本中名称相似的选项。
2. 确认提示下方的模式指示器显示 **Autopilot**。
3. 观察 Copilot 按既定计划迭代、生成代码并运行测试。

> [!NOTE]
> 批准后可能立即开始实现，因此先审查计划。如果 Copilot 报告缺少依赖项或端口冲突，先解决设置问题，再将检查视为完成。

## 审查并验证实现

代码生成后，应像审查其他代码一样审查，再合并。开发者将同时审查代码并运行网站，以确保一切正常。

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Interactive mode。确认模式指示器不再显示 **Plan** 或 **Autopilot**。
2. 输入 `/diff` 并检查筛选实现及测试。
3. 将结果与 issue 和规划期间做出的决策进行比较。
4. 代码审查完成后，按 <kbd>Esc</kbd>退出差异视图。
5. 审查项目检查的输出，并请 Copilot 修复所有失败项。

## 探索新功能

代码看起来不错，但能运行吗？像之前一样启动应用，并通过 Codespaces 转发的端口打开网站。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 尝试按类别筛选、按发行商筛选，以及在计划中约定的组合筛选。
4. 确认重置行为和无结果行为符合 issue 和开发者的决策。
5. 返回 Codespace，并请 Copilot 停止它启动的开发服务器。

## 总结和后续步骤

开发者使用不同对话模式构建并审查了一个功能。在本课中，开发者：

- 从 GitHub issue 发起了新的 Copilot 对话。
- 在 Plan mode 中明确了需求。
- 使用 Autopilot mode 实现了新功能。
- 审查了代码。
- 在转发的浏览器中手动验证了功能。

接下来，深入了解代码生成方式，并确保结果遵循文档化的实践：[使用自定义指令][next-lesson]。

## 资源

- [GitHub Copilot CLI 中的 Autopilot][autopilot]
- [Copilot CLI 命令参考][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
