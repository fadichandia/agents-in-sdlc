---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置准备][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

与生成式 AI 协作时，上下文至关重要。如果任务必须按特定方式完成，或 Copilot 应了解背景信息，就应确保这些上下文可以被访问。[指令文件][instruction-files]正是提供此类指导的方式，使 Copilot 不仅理解开发者要做**什么**，也理解应**如何**完成。

在本练习中，开发者将：

- 了解项目级上下文、编码指南和文档标准如何通过存储库自定义指令及路径限定指令文件传递给 Copilot。
- 向 `.github/copilot-instructions.md`添加新的存储库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 实践环境不同，本练习不会运行 before/after 提示进行直接比较：Copilot 云智能体会在 GitHub issue 上异步工作，难以实时并排展示影响。开发者将在稍后审查云智能体创建的拉取请求时，看到指令文件产生的效果。

## 指令文件

### 场景

优秀的开发团队会制定开发实践指南和要求。Tailspin Toys 现有以下规定：

- 数据层始终需要单元测试。
- UI 应采用深色模式并呈现现代感。
- 应使用 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过指令文件，开发者可确保 Copilot 获取与上述实践一致的正确信息。

### 自定义指令

自定义指令可为 Copilot 提供上下文和偏好，使其更好地理解开发者的编码风格与要求。开发者可指定首选编码约定、库以及注释类型，也可为整个存储库或特定文件类型创建任务级上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：发送给每个存储库请求的单个指令文件，应包含大多数 Copilot 聊天或 CLI 请求都适用的项目级信息，例如技术栈、构建内容概述、最佳实践和全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，为特定语言（如 TypeScript 或 Astro）或任务（如创建 UI 组件或新增单元测试）提供指南。

> [!NOTE]
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时，会同时使用存储库级指令和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [支持使用其他标准的指令文件][custom-instructions-support]，包括 AGENTS.md 和 CLAUDE.md。

### 管理指令文件的最佳实践

创建指令文件的完整讨论超出本研讨会范围，但示例项目提供了代表性方法。概括而言：

- 将 `copilot-instructions.md`聚焦于项目级指导，例如项目用途、项目结构和全局编码标准。
- 使用 `*.instructions.md`为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体指令。
- 使用自然语言，使指导清晰，并提供代码应如何以及不应如何编写的示例。

创建指令文件没有唯一正确方式；应通过实验找出最适合项目的方法。

> [!TIP]
> 每个使用 GitHub Copilot 的项目都应维护一组完善的指令文件。本项目包含 [UI 更新][ui-instructions]、[Astro][astro-instructions]等多种任务指令。
>
> 如需模板或起点，可探索 [awesome-copilot][awesome-copilot]，其中包含指令文件、自定义智能体等资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索项目中的自定义指令文件

花一点时间阅读此存储库附带的指令文件：一个核心 `copilot-instructions.md`，以及用于各类任务的多个 `*.instructions.md` 文件。在编辑器或 GitHub Web UI 中打开这些文件。

1. 打开 `.github/copilot-instructions.md`。
2. 阅读项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards**下注意嵌套的 **GitHub Actions Workflows**指导。这些内容适用于开发者与 Copilot 的交互。
3. 打开 `.github/instructions`文件夹。注意其中包含 Astro 文件、Drizzle 数据层、测试等指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo`字段，该字段相对于存储库根目录限定指令适用范围。例如，任何 TypeScript 测试文件（如匹配 `**/*.test.ts`）都会匹配。
5. 阅读此文件中为项目创建单元测试的指令。
6. 最后打开 `.github/instructions/drizzle.instructions.md`并滚动到底部。注意其中引用的其他指令文件（如 `unit-tests.instructions.md`）以及项目现有文件。这样可以拆分大型指令集，并指向 Copilot 生成代码时应遵循的示例。（其中的路径相对于指令文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md`中的 **Code formatting requirements**部分记录了项目编码标准，但尚未要求在代码中添加文档。后续步骤将添加 TSDoc 文档注释和文件注释头规则。

## 添加新的存储库标准

接下来进行本练习唯一的实际编辑：添加一条项目级规则，要求在代码中使用 TSDoc 文档注释和文件级注释头作为文档。云智能体在后续练习处理开发者分配的 issue 时，会读取此规则。

在编辑前，先创建分支（云智能体会读取 issue 所针对分支上的指令，但仍应干净地提交更改）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md`用于为 Copilot 提供项目级信息。接下来记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements**部分，通常位于第 27 行附近。注意它记录了项目编码标准，但尚无内嵌文档规则，这就是前面生成的辅助函数没有文档注释的原因。
3. 在现有标准正下方添加以下 Markdown：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 与上一课一样，指令文件可在存储库级别（`.github/copilot-instructions.md`）提供全局指导，也可使用 `*.instructions.md`针对特定语言、文件类型或任务提供指导。刚添加的文档注释规则属于项目级标准，因此应放在存储库级文件中。

## 提交、推送并合并指令更新

云智能体从 issue 所针对的分支读取指令文件。在下一练习分配 issue 时，Copilot 会以 `main`为基础创建分支，因此指令更改必须合并到 `main`才会生效。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud`到 `main`的拉取请求并合并。此后，云智能体处理下一练习中的 issue 时会读取这些指令。

> [!TIP]
> 如果希望在本研讨会中直接在 `main`上工作，可以跳过分支并直接提交到 `main`。分支步骤在这里是为了让研讨会模拟真实项目中的处理方式。

## 总结和后续步骤

开发者已探索项目中的 Copilot 如何从指令文件获取上下文，并向 `.github/copilot-instructions.md`添加了新的存储库级标准。本实践环境后续的云智能体拉取请求将体现该标准。

接下来，[将第一个 issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的指令文件][instruction-files]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [编写更好自定义指令的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——指令文件、自定义智能体等资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
