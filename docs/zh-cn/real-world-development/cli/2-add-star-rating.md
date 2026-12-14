---
title: "第 2 课 - 添加星级评分：快速入门"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发的浏览器中审查，并将其合并为第一个拉取请求。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在已安装 Copilot CLI 并尝试过一次对话，接下来可以开始对项目进行第一次更改。操作保持简单：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示。开发者将请智能体展示评分，审查更改，并将其合并为第一个拉取请求。

在本课中，开发者将：

- 在功能分支上发起一次专注的 Copilot 对话。
- 请智能体对项目进行小幅修改。
- 使用 `/diff` 审查更改。
- 运行应用并在转发的浏览器中确认更改。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以具有星级评分，而且该评分已在游戏详情页显示。不过，主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身，开发者将让智能体在每张卡片上显示现有评分——这是一个很小且独立的更改，非常适合第一次会话。

## 对话结构

**对话**是开发者使用 Copilot CLI 完成任务的工作区。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，不会创建专用工作树。已保存的对话可用于稍后继续同一讨论，而文件和分支仍是磁盘上的普通 Git 状态。

一次对话中会看到三类内容：开发者的提示和智能体的回复；智能体探索及编辑文件时的工具活动；以及可使用 `/diff` 检查的更改。

## 发起对话并请求更改

现在发起一次新对话，开始实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果尚未启动 Copilot，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已启动新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件，并创建必要代码。开发者现已使用 Copilot CLI 添加了一个新功能！

## 审查差异

即使是小更改，合并前也应审查所有 AI 生成的更改。现在直接在 Copilot CLI 中审查更改。

1. 输入 `/diff` 并检查每个已更改的文件。
2. 确认游戏卡片在评分存在时显示数值，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖了两种状态。
4. 审查 Copilot 已运行检查的结果，并请它修复所有失败项。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异屏幕。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此生成的代码可能有所不同。应审查行为，而不是期待某一种精确实现。

## 检查更改

不能只阅读代码并假定其有效。请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检验更新后的用户界面（UI）。

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示满分为 5 分的评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能现已创建！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 在创建 PR 时会推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL 打开 PR。
4. 审查已更改的文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！开发者已使用 GitHub Copilot CLI 完成了第一个更改！具体而言，开发者：

- 在功能分支上发起了一次专注的 Copilot 对话。
- 指示智能体对游戏卡片进行小幅修改。
- 使用 `/diff` 审查了更改。
- 运行应用并在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，[从筛选 issue 开始并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
