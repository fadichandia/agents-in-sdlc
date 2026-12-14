---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの最小限の更新でも、複数ファイルの変更やテスト実行など複数の操作が必要になることが一般的です。開発者は必要なファイルを特定し、変更し、テストを実行し、デバッグし、見落としたファイルを探して更新します。

ここで Copilot エージェントモードを利用できます。エージェントモードは IDE 内でより自律的に動作し、既存のプロジェクト構造を確認し、必要な更新を行い、テストなどのタスクを実行し、発見した問題の修正を試みます。

> [!NOTE]
> エージェントモードと cloud agent は似た名前ですが、異なるタイプの体験を対象としています。エージェントモードは IDE 内で短いフィードバックサイクルを提供します。cloud agent はチームメンバーと同様に非同期で動作し、Issue と pull request を通じて対話する peer programmer として設計されています。

この演習では、次の方法を学習します。

- Copilot エージェントモードでプロジェクトを確認し、関連ファイルを特定して連携した変更を行う方法。
- UI とデータレイヤーにまたがる新機能を実装する方法。
- コードベースへマージする前に、生成された変更とテストをレビューする方法。

## シナリオ

ゲーム一覧が増えるにつれ、ユーザーがカテゴリーとパブリッシャーでゲームを絞り込める必要があります。前の演習で publishers helper を追加済みなので、残りのデータレイヤー、UI、テスト作業を Copilot エージェントモードで完了します。

## Tailspin Toys Web サイトを実行する

変更前に Tailspin Toys Web サイトを確認し、現在の機能を理解します。

この Web サイトは開発者向けテーマのボードゲームにクラウドファンディングを提供するプラットフォームです。ゲーム一覧と各ゲームの詳細を表示します。単一の Astro アプリであり、ビルド時にページを静的 HTML としてレンダリングします。Drizzle ORM を使い、ページの frontmatter からローカル SQLite データベースを直接照会します。別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` にあり、操作性は標準 DOM API を使う小規模かつスコープが限定された Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトの実行を簡略化するため、単一の Astro dev server を起動する `npm run dev` タスクがあります。次の手順で GitHub Codespace から実行できます。

1. Codespace に戻ります。前の演習の後は `main` ブランチにいるはずです。
2. <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押してターミナルウィンドウを開きます。
3. フィルター作業用の新しいブランチを作成します。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備が完了すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開く確認ダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro server address `http://localhost:4321` を選択します。

> [!NOTE]
> Codespace を使用すると、ターミナルの localhost URL を選択した場合、`https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Codespace をホストするプライベートトンネルです。

### Web サイトを確認する

Web サイトの主な機能は次のとおりです。

- **Home Page**: ボードゲームのタイトル、画像、説明を一覧表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** を選択してクリーンな会話を開始します。

1. Chat のエージェントドロップダウンから **Agent** を選択します。**Agent** はファイル間の変更を計画して実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者は特定のモデルを推奨するものではありません。作成時には Claude Sonnet 4.5 を使用したため手順に含めています。生成 AI は確率的なので提案は異なる場合がありますが、これは正常です。

3. 次のプロンプトでバックログの Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択し、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue 一覧を確認します。

## instructions files を確認する

エージェントにコード生成を開始させる前に、作業用コンテキストを提供する instructions file を確認します。[ユーザーインターフェイス (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) file には、サイトへの機能追加方法に関するコンテキストがあります。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. アーキテクチャ、コンポーネント設計、テスト、アクセシビリティ、および Astro、Tailwind CSS、Drizzle 向けの instruction files へのリンクを含むガイダンスを確認します。

> [!TIP]
> instruction files では、ほかの instructions とプロジェクトファイルを参照できます。パスは instruction file の位置を基準とし、複雑な instructions を再利用可能な単位に分割し、例やテンプレートを提供できます。

## フィルター機能を実装する

フィルター機能を完成するには、次の更新が必要です。

- データレイヤー (`src/lib/`) のフィルターロジックを追加または改良する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加または更新する。
- マージ前にテストを実行してすべて成功させる。

Copilot エージェントモードにこれらの作業を依頼できます。

1. 現在の Copilot 会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** を選択し、UI instruction file を追加します。

   ![UI instructions file の選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. エージェントドロップダウンで **Agent** を選択したままにします。
4. モデルとして **Claude Sonnet 4.5** を選択したままにします。
5. バックログの関連 Issue の要件に基づいて機能を実装するよう依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを確認し、データレイヤー、UI、テストを特定し、ファイルを変更し始める様子を確認します。

   ![Copilot がプロジェクトファイルを確認するスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクト確認、ファイル変更、テスト実行を行います。作業中はエディターに **Keep** と **Undo** が表示される場合があります。

7. Copilot の確認に応じて **Continue** を選択し、テストを実行します。

   ![テスト実行の確認を求める Copilot Chat ダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中にテストの失敗や一時停止が発生する場合があります。Copilot はコード生成とテストを繰り返し、エラーがなくなるまで作業します。
9. 生成されたコードで潜在的な問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AIツールが生成したコードは常にレビューしてください。

10. 実行中の Web サイトをブラウザーで開き、新機能を確認します。
11. 動作とコードを確認したら、Copilot Chat ウィンドウの **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot エージェントモードを使って Tailspin Toys Web サイトに新機能を追加する方法を確認しました。

- Copilot エージェントモードで UI とデータレイヤーにまたがる新機能を実装できる。
- プロジェクトを確認し、関連ファイルを特定し、連携した変更を行える。
- コードベースへマージする前に、生成された変更とテストをレビューできる。

次は[機能を Playwright MCP サーバーでテスト][next-lesson]し、pull request を作成します。

### ボーナス演習 - ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習で学習したスキルを使い、Copilot にページネーションの実装を依頼できます。既存の instruction files の使用、ページサイズの選択方式とハードコーディングの選択、必要なガイダンスの提供を検討してください。

## リソース

- [Copilot ask、edit、agent modes の違いと使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
