---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与生成式 AI 协作时，上下文至关重要。如果任务必须按特定方式完成，就应让 Copilot 可以获取相应指导。[指令文件][instruction-files]不仅说明开发者希望得到**什么**代码，还说明代码应**如何**组织。筛选功能已经构建完成，接下来将探索 Copilot 使用的指令、添加文档标准，并将标准应用于代码。

在本课中，开发者将：

- 探索存储库指令和路径限定指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码规范。
- 查看指令文件对代码的影响。

## 场景

优秀的开发团队会制定开发实践指南和要求。Tailspin Toys 包含以下规定：

- 注释应说明意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中的导出函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；存在可注入的 `db` 参数时也应说明。
- 可复用 Astro 组件应说明 `Props` 合约；相关代码变化时，注释应保持同步。
- 应保留现有格式化和 lint 指导。

通过指令文件，开发者可确保 Copilot 获取正确信息，并按照突出强调的实践执行任务。

## 指令文件

自定义指令用于向 Copilot 提供上下文和偏好，使它更好地理解开发者的编码风格和要求。此功能可帮助开发者获得更相关的建议和代码片段。开发者可为整个存储库创建指令，也可为特定文件类型创建任务级上下文。

指令文件有两种类型：

- `.github/copilot-instructions.md`：发送给 Copilot 的单个指令文件，适用于存储库的**每个**请求。该文件应包含大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md`：针对特定语言、文件类型或任务提供指南。

> [!NOTE]
> 其他指令格式及支持情况因环境而异。依赖特定格式前，请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索本项目中的自定义指令文件

入门项目已包含一组指令文件。先行探索现有文件，再进行更改，以观察更改的影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器中（不是终端）打开 `.github/copilot-instructions.md`。
3. 阅读文件，注意项目简介和编码指导。这些指令适用于本存储库中的每次 Copilot 交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。注意其中包含 Astro 文件、Drizzle 数据层、测试等方面的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，该字段设置确定指令适用于哪些文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，注意它对其他指令文件和现有项目文件的引用。这样可以将大型指令集拆分为较小的可复用文件，并指向 Copilot 可遵循的示例。

## 更新指令文件以符合团队要求

现有文件是一个良好起点，但仍有空白。接下来修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到标题为 **Code formatting guidance** 的部分，通常位于第 35 行附近。
2. 将以下内容添加为最后一个项目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选对话，使 Copilot 从新的指导开始，同时保留功能上下文。

1. 如果筛选对话仍在打开状态，输入 `/exit`关闭它。Copilot CLI 会自动保存对话。
2. 在位于 `game-filters-cli` 分支的存储库根目录中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如出现提示，选择筛选对话，并确认已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并逐一阅读已更改的 TypeScript 文件。注意新生成的 TSDoc 注释，并确认其准确解释了代码。

## 总结和后续步骤

开发者探索了 Copilot CLI 如何从指令文件获取上下文，并将新标准应用于功能。具体而言，开发者：

- 探索了存储库指令和路径限定指令文件如何传递给智能体。
- 更新了指令文件，确保遵循编码规范。
- 查看了指令文件对代码的影响。

接下来，[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保始终一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot——指令文件等资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
