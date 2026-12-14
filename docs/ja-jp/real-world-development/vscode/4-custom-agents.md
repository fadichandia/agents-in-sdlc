---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]は、開発ワークフロー内の特定タスクやドメインに合わせた専門 AI アシスタントです。リポジトリの `.github/agents` フォルダーに Markdown ファイルを定義することで、特定の作業を効果的に実行する instructions、ベストプラクティス、コーディングパターン、ドメイン知識を Copilot に提供できます。

カスタムエージェントは `.github/agents` または `~/.copilot/agents` の Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter と、動作、専門性、instructions を定義する Markdown プロンプトがあります。

### カスタムエージェントとエージェントスキルの比較

カスタムエージェントと[エージェントスキル][agent-skills-concept]には論理的な重複があります。どちらも主に Markdown ファイルで定義され、AI の操作方法を示します。区別として、カスタムエージェントは作業者、スキルはツールです。

カスタムエージェントには独立したコンテキストウィンドウがあり、作業の一部としてスキルやほかのエージェントを調整できます。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトを確認・更新します。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。環境とシナリオに合う方法をテストと反復で見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにします。ユーザーから、現在のダークテーマは文字と背景のコントラストが不足して読みづらいというフィードバックがあります。デザインチームはユーザーがオンオフできるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件なので、できるだけ迅速に実装します。カスタムエージェントを使って機能を生成します。

この演習では、次の内容を学習します。

- 既存のアクセシビリティカスタムエージェントを確認する。
- Copilot Chatでアクセシビリティエージェントを使い、ハイコントラストモードを実装する。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントがすでに作成されています。内容を確認し、Copilot をどのようにガイドするか理解します。

Codespace に戻り、ターミナルを開いてアクセシビリティ作業用の新しいブランチを作成します。フィルター PR は演習 3のまま別に維持します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは `name` と `description` を含む frontmatter が必須です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイト向けコード生成時の主要な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と誤り。

## Copilot Chatでカスタムエージェントを使用する

VS Codeは `.github/agents` に定義されたすべてのカスタムエージェントを Copilot Chat のエージェントドロップダウンに表示します。エージェントを選択すると、その instructions とツールを使用するチャットセッションになります。

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** を選択してクリーンな会話を開始します。

1. エージェントドロップダウンで **Agent** を選択します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャット下部のエージェントドロップダウンを選択します。既定では **default** が表示されます。
3. 一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティエージェントに送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを確認し、変更案を提示し、プロジェクトファイルへ編集を適用します。
6. **Files changed** インジケーターでエージェントが変更したファイルを確認します。

> [!NOTE]
> 作業には数分かかる場合があります。エージェントは Astro コンポーネント、CSS、関連テストなどの既存ファイルを編集します。

次の演習でこの作業をレビューし、方向付けします。

## まとめと次のステップ

このレッスンでは、特定タスクやドメインに合わせた GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。

- カスタムエージェントの定義方法を学習した。
- Copilot Chatエージェントモードでカスタムエージェントを使用した。

次は、[エージェントの作業を監視して方向付け][next-lesson]し、変更をレビューしてライトモード切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Codeのカスタムエージェント][custom-agents-vscode]
- [カスタムエージェント構成][custom-agents-config]
- [awesome-copilot のカスタムエージェント][awesome-copilot-agents]

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
