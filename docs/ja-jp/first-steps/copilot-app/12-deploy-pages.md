---
title: "レッスン 12 - GitHub Pages を使ってサイトをデプロイする"
description: "GitHub Copilot app を使って Pages ワークフローを構成し、pull request をレビューし、公開された Space Quiz を確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使ってデプロイすることで、Space Quiz に公開用のサイトを用意します。Copilot はワークフローの準備とデプロイの案内を行えますが、変更をレビューし、サイトが公開されていることを確認する責任は開発者にあります。

このレッスンでは、次の内容を学習します。

- Copilot に GitHub Pages のデプロイを構成するよう依頼する。
- マージ前にワークフローと pull request をレビューする。
- デプロイを確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる方法が必要です。単一ファイルのサイトを GitHub Pages で公開すると、サーバーやランタイム依存関係を追加せずに、公開 URL で利用できます。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> pull request を作成すると、コードのコミットとプッシュが行われる場合があります。プロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all** を使用している場合、個別の確認プロンプトは表示されません。

`space-quiz` の Copilot app セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローと pull request をレビューする

1. リポジトリに README がまだ存在しない場合に限り、README が追加されることを確認します。
2. ビルドとデプロイの手順、トリガー、権限を含め、pull request の変更をレビューします。
3. ワークフローがマージされていない pull request ではなく、デフォルトブランチからデプロイすることを確認します。
4. 必要な修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要な pull request チェックが完了していることを確認します。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みの pull request のマージ、リポジトリの Pages 設定の変更、サイトの公開をエージェントに承認します。レビューを完了し、リポジトリと pull request を確認してから送信してください。承認設定によっては、確認プロンプトが表示されずにこれらの操作が実行される場合があります。

`<PR_NUMBER>` をレビューした pull request の番号に置き換えてから、次の個別のプロンプトを送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz pull request、Build website、Upload artifact、Deploy to Pages の手順を含む GitHub Actions の Deploy website 実行の成功、および yourname.github.io/space-quiz/ にある公開中の Space Quiz を示す 3 段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actions のデプロイ実行が成功するまで確認します。
2. エージェントが報告した URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages を有効にできない、または pull request をマージできない場合は、エージェントが提示する具体的な手順に従います。デプロイが完了し、公開中のサイトが読み込まれるまで、タスクは完了したことにしません。

## まとめと次のステップ

Space Quiz が公開サイトとして利用可能になり、エージェントの報告だけでなくデプロイ自体も検証しました。[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
