---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agent の演習を開始する前に、環境を準備します。Tailspin Toys リポジトリのコピーを作成し、instruction files の編集と cloud agent が生成する作業のレビューに使用できる [codespace][codespaces] を起動します。

## ラボリポジトリをセットアップする

作成したコード用のリポジトリコピーを、[テンプレート][template-repository]から作成します。新しいリポジトリにはラボに必要なファイルが含まれます。

1. 新しいブラウザーウィンドウで [Tailspin Toys テンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの **Use this template** ボタンを選択し、**Create a new repository** を選択してリポジトリのコピーを作成します。

   ![Use this template ボタン](../../../_images/ex0-use-template.png)

3. GitHub または Microsoft が主催するイベントの一環としてワークショップを受講する場合は、メンターからの指示に従います。イベントに参加しない場合は、GitHub Copilot にアクセスできる organization に新しいリポジトリを作成します。

   ![リポジトリテンプレート設定を入力](../../../_images/ex0-repository-settings.png)

4. 後で参照するため、作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

## Codespace を作成する

次に codespace を使ってラボ演習を完了します。[GitHub Codespaces][codespaces]は、ブラウザーでコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全な IDE を提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の **Code** ボタンを選択します。

   ![Code ボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces** タブを選択し、**+** ボタンで新しい Codespace を作成します。

   ![新しい codespace を作成](../../../_images/ex0-create-codespace.png)

Codespace の作成には数分かかる場合があります。ただし、すべてのサービスを手動でインストールする場合と比べると大幅に短縮できます。この間に GitHub Copilot のほかの機能を確認してください。

> [!CAUTION]
> 次の演習で Codespace に戻ります。今のところブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップは codespace またはローカルの [dev container][dev-containers]内で実行できます。どちらでもスムーズな環境を得るために必要な前提条件がインストールされています。ローカルで実行する場合は、クローンしたリポジトリを VS Codeで開き、プロンプトが表示されたら **Reopen in Container** を選択します。Codespaces と同じ dev container が VS Codeに構築されます。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーを作成し、Copilot cloud agentと協力するための Codespace の作成を開始しました。

## 次のステップ

cloud agent が従うカスタム instructions を追加します。[演習 1 - カスタム instructions][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
