---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルター機能、instructions、スキル更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルター機能の実装、instruction の更新、スキル更新、品質保証 (QA) プロファイル、テストは1つのブランチに保存されています。これらをまとめてレビューし、pull request を作成します。星評価の pull request (PR) は開発者がマージしましたが、今回は **Agent Merge** に残りのプロセスを任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、スキル更新、QA エージェントを複数の PR に分けます。ワークショップを効率化するため、フィルター機能と品質ワークフロー全体を1つの会話とブランチにまとめ、この PR に含めました。

このレッスンでは、次の内容を学習します。

- Agent Merge の概要と、マージライフサイクルを自動化する仕組みを学ぶ。
- 機能変更全体と検証の証拠を確認する。
- フィルター PR を作成する。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認する。

## シナリオ

フィルター機能のワークフロー全体を通じて、Copilot に計画、実装、検証を依頼しました。Tailspin Toys は、マージ承認を開発者が管理しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、pull request を反映するために必要な残りの作業を自動化します。有効にすると、Copilot は失敗中の CI チェックの修正、レビューコメントへの対応、必要に応じたリベースなど、PR をブロックしている要因に対処し、リポジトリで許可されている場合は GitHub の自動マージを有効にします。

これまで開発者は **Merge pull request** を選択していました。Agent Merge にその責任を任せる場合、作業をレビューして準備ができていると判断してから Agent Merge を有効にしてください。

## Agent Merge を使って PR を管理する

コードがすべて作成できたので、まとめてレビューし、PR を作成し、残りのプロセスを Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を入力してエージェントダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使って新しい PR を作成します。
5. `/pr agentmerge` を使って agent merge を有効にします。
6. Copilot が PR の継続的インテグレーション (CI) を監視します。すべて成功するとマージを実行します。
7. Copilot から「PR #14 was squash-merged successfully」に似た内容のメッセージが表示されることを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、merge queue、リポジトリ設定、不足している権限を回避しません。ブロックされた場合は報告された理由を読み、リポジトリで許可されている場合はレビュー済みのマージを手動で完了します。

## まとめと次のステップ

コード生成、テストと検証、pull request プロセスなど、開発プロセスの複数の部分を自動化しました。具体的には、次の作業を行いました。

- Agent Merge の概要とマージライフサイクルの自動化方法を学習した。
- 機能変更全体と検証の証拠を確認した。
- フィルター PR を作成した。
- レビュー後に Agent Merge を有効にし、PR がマージされたことを確認した。

次は、コンテキスト、モデル、共有、任意の cloud delegation に役立つ [Copilot CLI の slash commands][next-lesson]を確認します。

## リソース

- [Copilot CLI を使って pull request を管理する][manage-prs]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
