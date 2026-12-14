---
title: "演習 5: GitHub Copilot の作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

### シナリオ

複数のタスクで GitHub Copilot を使用し、ユーザー体験の改善と機能追加を行いました。ドキュメント追加、関連ゲーム機能、ハイコントラストモードとライトモードなどのアクセシビリティ機能を依頼しました。コード変更を確認し、必要に応じて Copilot にフィードバックを送ります。

生成 AI が導入されても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードはレビューし、通常の DevOps プロセスに従います。

## セキュリティと Copilot cloud agent

Copilot cloud agent は監督なしで非同期に作業するため、安全性を確保する制約があります。

- Copilot はリポジトリへの読み取り権限と、コード用ブランチへの書き込み権限のみを持ちます。
- cloud agent は GitHub Actions 内で一時的な環境を作成して作業します。
- GitHub Actions ワークフローは人間の承認を必要とします。
- 外部リソースや MCP サーバーへのアクセスはデフォルトで制限されています。[firewall をカスタマイズまたは無効化][agent-firewall]できます。

## 生成されたドキュメントをレビューする

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を開きます。
3. **Add missing documentation** に似たタイトルの PR を開きます。
4. 準備ができていれば **Files changed** タブで変更をレビューします。
5. 新しい TSDoc ドキュメントコメント、TypeScript規約、コメントヘッダーを確認します。
6. 問題なければ **Conversation** タブに戻り、承認待ちのワークフローを確認します。
7. ワークフローが待機中の場合は **Approve and run workflows** を選択します。
8. チェックが完了し、Astro アプリのプロジェクトチェックが成功することを確認します。

## GitHub Copilot に変更を依頼する

pull request では、チームメンバーと同様に Copilot をコメントでメンションして変更を依頼できます。たとえば、次の変更を依頼できます。

- 各コードファイルの先頭に目的を説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメントコメントを追加する。
- Astro アプリ構造を説明する README を作成する。

1. 文書化に関する変更を依頼し、`@copilot` をメンションします。
2. **View Session** を選択して Copilot の更新作業を確認します。
3. 完了後に PRへ戻ります。
4. **Files changed** タブで新しいコミットをレビューします。
5. 満足できるまで反復し、draft PR を Ready for review に変更し、`main` にマージします。

## 関連ゲーム機能をレビューする

1. github.com のリポジトリに戻ります。
2. **Pull Requests** タブを開き、関連ゲーム機能に似たタイトルの PR を選択します。
3. **Files changed** タブで生成されたコードをレビューします。
4. 問題なければ、待機中のワークフローを承認して実行します。
5. 任意で Codespaceでそのブランチをチェックアウトし、手動テストを行います。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot は関連ゲーム機能を実装しました。表示件数やドキュメントコメントに関する変更も、PR のコメントから依頼できます。

## アクセシビリティ機能をレビューする

アクセシビリティカスタムエージェントが実装したハイコントラストモードとライトモードをレビューします。

1. リポジトリの **Pull Requests** タブを開き、該当 PR を選択します。
2. **Files changed** タブでコードをレビューし、次を確認します。
   - モード切り替え用 UI
   - ユーザー設定を保持する local storage
   - ハイコントラストモードとライトモードの CSS
   - ARIA ラベルやキーボードナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理する JavaScript または TypeScript
3. 問題なければワークフローを承認して実行し、プロジェクトチェックを確認します。
4. 任意でブランチをチェックアウトしてブラウザーでハイコントラストモードとライトモードをテストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

アクセシビリティ上の懸念があれば `@copilot` にコメントして更新を依頼できます。

## 任意演習 - 委任を継続する

cloud agent は、実際のバックログ項目を委任できる場合に効果的です。

- ゲーム詳細ページに支援者向け興味フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent harness を完了しました。次の作業を行いました。

- リポジトリが提供するカスタム instruction files を確認した。
- Issue を Copilot cloud agent に割り当て、環境セットアップ、計画、非同期実行を確認した。
- アクセシビリティカスタムエージェントを作成してハイコントラストモードとライトモードを追加した。
- Copilot agents page を mission controlとして監視し、セッションを方向付けした。
- cloud agent の pull request をレビューし、`@copilot` に変更を依頼し、ワークフローを承認した。

## レビューと次のステップ

cloud agent harness を完了しました。ほかの harnessでも学習内容を補完できます。

- **[VS Code harness](../../vscode/)**: IDEから Copilot Chat エージェントモードと MCP 統合を確認します。
- **[CLI harness](../../cli/)**: Plan モードと Autopilot モード、エージェントスキル、QA エージェント、Playwright MCP、Agent Merge を使用します。

独自リポジトリで次の提案を試してください。

- リファクタリングまたはテストカバレッジの Issue を cloud agent に割り当てる。
- 別のドメイン用カスタムエージェントを作成する。
- 別のスタック用に `copilot-setup-steps.yml` を構成する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent セットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent firewall の構成][agent-firewall]

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
