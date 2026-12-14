---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instructions][previous-lesson] |
|:--|

多くの組織には技術的負債があります。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残る機能要求などがあります。GitHub Copilot cloud agent は、コード更新や機能追加などのタスクを自律的に実行し、完了後に人間の開発者がレビューする draft PR を作成します。

この演習では、次の内容を確認します。

- コード生成用環境のカスタマイズ。
- 操作を安全に実行する方法。
- 明確なスコープを持つ Issue の重要性。
- Issue を Copilot に割り当てる方法。

## シナリオ

Tailspin Toysには技術的負債があります。最初のサイト作成を依頼した契約業者によるドキュメントは不十分で、ほとんどありません。最初のステップとして、アプリケーション内のすべてのエクスポート関数に TSDoc ドキュメントコメントを追加します。

デザインチームはゲーム発見機能を改善します。各ゲームの詳細ページに、同じカテゴリーのほかのゲームを表示し、ユーザーがサイト内を継続して閲覧できるようにします。最初は完全な実装ではなく、UX の受け入れテストに使える状態を目指します。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、Copilot は進捗を追跡する draft pull request を作成し、環境をセットアップして作業を開始します。作業中でも完了後でもセッションを確認でき、レビュー対象が準備できると pull request で通知されます。

## スコープを明確にすることの重要性

GitHub Copilotにも考えることは必要です。単純に見える操作でも、詳細を確認すると複雑になる場合があります。[Copilot cloud agent のタスクスコープの作成方法][cloud-agent-best-practices]に注意し、作業を段階的に進めて学習、試行、調整を行ってください。生成 AI を導入してもソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム instructions

前の演習でカスタム instructions と Copilotへのガイダンス方法を確認しました。GitHub Web UI または実行中の Codespaceで次のファイルを読み取り専用で確認します。

- `.github/copilot-instructions.md`: TypeScript の規約と TSDoc ドキュメントコメントに関する **Code standards** を確認します。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter が instructions の対象を `**/*.test.ts` に限定することを確認します。

次のセクションで `Code lacks documentation` Issue を割り当てる際、生成される pull request に TSDoc コメント、TypeScript規約、ファイルヘッダーが含まれるか確認します。

## Copilot cloud agent の開発環境をセットアップする

コード作成には、通常特定の環境とセットアップスクリプトが必要です。GitHub Issue を Copilot に割り当てる場合も同じです。

cloud agent は作業環境に [GitHub Actions][github-actions]を使用します。[特別なセットアップワークフロー][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に作成し、作業開始前に必要な開発ツールと依存関係を準備できます。このラボでは事前構成済みです。Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザー、単一の Astro アプリ用に移行とシード済みの SQLite データベースを利用できます。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

このワークフローには、Copilot が作業を開始する前に GitHub Actions で実行される `copilot-setup-steps` ジョブが1つ含まれます。`workflow_dispatch` により、リポジトリの **Actions** タブから手動実行して動作を確認できます。
このワークフローは通常の GitHub Actions ワークフローに似ていますが、次の点が重要です。

- `copilot-setup-steps`という単一のジョブを含みます。Copilot が pull request の作業を開始する前に GitHub Actionsで実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動実行できます。Copilot の実行を待たずにセットアップワークフローの成功をテストできます。

## ドキュメントを追加する

ドキュメントの重要性は理解されていますが、多くのプロジェクトでは古いか存在しません。これは対処されないまま生産性を低下させ、コードベースの保守や開発者の参加を難しくする技術的負債です。Copilot はドキュメント作成に優れており、Copilot cloud agent に適した Issue です。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択し、新しい Issue ダイアログを開きます。
4. **Blank issue** を選択します。
5. タイトルを `Code lacks documentation` に設定します。
6. 説明を次に設定します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。

   ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを開き、新しく生成された `[WIP]: Code lacks documentation` のようなタイトルの PR を開きます。すぐに表示されない場合は、数分待ってブラウザーを更新します。
11. 数分後、Copilot が todo リストを作成します。

> [!NOTE]
> todo リストが表示されるまで数分かかる場合があります。Copilot は環境を作成し、プロジェクトを分析し、問題への最適なアプローチを決定します。

12. リストと実行予定のタスクを確認し、セッションをスクロールして作業を監視します。

## 関連ゲームセクションを追加する

開発者が別のタスクに集中する間、cloud agent に関連ゲーム機能を割り当てます。

1. github.com のリポジトリに戻ります。
2. **Issues** タブで新しい Issue を作成します。
3. タイトルを `Show related games on the game details page` に設定します。
4. 説明を次に設定します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. Issue を作成し、右側の **Assign to Copilot** から **Assign** を選択します。

Copilot はバックグラウンドで2番目のリクエストを処理します。完了後にレビューします。

## まとめと次のステップ

このレッスンでは[GitHub Copilot cloud agent][copilot-agents]を確認しました。環境のカスタマイズ、安全な操作、スコープの明確さ、Issue の割り当てを確認できました。cloud agent がバックグラウンドで作業する間、次はカスタムエージェントの作成と使用に進みます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub IssueをCopilotに割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
