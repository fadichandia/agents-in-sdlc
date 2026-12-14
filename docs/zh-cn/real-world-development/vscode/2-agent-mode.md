---
title: "练习 2 - 使用 Copilot Agent Mode 添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要更新多个文件并执行测试等操作。开发者的流程通常包括定位必要文件、进行更改、运行测试、调试、找出遗漏的文件，再进行另一轮更新……如此循环。

这正是 Copilot Agent Mode发挥作用之处。

Copilot Agent Mode 具备在 IDE 中自主工作的能力。它的行为类似开发者：先探索现有项目结构，再执行必要更新、运行测试等任务，并自动修复发现的错误。接下来探索如何使用 Agent Mode 为网站引入新功能。

> [!NOTE]
> Agent mode 和 cloud agent 虽名称相近，但面向两种不同体验。Agent mode 在 IDE 中执行任务，反馈周期短且可与开发者交互；cloud agent 则像团队成员一样异步工作，通过 issue 和拉取请求与开发者互动。

在本练习中，开发者将了解：

- Copilot Agent Mode 如何探索项目、识别相关文件并协调进行更改。
- GitHub Copilot Agent Mode 如何跨用户界面和数据层实现新功能。
- 如何在合并代码前审查 Copilot Agent Mode生成的更改和测试。

## 场景

随着游戏数量增长，开发者希望允许用户按类别和发行商筛选。上一练习已添加发布商辅助函数，现在将使用 Copilot Agent Mode完成剩余的数据层、用户界面和测试工作。

##运行 Tailspin Toys 网站

开始修改前，先探索 Tailspin Toys网站，了解当前功能。

该网站是面向桌游开发者主题的众筹平台，可列出游戏并显示游戏详情。网站是一个单一 Astro应用，会在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM直接在 frontmatter中查询本地 SQLite数据库；没有独立后端 API或客户端 UI框架。可复用数据访问辅助函数位于 `src/lib/`中，交互功能通过使用标准 DOM API的少量限定作用域 Astro `<script>`添加。

### 启动网站

为简化网站运行，项目提供了启动单一 Astro开发服务器的 `npm run dev`任务。可在 GitHub Codespace中按以下步骤运行：

1. 返回 codespace，确认已位于上一练习后的 `main`分支。
2. 在 Codespace中按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端窗口。
3. 创建并切换到筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro开发服务器准备就绪后，应会看到类似以下内容的横幅：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果出现对话框提示打开 `http://localhost:4321`浏览器窗口，请选择 **x**关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），选择终端中的 Astro服务器地址 `http://localhost:4321`打开网站。

> [!NOTE]
> 在 codespace中，选择终端中的 localhost链接会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是通往当前托管网页服务器的 codespace私有隧道。

### 浏览网站

网站运行后，可探索其功能。主要功能包括：

- **主页**：显示带标题、图片和描述的桌游列表。
- **游戏详情页**：选择游戏后，会进入包含标题、描述、发行商和类别等详细信息的页面。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat面板并选择 **New Chat**启动干净的对话。模式和模型选择因练习而异，相关步骤会明确说明。

初始网站可运行，但开发者希望通过新功能增强它。先审查待办事项。设置项目模板时已自动创建 issue 待办事项；请 GitHub Copilot 显示这些项目。

1. 在 Chat视图的智能体下拉菜单中选择 **Agent**。**Agent**智能体可自主规划和实现跨文件更改、运行终端命令并调用工具。

   ![Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 在可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并不表示偏好特定模型。编写研讨会时使用的是 Claude Sonnet 4.5，因此将其纳入说明。目标是让代码建议保持相对一致，以获得良好体验。但由于大型语言模型具有概率性，收到的建议可能与说明不完全相同，这是正常且符合预期的。

> [!NOTE]
> 由于大型语言模型具有概率性，Copilot可能使用不同 MCP命令，但仍应能完成任务。

3. 将以下提示发送给 Copilot，询问待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**运行列出所有 issue的命令。
5. 审查生成的 issue列表。

注意 Copilot根据它认为对用户最有用的程度对项目进行了优先级排序。

## 审查指令文件

在让智能体生成代码前，应审查将用于提供项目上下文的指令文件。开发者将使用包含如何为网站添加功能的上下文的[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)文件。

1. 在 codespace中打开 `.github/instructions/ui.instructions.md`。
2. 注意它对添加功能的整体指导，包括：
   - 架构概述。
   - 组件设计、可测试性和可访问性原则。
   - 指向 Astro、Tailwind CSS和 Drizzle等多种文件类型指令的链接。

> [!TIP]
> 指令文件可引用其他指令文件和项目文件。路径相对于指令文件位置，因而可实现复用、拆分复杂指令并提供示例和模板。

## 实现筛选功能

完成筛选至少需要进行三项更新：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页以引入筛选 UI。

此外，在合并代码前，测试必须运行且通过。Copilot Agent Mode可执行这些任务！

1. 可继续使用当前 Copilot对话，也可选择 **New Chat**启动新对话。
2. 选择 **Add Context**、**Instructions**，再选择 **ui**指令文件。

   ![选择 UI 指令文件示例截图](../../../_images/ex3-select-instructions-file.png)

3. 确保 Chat视图的智能体下拉菜单仍选择 **Agent**。

   ![Chat视图中智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 确保仍选择 **Claude Sonnet 4.5**。
5. 根据待办事项中的相关 issue发送以下提示，请 Copilot实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot开始探索项目并定位所需功能相关文件，包括数据层辅助函数、UI和测试。随后开始修改文件并运行测试。

   ![Copilot探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot会执行探索项目、修改文件和运行测试等多个任务。根据任务和代码库复杂度，可能需要几分钟。期间，代码编辑器可能出现 **Keep**和 **Undo**按钮。完成后，所有更改都会有 **Keep**或 **Undo**选项，无需在工作进行中逐项选择。

7. Copilot提示运行测试时，选择 **Continue**。

   ![Copilot Chat面板询问用户是否愿意运行测试的截图](../../../_images/ex3-agent-mode-run-tests.png)

8. 此过程中可能出现暂停，甚至测试失败。这是正常现象！Copilot会在代码生成和测试之间反复迭代，直到完成任务且未检测到错误。

   ![包含 Copilot Agent Mode完整 Chat会话的截图](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 浏览生成的代码，检查潜在问题。

> [!CAUTION]
> 评审 Copilot或其他 AI工具生成的代码始终很重要。

10. 返回正在运行网站的浏览器，探索新功能。
11. 确认一切正常并审查代码后，在 Copilot Chat窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习探索了如何使用 GitHub Copilot Agent Mode为 Tailspin Toys网站添加新功能。开发者了解了：

- GitHub Copilot Agent Mode如何跨用户界面和数据层实现新功能。
- Copilot Agent Mode如何探索项目、识别相关文件并协调更改。
- 如何在合并代码前审查 Copilot Agent Mode生成的更改和测试。

现在[使用 Playwright MCP服务器测试功能][next-lesson]并为功能创建拉取请求。

### 额外探索练习——实现分页

随着游戏数量增长，需要启用分页。使用本练习所学技能，请 Copilot更新网站以实现分页。实现时可考虑：

- 遵循现有最佳实践，包括现有指令文件。
- 决定如何实现分页，包括是否允许用户选择页大小或使用固定页大小。
- 在提示中提供足够指导，以按期望方式实现功能。
- 可能需要与 GitHub Copilot迭代、请求更改并提供上下文。这是使用 Copilot的正常流程！

## 资源

- [Copilot ask、edit 和 agent modes：用途与选择时机][choose-mode]
- [VS Code中的 Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
