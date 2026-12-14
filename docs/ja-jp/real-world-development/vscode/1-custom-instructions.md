---
title: "演習 1 - カスタム instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使う場合、コンテキストが重要です。[instruction files][instruction-files]を使うと、Copilot にプロジェクト固有のコーディングガイドラインやドキュメント標準を伝えられます。

この演習では、次の内容を学習します。

- リポジトリカスタム instructions とパススコープの instruction files が Copilot に届く仕組みを確認する。
- 現在の instructions を使ってフィルター用の最初のデータスライスである publishers helper を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。
- 同じプロンプトを再実行し、新しい標準が生成コードに反映されることを確認する。
- instructions の更新とフィルターの一部を `main` にコミットし、次の演習で更新後のガイダンスを使用できるようにする。

> [!CAUTION]
> 生成コードは設定した一部の標準と異なる場合があります。Copilot は確定的ではありません。この演習の目的は、instructions 更新後の動作の傾向を確認することで、文字単位で出力を一致させることではありません。

## Instruction files

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインがあります。Tailspin Toys のガイドラインには、データレイヤーの単体テスト、モダンなダーク UI、TSDoc コメント、各ファイル先頭に目的を説明するコメントブロックが含まれます。

instruction files を使うことで、Copilot にこれらのプラクティスに沿ってタスクを実行するために必要な情報を提供できます。

優れた開発チームには、開発プラクティスに関するガイドラインがあります。Tailspin Toys のガイドラインには、データレイヤーの単体テスト、モダンなダーク UI、TSDoc コメント、各ファイル先頭の目的説明コメントが含まれます。

### カスタム instructions

カスタム instructions を使うと、Copilot にコーディングスタイル、要件、好みの規約を伝えられます。リポジトリ全体または特定のファイルタイプ向けに作成できます。

カスタム instructionsにはリポジトリ全体と特定ファイル向けの2種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のほとんどの Copilot リクエストに適用される単一ファイル。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルタイプ、タスク向けの instructions。

> [!NOTE]
> IDEでは instruction files は Copilot Chat のコード生成にのみ使用され、コード補完や次の編集候補には使用されません。Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルのファイルと `applyTo` frontmatterを持つ `*.instructions.md` を使用します。AGENTS.md や CLAUDE.md など、ほかの標準もサポートされています。

### Instruction files 管理のベストプラクティス

`copilot-instructions.md` は、構築中の内容、プロジェクト構造、グローバルなコーディング標準など、プロジェクトレベルのガイダンスに限定します。`*.instructions.md` を使い、ファイルタイプやタスク固有の instructions を提供します。自然言語で明確に記述し、推奨する例と避ける例を示します。

> [!TIP]
> GitHub Copilot を使用するすべてのプロジェクトには instruction files を用意することを推奨します。このプロジェクトには [UI 更新][ui-instructions]や [Astro][astro-instructions]など多数のタスク向け filesがあります。テンプレートや開始点を探す場合は、instruction files、カスタムエージェント、ほかのリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトの instruction files を確認する

1. `.github/copilot-instructions.md` を開き、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** を確認します。
2. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの files を確認します。
3. `.github/instructions/unit-tests.instructions.md` の `applyTo` が `**/*.test.ts` を対象にすることを確認します。
4. `.github/instructions/drizzle.instructions.md` を確認し、ほかの instructions や既存ファイルへのリンクを確認します。

> [!NOTE]
> **Code formatting requirements** セクションにはコーディング標準がありますが、インラインドキュメントは必須になっていません。TSDoc コメントとファイルヘッダーのルールを追加します。

## 作業用ブランチを作成する

1. Codespace に戻ります。
2. 新しいターミナルを開きます。

   ```bash
   git checkout -b custom-instructions
   ```

## instructions を更新する前に Copilot Chat を使用する

> [!TIP]
> **Copilot Chat を開く**
>
> Copilot Chat パネルを開き、**New Chat** を選択してクリーンな会話を開始します。

1. 前の演習で開いたタブを閉じます。
2. `src/lib/publishers.ts` を開きます。
3. Chat のエージェントピッカーから **Agent** を選択します。
4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを確認し、`src/lib/publishers.ts` とテストを含む変更を適用します。
6. 提案された helper が `db` クライアントを第1引数に持つ型付き関数で、`publisher` 配列を返すことを確認します。これは `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーがないことを確認します。

## 新しいリポジトリ標準を追加する

1. `.github/copilot-instructions.md` を開きます。
2. **Code formatting requirements** セクションを見つけます。
3. 次の Markdown を既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## プロンプトを再実行して変更を確認する

1. Copilot Chatで **New Chat** を選択します。
2. `src/lib/publishers.ts` を開きます。
3. 同じプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に目的を説明するコメントブロックが追加されることを確認します。
5. 提案された関数に目的、`db` パラメーター、戻り値を説明する TSDoc コメントが追加されることを確認します。

## instructions と helper をコミットしてブランチをプッシュする

1. `git status` を実行し、変更を確認します。

   ```bash
   git status
   ```

2. instructions と helper、テストなどの関連ファイルをステージします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

1. Copilot Chat で **Agent** を選択します。
2. instructions ファイル更新に関連する Issue を見つけ、現在のブランチから PR を作成し、Issue をクローズする旨と publishers helper の追加を記述するよう依頼します。
3. Copilot が GitHub 操作を代行する場合は、内容を確認して **Allow** を選択します。
4. PR を作成したら、`main` にマージし、ローカルで `main` に戻って最新コードをプルするよう依頼します。

## まとめと次のステップ

このプロジェクトで Copilot が instruction files からコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 現在の instructions を使ってコード生成プロンプトを送信した。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加した。
- 同じプロンプトを再実行し、新しい標準が提案コードに反映された。
- instructions 更新と helper の基盤を `main` にコミットした。

次は、[エージェントモード][next-lesson]でフィルター機能を構築します。

## リソース

- [GitHub Copilot カスタマイズ用 instruction files][instruction-files]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [カスタム instructions を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot 用の個人カスタム instructions][personal-instructions]
- [Awesome Copilot — instruction filesなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
