---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: GitHub Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。[instruction file][instruction-files] を使うと、何をするかだけでなく、どのように進めるかも Copilot に伝えられます。

この演習では、次の作業を行います。

- リポジトリの custom instruction と、パスごとに適用される instruction file を使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がどのように Copilot に伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの実行前と実行後を比べません。Copilot cloud agent は GitHub Issue に対して非同期に動作するため、影響を同時に比較することが困難です。後続の演習で cloud agent が作成したプルリクエストをレビューする際に、instruction file の影響を確認します。

## Instruction file

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。

- データレイヤーには常に unit test が必要です。
- UI はダークモードで、モダンな印象にします。
- ドキュメントは TSDoc の doc comment としてコードに追加します。
- 各ファイルの先頭に、そのファイルの役割を説明するコメントブロックを追加します。

instruction file を使うことで、Copilot がこれらのプラクティスに沿って作業できるよう、必要な情報を提供します。

### Custom instruction

Custom instruction を使うと、コンテキストや設定を Copilot に渡し、コーディングスタイルや要件をより正確に理解させることができます。好みのコーディング規約、使用するライブラリ、含めたいコメントの種類などを指定できます。instruction はリポジトリ全体に適用することも、特定のファイル種別に対するタスク単位のコンテキストとして作成することもできます。

instruction file には次の2種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の instruction file です。技術スタック、プロジェクトの概要、ベストプラクティスなど、ほとんどの chat や CLI リクエストに関係するプロジェクトレベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語や、UI component の作成、unit test の追加などの作業に関するガイドラインを提供します。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat でのコード生成にのみ使用され、コード補完や next-edit suggestion には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction file と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[別の標準に沿った instruction file][custom-instructions-support] もサポートしています。

### Instruction file を管理するためのベストプラクティス

instruction file の作成方法の詳しい説明は、このワークショップの範囲外です。サンプルプロジェクトには、代表的なアプローチが含まれています。

- `copilot-instructions.md` には、構築中のもの、プロジェクト構造、全体的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` は、unit test、Astro component、データレイヤーなどのファイル種別や、特定のタスクに合わせた指示に使います。
- 自然言語で明確に説明し、望ましいコードと望ましくないコードの例を示します。

instruction file の作成にも AI の使用にも、唯一の正解はありません。試行錯誤しながら、自分のプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file のセットが役立ちます。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク用のファイルがあります。
>
> Copilot に instruction file の作成を依頼することもできます。各 surface での方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init` など)。このハーネスのレッスンで、関連する箇所を案内します。
>
> テンプレートや出発点を探す場合は、instruction file、custom agent、その他のリソースを集めたリポジトリ [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

このリポジトリに含まれる instruction file を確認します。中心となる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下にある **GitHub Actions Workflows** のガイダンスにも注目してください。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instruction があることを確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドの glob は repo root からの相対パスで、instruction の適用先を指定します。この例では `**/*.test.ts` などに一致する TypeScript test ファイルが対象です。
5. このプロジェクトの unit test 作成に特化した指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、一番下までスクロールします。`unit-tests.instructions.md` などの別の instruction file や、プロジェクト内のファイルへのリンクに注目します。大きな instruction セットを小さく再利用可能なファイルに分け、コード生成時に Copilot が参考にする例を示せます。(ここに記載されているパスは repo root ではなく instruction file からの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc の doc comment とファイルコメントヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

ここで行う編集は、コード内に TSDoc の doc comment とファイルレベルのコメントヘッダーを記載するよう、プロジェクト全体のルールを追加することです。後続の演習で Issue を割り当てると、cloud agent がこのルールに従います。

編集前に作業ブランチを準備します。cloud agent は Issue の対象ブランチから instruction を読み取りますが、ここでは変更を整理して commit します。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は、プロジェクトレベルの情報を Copilot に提供するためのファイルです。標準を記載して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。コーディング標準は記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加して、ファイルコメントヘッダーと TSDoc の doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンス用のリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` としても作成できます。追加した doc comment のルールのように、プロジェクト全体に適用する標準にはリポジトリレベルのファイルが適しています。

## Instruction の更新を commit、push、マージする

cloud agent は Issue の対象ブランチから instruction file を読み込みます。次の演習で Copilot に Issue を割り当てると、`main` からブランチが作成されます。そのため、cloud agent が新しい指示を利用できるよう、この変更を `main` にマージします。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを開き、マージします。次の演習で cloud agent に Issue を割り当てると、この instruction が読み込まれます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合はブランチ作成を省略して、`main` に直接 commit できます。ここでは実際のプロジェクトに近い手順を示すため、ブランチを使います。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。以降の演習で cloud agent が作成するプルリクエストを通じて、この標準が適用される様子を確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [custom instruction 作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
