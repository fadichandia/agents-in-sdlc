---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

これまで3つのタスクを Copilot cloud agent に依頼し、ユーザー体験の改善と機能追加を行いました。cloud agent は非同期かつ自律的に動作しますが、進行状況を監視できることも重要です。GitHub.com の[agents page][agents-page]では、開いている pull request を持つすべてのエージェントタスクを確認し、実行中のセッションを方向付けできます。

このレッスンでは、次の内容を学習します。

- agents page を使って cloud agent タスクを監視する。
- 実行中のセッションに追加機能を依頼する。

## シナリオ

ハイコントラストモードの追加を依頼したあと、チームはライトモードも追加した方がよいと判断しました。スタイル更新と切り替え機能の作業にハイコントラストモードとライトモードを含めるよう、実行中のエージェントを方向付けます。

## Cloud agent タスクを確認する

1. [Copilot agents page](https://github.com/copilot/agents)を開きます。
2. タスク一覧を確認します。割り当てたドキュメント更新、ゲーム API、ハイコントラストモードなどが表示されます。
3. 実行中のタスクを1つ選択し、リポジトリのチェックアウト、環境作成、MCP サーバーセットアップ、タスク完遂の手順を確認します。
4. 右側の pull request ペインで、PR と変更ファイルを確認します。

## cloud agent を方向付けする

1. ハイコントラストモードを追加するセッションを選択します。

   ![mission controlのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が開始されるまで数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. <kbd>Enter</kbd>を押して送信します。
5. Copilot がプロンプトを認識し、作業フローに反映することを確認します。

## Copilot に作業を任せる

更新されたタスクに取り組む間、完了まで数分かかる場合があります。その間に学習内容を振り返ります。

## まとめと次のステップ

Copilot agents page を使用し、GitHub Copilot cloud agent タスクを監視して方向付けました。mission controlでは、すべてのアクティブなタスクと完了したタスクを追跡し、作業をレビューし、実行中のタスクのスコープを変更できます。

次は、Copilot が作成した pull request を反復改善します。[次のレッスン: Copilot の作業を反復改善する][next-lesson]に進んでください。

## リソース

- [Copilot agents page][agents-page]
- [カスタムエージェントについて][custom-agents]

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
