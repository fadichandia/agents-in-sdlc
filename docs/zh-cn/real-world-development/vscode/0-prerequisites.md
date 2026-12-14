---
title: "练习 0：前置准备"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要完成环境准备。开发者将创建自己的 Tailspin Toys 存储库副本、启动用于工作的 [codespace][codespaces]，并确认编辑器中的 GitHub Copilot Chat 已正常运行。

## 设置实验存储库

要为将创建的代码建立存储库副本，需要基于[模板][template-repository]创建实例。新实例包含实验所需的全部文件，后续练习将使用该实例。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**，创建存储库副本。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 组织并由导师主持，请遵循导师提供的说明。否则，可在能够访问 GitHub Copilot 的组织中创建新存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录创建的存储库路径（**organization-or-user-name/repository-name**），后续实验中会用到该路径。

> [!NOTE]
> **待办事项已准备就绪**
>
> 从模板创建存储库时，系统会自动创建包含 GitHub issues 的待办事项。整个研讨会都将从这些 issue 开始，无需自行创建。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是基于云的开发环境，开发者可直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建新的 Codespace。

   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 通常需要几分钟，虽然这仍然比手动安装所有服务快得多。在等待期间，可以探索 GitHub Copilot 的其他功能。

> [!CAUTION]
> 后续练习还会返回 codespace。目前请将其保留在浏览器标签页中。

> [!NOTE]
> 本研讨会既可在 codespace 中运行，也可在本地 [dev container][dev-containers] 中运行。这两种方式都能确保环境预装所有必要前置依赖。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**。VS Code 会构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和 Agent mode

要访问 GitHub Copilot Chat Agent mode，需要在 IDE 中安装 GitHub Copilot Chat 扩展。如果使用 GitHub Codespace，该扩展通常已经安装。

> [!TIP]
> 如果尚未安装 GitHub Copilot Chat 扩展，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装；也可以打开 VS Code 的扩展视图，搜索 **GitHub Copilot Chat**，然后选择 **Install**。

安装扩展后，可能需要使用 GitHub 帐户认证才能启用。

1. 返回 codespace。
2. 如果编辑器右侧尚未显示 Copilot Chat，请选择 codespace 顶部的 **Copilot Chat** 图标。
3. 在 Copilot Chat 窗口中输入 “Hello world”等消息并按 Enter。这样应能激活 Copilot Chat。
4. 如果尚未认证，系统会提示登录 GitHub 帐户。按照说明完成认证。

   ![Copilot Chat 认证提示示例](../../../_images/ex1-copilot-authentication.png)

5. 认证后，应会看到 Copilot Chat 窗口。

## 总结

恭喜，开发者已创建实验存储库副本，并开始创建 codespace。接下来将开始编写代码。

## 下一步

开始使用 Copilot。继续学习 [练习 1 - 自定义指令][next-lesson]，向 Copilot 传达项目约定。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
