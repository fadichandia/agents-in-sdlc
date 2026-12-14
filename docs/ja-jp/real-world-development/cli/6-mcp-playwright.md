---
title: "レッスン 6 - Playwright MCP を使って機能を検証する"
description: "Copilot CLI で Playwright MCP を確認または構成し、それを使ってブラウザーでフィルター機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを記述する作業は、コードを書くことだけではありません。データや外部サービスを扱い、Copilot に追加の自動化を利用させる必要があります。ここで MCP サーバーが役立ちます。MCP サーバーは Copilot を CLI に組み込まれた機能の範囲から拡張し、さらに多くのツールやサービスを利用できるようにします。

このレッスンでは、次の内容を学習します。

- Model Context Protocol (MCP) と、Copilot CLI がこれをどのように使用するかを理解する。
- まだ利用できない場合は Playwright MCP サーバーを追加する。
- エージェントにブラウザーを操作させ、フィルター機能を確認する。

## シナリオ

単体テストやエンドツーエンドテストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。ユーザーと同じ方法で作業中の Web サイトを使えるようにすることで、変更が期待どおりに動作するという信頼性を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信する方法を提供します。MCP を使うことで、AI エージェントはリアルタイムに外部ツールやサービスと通信できます。これにより、最新の情報にアクセスし、ユーザーに代わって操作を実行できます。

MCP サーバーは、AI エージェントと外部ツールおよびサービスの橋渡しをするものです。各 MCP サーバーは、エージェントがアクセスできるツールとリソースのセットを表します。

よく利用される MCP サーバーには、次のものがあります。

- **[GitHub MCP Server][github-mcp]**: GitHub リポジトリ、Issue、pull request を管理する API へのアクセスを提供します。
- **[Playwright MCP Server][playwright-mcp-server]**: Playwright を使ってブラウザーを自動操作します。

ほかにも多数の MCP サーバーがあります。GitHub はエコシステムの発見と貢献を促進するため、[MCP registry][mcp-registry] を提供しています。

> [!CAUTION]
> MCP サーバーはプロジェクトの他の依存関係と同じように扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティ上の影響を検討してください。

## Playwright MCP サーバーを追加する

Playwright MCP サーバーがまだ利用できない場合は追加し、Copilot がユーザーと同じ方法で Web サイトを操作できるようにします。

> [!NOTE]
> Copilot CLI にすでに Playwright MCP が構成されている場合は、セットアップ手順を省略して次のセクションに進んでください。

1. Codespace に戻ります。
2. Copilot CLI に次のコマンドを入力し、MCP サーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に `playwright` を入力し、<kbd>Tab</kbd> を押します。
4. サーバータイプが **STDIO** であることを確認し、<kbd>Enter</kbd> を押してから <kbd>Tab</kbd> を押します。
5. **Command** ダイアログに次のコマンドを貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. <kbd>Control</kbd>+<kbd>S</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) を押して、新しい MCP サーバーを保存します。
7. <kbd>Esc</kbd> を押して MCP ダイアログを終了します。

## Playwright を使って機能を確認するよう Copilot に依頼する

以前は手動で機能が期待どおりに動作することを確認しました。ここでは、Copilot で利用できる Playwright MCP サーバーを使って同じ確認を行います。

1. Copilot に Playwright MCP サーバーを使って機能を検証するよう、次のプロンプトを使用します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Copilot は通常、コンテキストから適切な MCP サーバーを判断するため、明示的に使用を指示する必要はありません。ただし、使用すべきツールを既知の情報として伝えることは、より一貫した結果を得るのに役立ち、不要なトークン消費を抑えられます。

2. Copilot がブラウザーで実行する各手順を確認し、機能が動作することを検証します。
3. レポートを読み、すべてが期待どおりに動作することを確認します。

Copilot はサーバーを起動し、Playwright を使って Web サイトを操作し、サーバーを停止してレポートを提供します。

## まとめと次のステップ

Copilot CLI から Playwright MCP サーバーを使い、実際のブラウザーで機能を確認しました。振り返ると、次の作業を行いました。

- Model Context Protocol (MCP) と、Copilot CLI がそれをどのように使用するかを学習した。
- まだ利用できない場合は Playwright MCP サーバーを追加した。
- エージェントにブラウザーを操作させ、フィルター機能を確認した。

次は、スキルとブラウザーツールを専門ロールとして組み合わせる [QA カスタムエージェントを作成][next-lesson]します。

## リソース

- [MCP とその注目度について][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [Copilot CLI に MCP サーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
