---
title: "実践的なソフトウェア開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有されたバックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を検証します。変更を計画し、コードを作成し、動作をテストし、pull request をレビューし、エージェントを使って作業を管理します。

## シナリオ

Tailspin Toys は、開発者向けテーマのボードゲームにクラウドファンディングを提供する架空の企業です。開発者としてチームに加わり、GitHub Issue として登録済みのバックログから作業を選びます。フィルターやページネーションなどの機能に加え、アクセシビリティやコーディング標準などの品質改善も含まれています。

## 環境を選択する

GitHub Copilot は、開発者が作業する場所で利用できます。使用したい環境に合ったワークショップを選択してください。各ワークショップでは個別のセットアップを行い、共通の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モード、Autopilot モード、instructions、skills、custom agents、Playwright MCP、Agent Merge、実用的な slash commands を使用して作業します。

### [GitHub Copilot app][app]

並行してエージェント セッションを実行し、セッション モードを切り替え、キャンバスで共同作業し、デスクトップ アプリで GitHub Issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub Issue を非同期エージェントに割り当て、その作業をガイドし、進捗を監視し、作成された pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れずに、Copilot Chat のエージェント モード、MCP サーバー、custom agents を操作します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
