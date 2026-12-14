---
title: "レッスン 9 - GitHub Copilot CLI の slash commands"
description: "コンテキスト、モデル、セッション共有、任意の cloud delegation を管理する slash commands を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLIには多数の slash commands があり、操作や高度な機能、追加の構成オプションを利用できます。これまで `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。ここでは、ほかの便利なコマンドを確認します。

このレッスンでは、次の内容を学習します。

- `/context` と `/compact` を使って、Copilot の会話コンテキスト管理を確認する。
- `/model` を使って利用可能なモデルを確認する。
- `/share` を使ってセッションをエクスポートまたは共有する方法を学ぶ。
- 並列作業、worktree、cloud agent への委任に関する任意のコマンドを確認する。

## シナリオ

コアとなる CLI ワークフローは完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、必要に応じた [Copilot cloud agent][about-cloud-agent]への委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

規模が大きく複雑なタスクでは、モデルのコンテキストウィンドウ上限に達する場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮します。slash commands を使って確認または圧縮できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリのルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム instructions、ツール、メッセージ、空き領域によるコンテキストの内訳を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. `/context` を再度入力し、結果を比較します。会話がすでに小さい場合は大きな変化がないことがあります。

> [!NOTE]
> コンテキストウィンドウが埋まると、Copilot CLI は自動的にコンテキストを圧縮します。タイミングを選択する場合は `/compact` を使用します。関連のないタスクに切り替えて新しい会話を始める場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野が異なり、開発者ごとに好みもあります。Copilot CLIでは、利用可能なモデルの一覧表示と選択ができます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用情報を確認します。
3. 現在のモデルを保持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学びを共有すると、すべての人の AIツール活用が向上します。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートしたり、共有可能なリンクを作成したり、GitHub gist として公開したりできます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、目的に合った宛先を選択します。たとえば、ローカルの Markdown エクスポートには `/share file` を使います。
3. 他者に送信または公開する前に、エクスポートされた内容を確認します。セッションのエクスポートには、プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクまたは gist の公開は任意です。チームが共有を意図していないリポジトリまたは会話の内容は公開しないでください。

## 任意: スケールアウトまたは委任

コアワークショップは完了です。Copilot CLIには、規模の大きなタスク向けのコマンドもあります。

- `/fleet` は独立したサブタスクをサブエージェントに分割し、並列に実行できます。
- `/worktree` は別のタスク用に分離された Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送信します。cloud agent は非同期で動作し、pull request を作成する場合があります。

これらのコマンドは追加の worktree またはリモート作業を作成できるため任意です。試す前に、新しくスコープが明確なタスクを開始し、通常のワークフローで結果を確認してください。非同期エージェント作業について詳しく確認するには、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI の slash commands を使うことで、構成、セッション共有、内部の処理状況を確認できます。このレッスンでは、次の作業を行いました。

- `/context` と `/compact` を使って、Copilot の会話コンテキスト管理を確認した。
- `/model` を使って利用可能なモデルを確認した。
- `/share` によるセッションのエクスポートまたは共有を学習した。
- 並列作業、worktree、cloud agent への任意の委任を確認した。

ほかにも利用可能な slash commands があり、Copilot CLIで確認できる内容があります。ここまでの学習を[振り返り][next-lesson]、学習を継続するための次のステップを確認しましょう。

## リソース

- [Copilot CLI command reference][cli-reference]
- [Copilot CLI でのコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
