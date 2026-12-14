---
title: "演習 1 - カスタム instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う場合、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知るべき背景情報がある場合は、そのコンテキストを利用できる状態にする必要があります。[instruction files][instruction-files]を使うと、Copilot に単に何をするかだけでなく、どのように実行するかを伝えられます。

この演習では、次の内容を学習します。

- リポジトリカスタム instructions とパススコープの instruction files を通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準が Copilot に届く仕組みを確認する。
- `.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS Code harness と CLI harness とは異なり、この演習では before/after プロンプトを実行しません。Copilot cloud agent は GitHub Issue で非同期に動作するため、リアルタイムの並べて比較は難しいためです。この harness の後半で cloud agent が生成する pull request をレビューするときに、instruction file の影響を確認します。

## Instruction files

### シナリオ

優れた開発チームには、開発プラクティスに関するガイドラインがあります。Tailspin Toys のガイドラインには、データレイヤーの単体テスト、モダンなダーク UI、TSDoc ドキュメントコメント、各ファイル先頭の目的説明コメントブロックが含まれます。

優れた開発チームには、開発プラクティスに関するガイドラインと要件があります。Tailspin Toys のガイドラインには、次の項目があります。

- データレイヤーには常に単体テストが必要。
- UI はダークモードでモダンな外観にする。
- TSDoc ドキュメントコメントとしてコードにドキュメントを追加する。
- 各ファイルの先頭に、そのファイルが行う処理を説明するコメントブロックを追加する。

instruction files を使うことで、Copilot がこれらのプラクティスに沿ってタスクを実行するために必要な情報を提供できます。

カスタム instructions にはリポジトリ全体と特定ファイルタイプ向けの2種類があります。

- `.github/copilot-instructions.md`: リポジトリ内のすべてのリクエストに送信される単一の instruction file。技術スタック、構築中の内容、ベストプラクティスなどを含めます。
- `.github/instructions/*.instructions.md`: TypeScript、Astro、UI コンポーネント、単体テストなど、特定のタスクやファイルタイプ向けの instructions。

> [!NOTE]
> IDE では instruction files は Copilot Chat のコード生成にのみ使用されます。Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルのファイルと `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。AGENTS.md や CLAUDE.mdなど、ほかの標準もサポートされています。

### Instruction files 管理のベストプラクティス

- `copilot-instructions.md`は、構築中の内容、プロジェクト構造、グローバルなコーディング標準など、プロジェクトレベルのガイダンスに限定します。
- `*.instructions.md`を使い、ファイルタイプやタスク固有の instructions を提供します。
- 自然言語で明確に記述し、推奨する例と避ける例を示します。

## プロジェクトのカスタム instruction files を確認する

リポジトリに含まれる instruction files を確認します。

1. `.github/copilot-instructions.md` を開きます。
2. **Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。**Code standards** の **GitHub Actions Workflows** ガイダンスにも注目します。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle、テストなどの files を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` frontmatter が `**/*.test.ts` などの対象ファイルを決定することを確認します。
5. このプロジェクトの単体テスト作成に特化した instructions を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction files と既存ファイルへのリンクを確認します。相対パスにより、再利用可能な instructions を分割し、Copilot が参照すべき例を示せます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準がありますが、インラインドキュメントを必須としていません。次の手順で TSDoc コメントとファイルヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

次に、TSDoc ドキュメントコメントとファイルレベルのコメントヘッダーを必須にするプロジェクト全体のルールを追加します。後の演習で Issue を割り当てるとき、cloud agent はこの instructions を読みます。

1. 作業用ブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md` を開きます。
3. **Code formatting requirements** セクションを見つけます。
4. 既存の標準の直後に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. `copilot-instructions.md` を保存します。

> [!TIP]
> リポジトリレベルの `.github/copilot-instructions.md`はグローバルガイダンス、`*.instructions.md`は特定の言語、ファイルタイプ、タスク向けです。今回追加したドキュメント規約にはリポジトリレベルのファイルが適しています。

## instruction の更新をコミット、プッシュ、マージする

cloud agent は Issue の対象ブランチから instruction files を読みます。次の演習で Issue を割り当てるときは cloud agent が `main` を起点にブランチを作成するため、変更を `main` に反映する必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで `custom-instructions-cloud` から `main` への pull request を作成してマージします。cloud agent は次の演習で割り当てられた Issue を処理するとき、この instructions を読みます。

## まとめと次のステップ

このプロジェクトで Copilot が instruction files からコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の新しい標準を追加しました。cloud agent が生成する pull request で、この標準が適用される様子を確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot カスタマイズ用 instruction files][instruction-files]
- [カスタム instructions 作成のベストプラクティス][instructions-best-practices]
- [カスタム instructions を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction files などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
