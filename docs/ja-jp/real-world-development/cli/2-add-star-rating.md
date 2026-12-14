---
title: "レッスン 2 - 星評価を追加して小さな成果を得る"
description: "Copilot CLI を使ってゲームカードに小さな変更を加え、転送されたブラウザーでレビューし、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI のインストールと会話の試行が終わったので、プロジェクトへの最初の変更を行います。変更は小規模にします。ゲームのデータには星評価がすでにありますが、ホームページのゲームカードにはまだ表示されていません。エージェントに表示を依頼し、変更をレビューし、最初の pull request としてマージします。

このレッスンでは、次の内容を学習します。

- feature branch 上で対象を絞った Copilot 会話を開始する。
- エージェントにプロジェクトへの小規模な変更を依頼する。
- `/diff` を使って変更をレビューする。
- 転送されたブラウザーでアプリを実行し、変更を確認する。
- 最初の pull request を作成してマージする。

## シナリオ

Tailspin Toys の各ゲームには星評価を設定でき、ゲーム詳細ページにはすでに表示されています。一方、ホームページのゲームカードにはタイトル、カテゴリー、パブリッシャー、説明だけが表示されています。ウォームアップとして、エージェントに各カードへ既存の評価を表示させます。これは小規模で自己完結した、最初のセッションに適した変更です。

## 会話の構成

**会話**は、Copilot CLI を使ってタスクを進める場所です。Copilot app と異なり、通常の CLI 会話は専用の worktree を作成せず、ターミナルで現在チェックアウトされているリポジトリと Git ブランチを使用します。保存した会話により同じ議論を後で再開できますが、ファイルとブランチはディスク上の通常の Git 状態です。

会話には次の3要素があります。

- 開発者のプロンプトとエージェントの応答
- プロジェクトの調査とファイルの編集を行うエージェントのツールアクティビティ
- `/diff` で確認できる変更

## 会話を開始して変更を依頼する

新しい会話を開始し、機能の実装を始めます。

1. Codespace に戻ります。
2. 以前開いたターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
3. Copilot がまだ起動していない場合は、次のコマンドで起動します。

   ```bash
   copilot --yolo
   ```

4. `/new` slash command を使って新しいセッションを開始し、<kbd>Enter</kbd> を押します。
5. 次のプロンプトを使って変更を依頼します。

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot はプロジェクトを確認し、ゲーム詳細の表示に使用されるファイルを特定し、必要なコードを作成します。これで Copilot CLI を使って新機能を追加できました。

## diff をレビューする

AI が生成した変更は、小規模でもマージ前にレビューする必要があります。ここでは Copilot CLI 内で変更を確認します。

1. `/diff` を入力し、変更されたすべてのファイルを確認します。
2. 評価がある場合はゲームカードに数値評価が表示され、`starRating` が `null` の場合は `No rating yet` が表示されることを確認します。
3. テストが両方の状態をカバーしていることを確認します。
4. Copilot が実行したチェックの結果を確認し、失敗があれば修正を依頼します。
5. レビューが完了したら、<kbd>Esc</kbd> を押して diff 表示を終了します。

> [!NOTE]
> Copilot を含む生成 AIツールは確率的で決定論的ではないため、実際のコードは意図どおりであれば例と完全に一致しません。正確な実装ではなく動作をレビューしてください。

## 変更を確認する

コードを読むだけで動作を推定するのは避ける必要があります。Copilot に Web サイトを起動させ、Codespaces が転送するブラウザーで更新された UI を確認します。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. ゲームカードに5点満点の評価が表示されることを確認します。
4. Copilot に戻り、起動したサーバーの停止を依頼します。

   ```plaintext
   Stop the development server you started.
   ```

## 最初の pull request を作成してマージする

機能を作成できました。次は、新しいコードをプロジェクトにマージする pull request (PR) を作成します。

1. デフォルトエージェントに変更のコミットを依頼します。

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. `/pr create` を入力します。Copilot CLIは既存のコミットをプッシュして PR を作成し、PR URL を表示します。
3. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、Copilot CLI が表示する URL を選択して PR を開きます。
4. 変更されたファイルとチェックを確認します。
5. 準備ができたら **Merge pull request** を選択し、マージを確認します。
6. Codespace に戻り、`/exit` を使って Copilot CLI を終了します。
7. ローカルの `main` を更新します。

   ```bash
   git checkout main
   git pull
   ```

## まとめと次のステップ

おめでとうございます。GitHub Copilot CLI を使って最初の変更をリリースしました。具体的には、次の作業を行いました。

- feature branch 上で対象を絞った Copilot 会話を開始した。
- エージェントにゲームカードへの小規模な変更を指示した。
- `/diff` を使って変更をレビューした。
- 転送されたブラウザーでアプリを実行し、星評価を確認した。
- 最初の pull request を作成してマージした。

次は、[フィルター Issue を起点に Plan モードと Autopilot モードを使い][next-lesson]、規模の大きい機能を構築します。

## リソース

- [GitHub Copilot CLIについて][about-copilot-cli]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
