---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]は、開発ワークフロー内の特定タスクや領域に合わせて作成された専門 AI アシスタントです。リポジトリの `.github/agents` フォルダー内の Markdown ファイルで定義し、特定作業を効果的に実行するための instructions、ベストプラクティス、コーディングパターン、ドメイン知識を提供できます。アクセシビリティ規格を強制するアクセシビリティエージェント、セキュアコーディングを適用するセキュリティエージェント、テストパターンを統一するテストエージェントなどをチームの知識として再利用できます。

カスタムエージェントは、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` に Markdown ファイルとして定義します。各ファイルには `name` と `description` を含む YAML frontmatter と、エージェントの動作、専門性、instructionsを記述する Markdown プロンプトがあります。

カスタムエージェントと[エージェントスキル][agent-skills-concept]は定義方法に一部重複があります。どちらも主に Markdown ファイルで AI に操作方法を示します。カスタムエージェントは作業者、スキルはツールとして捉えると区別しやすいです。

カスタムエージェントには独立したコンテキストウィンドウがあり、スキルやほかのエージェントを調整して作業できます。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトを確認・更新します。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AI を使う場合と同様に、環境とシナリオに合う方法をテストと反復で見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、次の内容を確認します。

- カスタムエージェントの定義方法。
- タスクをカスタムエージェントに割り当てる方法。

## シナリオ

Tailspin Toys は、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにします。ユーザーから、現在のダークテーマは文字と背景のコントラストが十分でなく読みづらいというフィードバックがあります。このアクセシビリティ課題に対し、デザインチームはユーザーがオンオフできるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件なので、できるだけ迅速に実装する必要があります。カスタムエージェントを使って機能を生成します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントがすでに作成されています。内容を確認し、Copilot をどのようにガイドするか理解します。

1. Codespace に戻り、`.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドを含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントでは `name` と `description` を含む frontmatter が必須です。

3. 次のセクションを確認します。
   - アクセシブルな Web サイト向けコード生成時の主要な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴と誤り。

## Issue を作成して割り当てる

mission controlは、環境内のすべてのエージェントを操作するための中央画面です。タスクを Copilot cloud agent に割り当て、監視し、方向を修正したり追加ガイダンスを提供したりできます。ハイコントラストモードの作成タスクを Copilot に割り当てます。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択します。
4. **Blank issue** を選択します。
5. タイトルを `Add high contrast mode to website` に設定します。
6. 説明を次のように設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択します。
9. カスタムエージェント一覧から **Accessibility agent** を選択します。

   ![カスタムエージェントと Accessibility の割り当てを示す cloud agent の画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## まとめと次のステップ

このレッスンでは、特定タスクやドメインに合わせた専門 AI アシスタントである GitHub Copilot の[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントを使うと、チームの専門知識と標準を再利用可能なエージェントとしてコード化し、特定作業を Copilot に効果的に実行させられます。

ハイコントラストモードの実装中に、mission controlから[エージェントセッションを監視して方向付け][next-lesson]します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [organization でカスタムエージェントを使用する準備][org-custom-agents]
- [enterprise でカスタムエージェントを使用する準備][enterprise-custom-agents]

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
