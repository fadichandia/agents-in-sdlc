---
title: "レッスン 4 - カスタム instructions で Copilot をガイドする"
description: "リポジトリ instructions を確認し、ドキュメント標準を追加し、フィルターコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合は、そのガイダンスを Copilot が利用できる状態にします。[instruction files][instruction-files]には、必要なコードだけでなく、コードをどのように構成するかを記述できます。フィルター機能を構築したので、Copilot が使用した instructions を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次の内容を学習します。

- リポジトリ instructions とパススコープの instruction files がエージェントに届く仕組みを確認する。
- instructions ファイルを更新し、コーディング標準に従うようにする。
- instruction files がコードに与える影響を確認する。

## シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys のガイドラインには、次の項目があります。

- コメントはコードの内容を繰り返すのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、存在する場合は注入可能な `db` 引数も記載する。
- 再利用可能な Astro コンポーネントには `Props` コントラクトを文書化し、関連コードを変更したときはコメントを最新に保つ。
- 既存の formatting と lint guidance を維持する。

instruction files を使うことで、これらのプラクティスに沿ってタスクを実行するために必要な情報を Copilot に提供します。

## Instruction files

カスタム instructions を使うと、Copilot にコンテキストや設定を提供できるため、コーディングスタイルと要件をより正確に理解できます。これは、より適切な提案やコードスニペットを得るために Copilot をガイドする強力な機能です。好みのコーディング規約、ライブラリ、コメントの種類を指定できます。リポジトリ全体または特定のファイルタイプ向けの instructions を作成し、タスクレベルのコンテキストを提供できます。

instruction filesには2種類あります。

- `.github/copilot-instructions.md`: リポジトリ内のすべての Copilot リクエストに送信される単一の instruction file。ほとんどのリクエストに関連するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルタイプ、タスク向けのガイドラインを提供します。

> [!NOTE]
> その他の instruction形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[custom instructions support reference][custom-instructions-support]を確認してください。

## プロジェクトのカスタム instruction files を確認する

開始にあたり、このスタータープロジェクトには instruction files が含まれています。変更を加える前に、既存の内容とその影響を確認します。

1. Codespace に戻ります。
2. Codespaces エディターのターミナルではなく、エディターで `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディングガイダンスを確認します。これらの instructions は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの instructions があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目します。どのファイルに instructions を適用するかを決定する glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction files と既存プロジェクトファイルへのリンクを確認します。これにより、大規模な instruction セットを再利用可能な小さなファイルに分割し、Copilot が参照すべき例を示せます。

## チームのガイダンスに instruction files を合わせる

既存のファイルは良い出発点ですが、不足があります。新しく生成する TypeScript に TSDoc コメントを追加するため、コアの `copilot-instructions.md` を変更します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを見つけます。通常は35行目付近です。
2. 最後の箇条書きとして、次の内容を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLIは会話開始時にリポジトリ instructions を読み込みます。更新した instructions を保存したら、会話を終了してフィルター会話を再開し、機能のコンテキストを失わずに新しいガイダンスを Copilot に使用させます。

1. フィルター会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLIは会話を自動保存します。
2. リポジトリのルートにある `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロン​​プトが表示された場合はフィルター会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しく生成された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction files からコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次の作業を行いました。

- リポジトリ instructions とパススコープの instruction files がエージェントに届く仕組みを確認した。
- instructions ファイルを更新し、コーディング標準に従うようにした。
- instruction files がコードに与える影響を確認した。

次は、lint とテストを一貫して実行するために、[再利用可能な quality-checks スキルをカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI 用カスタム instructions を追加する][instruction-files]
- [カスタム instructions のサポート][custom-instructions-support]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — instruction filesなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
