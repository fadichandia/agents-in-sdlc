---
title: "レッスン 7 - QA エージェントの作成と使用"
description: "Issue 要件、quality-checks スキル、Playwright MCP を組み合わせた QA カスタムエージェントを作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` スキルを使って自動チェックを実行し、Playwright MCP を使ってブラウザーでフィルター機能を確認しました。ここでは、明確に定義された QA プロセスを持つカスタムエージェントでこれらの機能を組み合わせます。

このレッスンでは、次の内容を学習します。

- カスタムエージェントが instructions、skills、MCP tools と連携する仕組みを確認する。
- 再利用可能な品質保証 (QA) プロファイルを作成して確認する。
- QA エージェントを選択し、フィルター Issue に照らして調査結果をレビューする。

## シナリオ

Tailspin Toys は、pull request (PR) を作成する前に、要件、コード品質、自動チェック、テストカバレッジ、ブラウザーでの動作を一貫してレビューしたいと考えています。カスタムエージェントは、QA プロセスを調整し、再利用可能なレポートを提供できます。

## カスタムエージェントとは

カスタムエージェントは、Markdown プロファイルで定義された Copilot の専門化バージョンです。プロファイルには、エージェントの目的、instructions、利用可能なツールを記述します。このワークショップでは、`.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

カスタマイズには異なる役割があります。リポジトリ instructions はチームの標準を示します。`quality-checks` スキルは繰り返し実行可能なチェックをまとめます。Playwright MCP はブラウザーツールを提供します。QA プロファイルは、これらの機能を使って要件を評価し、調査結果を報告する方法を Copilot に指示します。既存の機能を置き換えたり、別の会話を必要としたりしません。

## QA プロファイルを作成する

機能の PR を開く前に、再利用可能な QA プロファイルを作成するよう Copilot に依頼します。プロファイルには、QA が実行するチェックと、従うべき境界の両方を定義します。

1. Codespace に戻り、フィルター会話が Interactive モードになっていることを確認します。
2. デフォルトエージェントに、新しいカスタムエージェントの作成を依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しいエージェントを使用する前にプロファイルをレビューし、Copilot が意図した QA ワークフローと境界を反映していることを確認します。検証のみを依頼した場合に、不完全または範囲が広すぎるエージェントが機能を変更することを防ぎます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を読みます。`description` は必須です。`name` は任意ですが、エージェントに明確な表示名を付けられます。
3. プロファイルの instructions を読み、QA が要件から開始し、リポジトリ instructions に従い、`quality-checks` スキルを実行し、Playwright MCP を使用することを確認します。
4. QA が裏付けとなる証拠を報告し、実装コードを変更する前に確認し、変更をコミットしたり pull request を開いたりしないことを確認します。
5. 生成されたプロファイルに責任または境界が欠けている場合は、続行前にデフォルトエージェントに修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトエージェントを読み込みます。プロファイル作成後、同じフィルター会話を再開し、QA を選択して Issue と計画時の決定事項をコンテキストとして使用します。

1. 次のプロンプトでエージェントを有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> エージェントを作成したばかりなので、利用可能なエージェント一覧に表示されない場合があります。エージェントは利用可能な状態であり、上記のコマンドで有効化できます。

2. QA エージェントに機能のレビューを依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA エージェントが作業を開始します。
4. 完了後に提示されたレポートを確認します。

## まとめと次のステップ

再利用可能な専門ロールをワークフローに追加し、その作業をレビューしました。このレッスンでは、次の作業を行いました。

- カスタムエージェントが instructions、skills、MCP tools と連携する仕組みを確認した。
- 再利用可能な品質保証プロファイルを作成して確認した。
- QA エージェントを選択し、フィルター Issue に照らして調査結果をレビューした。

実装、スキル更新、QA プロファイル、テスト、検証レポートがレビュー可能な状態になりました。次は、[それらを機能 PR にまとめ、Agent Merge を使用][next-lesson]します。

## リソース

- [Copilot CLI 用カスタムエージェントの作成][create-agents]
- [カスタムエージェントの構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
