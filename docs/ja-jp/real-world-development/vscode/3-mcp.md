---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルター機能を構築しました。pull request を作成する前に、ブラウザーで実際に動作することを確認します。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実ブラウザーでテストさせます。その後、ブランチを発行して PR を作成します。

この演習では、次の内容を学習します。

- Model Context Protocol (MCP) と、MCP サーバーが Copilot にどのようなツールを追加するか。
- Playwright MCP サーバーをワークスペースに追加する方法。
- Copilot にブラウザーでフィルター機能を手動テストさせる方法。
- ブランチを発行し、フィルター作業の pull request を作成する方法。

## Model Context Protocol (MCP) とは

エージェントモードはエディターの範囲を超えて外部ツールに接続すると、さらに強力になります。Model Context Protocol (MCP) は、Copilot がそれを行うための標準的な方法です。

![エージェントモードの内部動作と、MCP サーバーおよび VS Code 拡張機能から提供されるツールを含むコンテキスト、LLM、ツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うと、AI エージェントはリアルタイムで外部ツールやサービスと通信できます。resources を使って最新情報にアクセスし、tools を使ってユーザーに代わって操作を実行できます。

これらのツールとリソースは MCP サーバーを通じて利用されます。MCP サーバーは AI エージェントと外部ツールやサービスの橋渡しです。

よく利用される MCP サーバーには、次のものがあります。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリの管理 APIへのアクセスを提供します。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ってブラウザーを自動操作します。

GitHub はエコシステム内の発見と貢献を促進するため、[MCP registry](https://github.com/mcp) を提供しています。

> [!CAUTION]
> セキュリティ上、MCP サーバーはプロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティ影響を検討してください。信頼できる MCP サーバーのみを使用し、機密リソースや操作へのアクセスは慎重に許可してください。

## MCP 構成を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用できる MCP サーバーを構成します。

1. Codespaceで `.vscode/mcp.json` を開きます。
2. 次のように `github` サーバーが構成されていることを確認します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この `github` エントリはプロジェクトテンプレートに含まれるため、前の演習で Copilot がバックログの Issue を読み取れました。[remote GitHub MCP server][remote-github-mcp-server]を使用し、ローカルへのインストールは不要です。VS Code が HTTP経由で接続し、初回使用時に GitHub認証を求めます。

## Playwright MCP サーバーを追加する

次に、`playwright` サーバーを追加します。[Playwright MCP サーバー][playwright-mcp-server]は Copilot に制御可能なブラウザーを提供します。

1. `.vscode/mcp.json` に `github` と並んで `playwright` エントリを追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` は**ローカル**サーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` はブラウザーを画面表示なしで実行するため、デスクトップがない Codespaceで必要です。

> [!NOTE]
> Tailspin Toys プロジェクトはエンドツーエンドテストですでに Playwright を使用しているため、ブラウザーが通常はインストール済みです。ブラウザーが見つからない場合は、`npx playwright install chromium` を実行してください。

## サーバーを起動して信頼する

VS Codeは MCP サーバーをオンデマンドで起動します。

1. `.vscode/mcp.json` の `playwright` エントリ上の **Start** を選択します。
2. サーバーを信頼する確認が表示された場合は、構成を確認して信頼を選択します。

手動起動は任意です。スキップした場合は、次の手順で Copilot がツールを必要とした際に起動されます。

## フィルター機能をテストする

[Playwright MCP サーバー][playwright-mcp-server]を使うと、Copilot は実ブラウザーを操作できます。ページを開き、ナビゲートし、フィルターを適用し、結果を報告できます。

サーバーとアプリを接続したら、次のプロンプトでフィルター機能を検証します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot はブラウザーを起動し、各手順を実行し、Issue の受け入れ基準に照らして結果を報告します。

> [!NOTE]
> テスト対象のアプリは `http://localhost:4321`で起動している必要があります。ブラウザーが不足している場合は `npx playwright install chromium` を実行してください。

## ブランチを発行して pull request を作成する

機能が動作することを確認できたら、pull request (PR) を作成します。

1. Codespace の **Source Control** パネルで Copilot による変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンを使ってコミットメッセージを生成します。

   ![Source Control パネルの変更を示すスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリへプッシュします。

## pull request を作成する

1. Copilot Chat パネルで **New Chat** を選択します。
2. エージェントドロップダウンで **Agent** を選択します。
3. 次のプロンプトで PR 作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて **Continue** を選択し、Copilot の GitHub 操作を許可します。
5. Copilot が Issue を検索し、正しい Issue に関連付けて PR を作成します。
6. Copilot が生成したリンクを選択して PR を確認します。まだマージしないでください。

## まとめと次のステップ

この演習では、次の作業を行いました。

- Model Context Protocol (MCP) と MCP サーバーによる Copilot の拡張を学習した。
- Playwright MCP サーバーをワークスペースに追加した。
- リリース前にブラウザーでフィルター機能を手動テストした。
- ブランチを発行し、フィルター作業の pull request を作成した。

次は、アクセシビリティレビューなどの対象を絞ったタスクを効率化する[カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とその注目度について][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
