---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "Plan モードでアプローチを合意し、Autopilot モードで Issue からフィルター機能を構築し、Interactive モードで結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

小規模な機能をプロジェクトに追加するところから始めました。しかし、規模の大きな変更には、より堅牢なプロセスが必要です。GitHub Copilot CLIは組織の既存ワークフローに沿って動作し、正しい方法で正しいものを構築できるよう設計されています。これは、エージェント主導の開発プロセスを実践する複数のレッスンの最初の内容です。Issue を起点に新しい機能を生成し、コードが有効であること、機能が期待どおりに動作することを確認し、最終的にプロジェクトへマージします。

> [!NOTE]
> 機能ワークフロー全体を通じて、同じ会話とブランチを使用します。通常はファイルタイプごとに異なるブランチや PR を使用しますが、コアコンセプトに集中できるようショートカットを使用します。

このレッスンでは、次の内容を学習します。

- GitHub Issue から新しい Copilot 会話を開始する。
- Plan モードで要件を定義する。
- Autopilot モードで新しい機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動検証する。

この機能を実装する間、リポジトリ instructions の更新、既存の `quality-checks` スキルのカスタマイズ、MCP 検証の追加、QA エージェントの作成、機能 PR の作成を行います。

## シナリオ

Tailspin Toys のカタログは拡大しており、訪問者はカテゴリーとパブリッシャーでゲームを絞り込む必要があります。バックログ Issue に機能の概要がありますが、カテゴリーの組み合わせ方法などの詳細は、コーディング前に合意しておく必要があります。Plan モードで決定事項を解決し、その後 Autopilot でスコープを限定した実装を承認します。

## 背景

開発フローに AI コーディングエージェントを導入しても、基本は変わりません。むしろ、基本がより重要になります。多くの開発者は次のようなフローに従います。

1. 実施事項を記述した Issue を起点にする。
2. 構築する内容の計画を作成する。
3. コードを構築してレビューする。
4. テストを実行してコードを検証する。
5. 新しい機能を手動で検証する。
6. pull request (PR) を作成する。
7. コードのレビューと継続的インテグレーションの成功を確認してから、コードをマージする。

> [!NOTE]
> チームや組織によって具体的な手順は異なりますが、多くは上記の流れを変形したものです。

この標準的なアプローチに従うことで、AI が生成したコードは要件を満たし、手作業で作成したコードと同じ検証プロセスを経ます。

## 会話モード

**会話モード**は、エージェントの自律度を制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> を押してモードを切り替えます。

- **Interactive**: 開発者とエージェントが協力します。エージェントは変更案を提示し、次に進む前に入力を待ちます。
- **Plan**: エージェントは最初に計画を作成し、プロジェクトファイルの編集がブロックされます。
- **Autopilot**: エージェントがコードの作成、テストの実行、タスク完了までの反復を自律的に行います。

Plan モードで開始し、計画をレビューしてから、Autopilot モードで実装します。

## Issue から開始する

フィルター機能の作業を開始する前に、Codespace に戻り、リポジトリとターミナルの準備ができていることを確認します。

1. Codespace に戻ります。停止している場合は続行前に再起動します。
2. 星評価 PR がマージされていることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押します。
4. `main` を更新し、フィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を2回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての Issue を表示します。
8. 矢印キーを使って、**Allow users to filter games by category and publisher** というタイトルの Issue を選択します。
9. <kbd>C</kbd> を押して Issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトの先頭に `#7` または類似の番号が表示されます。`#` を使うと、GitHub の Issue または pull request (PR) をコンテキストに取り込めます。

## フィルター機能を計画する

計画を立てることで、Copilot に作業を委任する前に、機能の実装方法やタスクの実行方法を定義できます。複雑な作業では計画に時間をかけることを推奨します。plan モードに切り替えて、Copilot に計画を作成させます。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan モードに切り替えます。プロンプト下のモード表示が **Plan** と表示されることを確認します。
2. 前の手順で追加した Issue 参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot が計画作成を開始します。まずプロジェクトを確認し、最適なアプローチを決定します。

3. Copilot がフィルター機能の動作に関する質問をする場合があります。希望する内容を回答します。正解は1つではありません。
4. 計画が完成したら、<kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して計画を展開します。
5. 上下にスクロールして計画を確認します。
6. 決定事項と一致しない部分があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画を作成してレビューできたら、実装します。Copilot に作業を任せるため、autopilot を使用します。

Autopilot を使うと、Copilot がタスク完了と判断するまで問題に対して反復を行います。

1. **Accept plan and build on autopilot (recommended)** または、インストール済みバージョンの類似ラベルのオプションを選択します。
2. プロンプト下のモード表示が **Autopilot** と表示されることを確認します。
3. Copilot が確定した計画に従って反復し、コードを生成し、テストを実行する様子を確認します。

> [!NOTE]
> 承認すると実装がすぐに開始される場合があります。承認前に計画を確認してください。依存関係の不足やポート競合が報告された場合は、チェックが完了したことにする前にセットアップの問題を解決します。

## 実装をレビューして検証する

コードが生成されたら、ほかのコードと同様にマージ前にレビューします。コードをレビューし、サイトを起動して問題がないことを確認します。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive モードに切り替えます。モード表示に **Plan** または **Autopilot** が表示されていないことを確認します。
2. `/diff` を入力し、フィルター実装とテストを確認します。
3. 結果を Issue および計画中に決定した事項と比較します。
4. コードのレビューが完了したら、<kbd>Esc</kbd> を押して diff 表示を終了します。
5. プロジェクトのチェック結果を確認し、Copilot に失敗の修正を依頼します。

## 新しい機能を確認する

コードは問題なさそうですが、実行できますか。以前と同様にアプリを起動し、Codespaces の転送ポート経由でサイトを開きます。

1. Copilot にアプリの起動を依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces がポート `4321` を利用可能として報告したら、**Open in Browser** を選択します。
3. カテゴリーフィルター、パブリッシャーフィルター、および計画で合意した組み合わせを確認します。
4. リセットと結果なしの動作が、Issue と決定事項に一致することを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーの停止を依頼します。

## まとめと次のステップ

異なる会話モードを使って機能を構築しレビューしました。このレッスンでは、次の作業を行いました。

- GitHub Issue から新しい Copilot 会話を開始した。
- Plan モードで要件を定義した。
- Autopilot モードで新しい機能を実装した。
- コードをレビューした。
- 転送されたブラウザーで機能を手動検証した。

次は、ドキュメント化されたプラクティスに従ってコードが生成される仕組みを詳しく確認し、[カスタム instructions を使用][next-lesson]します。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI command reference][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
