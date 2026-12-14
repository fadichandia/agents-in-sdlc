---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 演習を開始する前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、作業用の [codespace][codespaces]を起動し、エディターで GitHub Copilot Chat が動作することを確認します。

## ラボリポジトリをセットアップする

[テンプレート][template-repository]からリポジトリのコピーを作成します。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** を選択してコピーを作成し、**Create a new repository** を選択します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講する場合は、メンターからの指示に従います。それ以外の場合は、GitHub Copilot にアクセスできる organization にリポジトリを作成します。

   ![リポジトリテンプレート設定を入力](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

> [!NOTE]
> **バックログは準備済みです**
>
> テンプレートからリポジトリを作成すると、GitHub Issue のバックログが自動的に作成されます。ワークショップ全体でそれらの Issue を使用します。

## Codespace を作成する

[GitHub Codespaces][codespaces]はブラウザーでコードを作成、実行、デバッグできるクラウドベースの開発環境です。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

   ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** を選択して新しい Codespace を作成します。

   ![新しい codespace を作成](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 次の演習で Codespace に戻ります。今のところブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの [dev container][dev-containers]で実行できます。どちらでも必要な前提条件が設定されています。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、プロンプトが表示されたら **Reopen in Container** を選択します。

## GitHub Copilot Chat とエージェントモードを使用する

GitHub Copilot Chat エージェントモードを利用するには、IDE に GitHub Copilot Chat 拡張機能が必要です。GitHub Codespace を使用している場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat 拡張機能がインストールされていない場合は、[Visual Studio Code Marketplace][copilot-chat-extension]からインストールできます。または VS Codeの拡張機能ビューを開き、**GitHub Copilot Chat** を検索して **Install** を選択します。

1. Codespace に戻ります。
2. エディターの右側に Copilot Chat が表示されていない場合は、Codespace 上部の **Copilot Chat** アイコンを選択します。
3. Copilot Chat ウィンドウに「Hello world」などのメッセージを入力し、<kbd>Enter</kbd>を押します。
4. 認証されていない場合は、GitHub アカウントへのサインインを求められます。指示に従って認証します。

   ![Copilot Chat 認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chat ウィンドウが表示されます。

## まとめ

ラボリポジトリのコピーを作成し、コーディング作業に使用する Codespace の準備を開始しました。

## 次のステップ

[演習 1: カスタム instructions][next-lesson]に進み、プロジェクトの規約を Copilot に設定します。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[next-lesson]: ../1-custom-instructions/
