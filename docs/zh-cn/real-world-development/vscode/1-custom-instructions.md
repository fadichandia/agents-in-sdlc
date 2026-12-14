---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置准备][previous-lesson] · [下一课：Agent mode →][next-lesson]

与生成式 AI 协作时，上下文至关重要。如果任务必须按特定方式完成，或 Copilot 应了解背景信息，就应确保这些上下文可以被访问。与 Copilot共享特定上下文有多种方式，其中[指令文件][instruction-files]用于指导代码生成。

在本练习中，开发者将：

- 了解项目级上下文、编码指南和文档标准如何通过存储库自定义指令及路径限定指令文件传递给 Copilot。
- 在现有指令下生成筛选的第一个数据切片（发布商辅助函数）。
- 向 `.github/copilot-instructions.md`添加新的存储库级标准。
- 重复相同提示，观察生成代码如何采用新标准。
- 将指令更新和筛选切片提交到 `main`，以便下一练习使用更新后的指导。

> [!CAUTION]
> 生成代码可能偏离所设置的部分标准。Copilot具有非确定性。本练习旨在观察更新指令后行为趋势发生变化，而不是要求逐字符匹配输出。

## 指令文件

### 场景

优秀的开发团队会制定开发实践指南和要求。Tailspin Toys 包含：

- 数据层始终需要单元测试。
- UI 应采用深色模式并呈现现代感。
- 应使用 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过指令文件，开发者可确保 Copilot 获取与上述实践一致的信息。

### 自定义指令

自定义指令可为 Copilot 提供上下文和偏好，使其更好地理解开发者的编码风格和要求。开发者可指定首选编码约定、库和注释类型，也可为整个存储库或特定文件类型创建任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：发送给每个存储库请求的单个指令文件，应包含大多数 Copilot 聊天或 CLI 请求都适用的项目级信息。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，为特定语言（如 TypeScript 或 Astro）或任务提供指南。

