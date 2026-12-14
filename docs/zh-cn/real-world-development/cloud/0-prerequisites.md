---
title: "练习 0：前置准备"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要完成环境准备。开发者将创建自己的 Tailspin Toys 存储库副本，并启动可用于编辑指令文件和审查云智能体工作结果的 [codespace][codespaces]。

## 设置实验存储库

为要创建的代码建立存储库副本时，需基于[模板][template-repository]创建实例。新实例包含实验所需的全部文件，后续练习将使用该实例。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**，创建存储库副本。

   ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果当前研讨会由 GitHub 或 Microsoft 组织并由导师主持，请遵循导师提供的说明。否则，可在能够访问 GitHub Copilot 的组织中创建新存储库。

   ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录创建的存储库路径（**organization-or-user-name/repository-name**），后续实验中会用到该路径。

## 创建 codespace

接下来使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是基于云的开发环境，开发者可直接在浏览器中编写、运行和调试代码。它提供功能齐全的 IDE，并支持多种编程语言、扩展和工具。

1. 打开新创建的存储库。
2. 选择绿色的 **Code** 按钮。

   ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 标签页，再选择 **+** 按钮创建新的 Codespace。

   ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 通常需要几分钟，虽然这仍然比手动安装所有服务快得多。在等待期间，可以探索 GitHub Copilot 的其他功能，下一步将介绍这些功能。

> [!CAUTION]
> 后续练习还会返回 codespace。目前请将其保留在浏览器标签页中。

> [!NOTE]
> 本研讨会既可在 codespace 中运行，也可在本地 [dev container][dev-containers] 中运行。这两种方式都能确保环境预装所有必要前置依赖，以获得顺畅体验。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**。VS Code 会构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，开发者已创建实验存储库副本，并开始创建 codespace。后续将与 Copilot 云智能体一起使用该环境。

## 下一步

接下来添加云智能体遵循的自定义指令。继续学习 [练习 1 - 自定义指令][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [从模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
