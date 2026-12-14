---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI ワークフロー、2つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

連続した Tailspin Toys ワークフローで GitHub Copilot CLI を使用しました。具体的には、次の作業を行いました。

- Codespace の準備、Copilot CLI のインストール、プロジェクトの確認、用意されたフィルター Issue の特定。
- 星評価の追加、転送されたブラウザーでの結果のレビュー、最初の pull request (PR) の手動マージ。
- フィルター Issue を起点に、Plan モードでアプローチを定義し、Autopilot モードで構築し、Interactive モードでレビュー。
- カスタム instructions でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして単体テスト、lint、型チェックを実行。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認。
- 要件、カバレッジ、スキルの結果、ブラウザーで得た証拠を評価する品質保証 (QA) カスタムエージェントを作成して選択。
- フィルター機能の変更全体をレビューし、フィルター PR に Agent Merge を承認。
- コンテキスト、モデル、共有、任意の cloud delegation に関する slash commands を確認。

## リリースしたもの

ワークショップには、更新済みの `main` を起点として、それぞれ専用のブランチにある2つの PR マイルストーンがあります。

1. **星評価:** 既存の `starRating` と、評価がないことを示す明示的な状態をゲームカードに表示します。
2. **フィルターと品質ワークフロー:** フィルター機能を実装し、instructions を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを含めます。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するため、この作業を1つの PR にまとめました。

## 検証方法の違い

コードは、自動テスト、開発者自身によるブラウザー確認、MCP を介した Copilot のブラウザー確認など、複数の方法で検証しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA は、PR 作成前にこれらの結果を要件とテストカバレッジのレビューと組み合わせました。

追加したテストは実際の不足を埋める必要があります。新しいテストを追加する必要がない QA 実行も正しい場合があります。マージを承認する前にコードと証拠をレビューし、変更後は影響を受ける証拠を更新してください。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、その作業を左右します。このワークショップでは、instructions を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整してください。instructions は標準を設定し、skills は繰り返し可能なタスクを記述し、custom agents は専門ロールを定義し、MCP サーバーは外部ツールを接続します。エージェントの要約だけでなく、実際の変更とツールの結果をレビューしてください。

タスクに合わせて**モードとモデル**を選択します。構築前にアプローチを検討するには **Plan**、対象を絞った変更を継続的に確認するには **Interactive**、適切にスコープされたタスクには **Autopilot** を使用します。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらいコンテキストも重要です。何を、なぜ、どのように構築するかを明確に説明すると、出力が大きく変わります。

## さらに確認する機能

コアワークフローは完了しました。確認する価値がある CLI 機能をいくつか紹介します。

- `/review` を使ってコードレビューエージェントに変更の分析を依頼する。
- `/rubber-duck` を使って問題を説明し、別の視点を得る。
- `/fleet` を使って独立したサブタスクを並列に調整する。
- `/worktree` を使って別のタスクを分離する。
- `/delegate` を使ってタスクを非同期で動作し、pull request を作成する場合がある Copilot cloud agent に委任する。

## 次のステップ

ツールを使いこなすには、継続して使用することが重要です。本番コード、趣味のコード、何年も構想している小さなアプリに使用してください。学びをチームと共有し、チームから学びましょう。そして、ドキュメントも確認してください。

Tailspin Toys をターミナルから拡張するには、省略可能な [Foundry Backer Conciergeシリーズ][foundry]に進んでください。他の環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI command reference][cli-reference]
- [Copilot CLIをカスタマイズする][customize-cli]
- [Copilot CLIを使って pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