> [!NOTE]
> 在 IDE 中，指令文件仅用于 Copilot Chat 中的代码生成，不用于代码补全或下一编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体会在生成代码时使用存储库级指令和带 `applyTo`frontmatter 的 `*.instructions.md`文件。
>
> Copilot还[支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出本研讨会范围，但示例项目提供了代表性方法：

- 将 `copilot-instructions.md`聚焦于项目级指导，例如项目用途、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro组件、数据层）或特定任务提供具体指令。
- 使用自然语言，清楚说明指导，并提供代码应如何以及不应如何编写的示例。

没有唯一的指令文件创建方式；应通过实验找出适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护完善的指令文件集合。可关注本项目中的 [UI 更新][ui-instructions]和 [Astro][astro-instructions]指令。
>
> 如需模板或起点，可探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体等资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

花一点时间阅读此存储库附带的指令文件。

1. 打开 `.github/copilot-instructions.md`。
2. 阅读项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure**等部分。在 **Code standards**下注意嵌套的 **GitHub Actions Workflows**指导。
3. 打开 `.github/instructions`文件夹，浏览其中的文件。注意其中包含 Astro、Drizzle数据层、测试等指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段；该字段相对于存储库根目录设置 glob。例如，匹配 `**/*.test.ts`的任何 TypeScript测试文件都会应用此指令。
5. 阅读为项目创建单元测试的指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中引用的其他指令文件（如 `unit-tests.instructions.md`）及现有项目文件；其中的路径相对于指令文件，而不是存储库根目录。

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了项目编码标准，但尚未要求在代码中添加文档。后续步骤将添加 TSDoc文档注释和文件注释头规则。

## 创建更改分支

遵循最佳实践，为更改创建分支。

1. 返回上一练习中的 codespace。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新指令*之前*使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 开始下面的练习前，返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat**启动干净的对话。模式和模型选择因练习而异，相关步骤会明确说明。

为查看自定义指令的影响，先在当前指令文件下发送提示。稍后更新指令并发送相同提示，观察差异。

1. 关闭之前练习中打开的编辑器标签页，使 Copilot只获取需要的上下文。
2. 打开 `src/lib/publishers.ts`，使 Copilot知道辅助函数应放在哪里。
3. 在 Chat视图的智能体下拉菜单中选择 **Agent**，以允许 Copilot应用文件更改。

   ![Chat视图中的智能体选择器截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，通常涉及辅助函数文件及其测试。
6. 注意建议的辅助函数是一个类型化函数：第一个参数是 `db`客户端，返回类型化发布商数组；这来自 `.github/instructions/drizzle.instructions.md`中的数据层约定（适用于 `src/lib/*.ts`）。
7. 注意建议代码**缺少** TSDoc文档注释和文件级注释头。

> [!CAUTION]
> 由于 Copilot具有概率性，即使未明确要求，它也可能添加文档注释。若发生这种情况，不影响本练习；重点仍是更新指令后的一致性改进。

## 添加新的存储库标准

如前所述，`.github/copilot-instructions.md`用于为 Copilot提供项目级信息。接下来记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，通常位于第 27 行附近。注意它记录了项目编码标准，但尚无内嵌文档规则，这就是生成的辅助函数没有文档注释的原因。
3. 在现有标准正下方添加以下 Markdown：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，指令文件可在存储库级别（`.github/copilot-instructions.md`）提供全局指导，也可使用 `*.instructions.md`针对特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级标准，因此应放在存储库级文件中。

## 重复提示并观察变化

1. 返回 Copilot Chat并选择 **New Chat**清空上下文。
2. 再次打开 `src/lib/publishers.ts`使 Copilot聚焦于正确文件。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 注意建议文件现在可能以类似以下注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 注意建议函数现在可能包含类似以下 TSDoc注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

开发者现已引导 Copilot 遵循新的项目标准，并将其应用于下一练习所依赖的真实代码。

## 提交指令并推送分支

指令文件与存储库中的任何资源一样，需要使用与其他项目内容相同的源代码管理方法。现在提交并推送分支。

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新的终端窗口。
2. 在终端中运行以下命令确认指令更新和辅助函数更改：

   ```bash
   git status
   ```

3. 暂存并提交指令更新及 Copilot为辅助函数基础更改的每个文件：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，应创建拉取请求，并将其关联到待办事项中的文档标准 issue。虽然可以手动创建，但 Copilot 可借助项目中已连接的 GitHub 工具代为完成：查找 issue、创建关联该 issue 的 PR，然后合并。

> [!NOTE]
> 这是 Copilot首次代表开发者操作 GitHub的练习。项目模板已在工作区中连接 GitHub工具；首次使用某项工具时，VS Code可能提示登录 GitHub。按照提示允许即可。在后续 MCP练习中会学习此连接的工作原理。

1. 在 codespace中打开 Copilot Chat。
2. 按 <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）打开 Copilot Chat视图，并确保智能体选择器中选择了 **Agent**。
3. 请 Copilot查找与更新指令文件相关的 issue，并从当前分支创建描述指令更新和发布商辅助函数基础的 PR：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot会开始查找 issue并创建 PR。
5. 当提示 **Allow** Copilot替开发者执行 GitHub操作时，根据具体操作审查并选择 **Allow**。
6. PR 创建后，请 Copilot合并 PR并将本地分支切回 main：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. 当提示 **Allow** Copilot执行 GitHub操作和 shell命令时，根据具体操作审查并选择 **Allow**。

开发者现已借助 GitHub Copilot创建并合并了拉取请求！

## 总结和后续步骤

开发者探索了 Copilot如何从项目的指令文件获取上下文，并在 VS Code中使用 Copilot Chat：

- 发送代码生成提示并观察现有指令下的输出。
- 向 `.github/copilot-instructions.md`添加新的存储库级标准。
- 重复相同提示并观察建议代码采用新标准。
- 将指令更新和辅助函数基础提交到 `main`，供下一练习使用。

接下来，在 [Agent mode][next-lesson]中应用这些指令，让 Copilot在代码库中添加新功能。

## 资源

- [GitHub Copilot 自定义指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 个人自定义指令][personal-instructions]
- [Awesome Copilot——指令文件等资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
