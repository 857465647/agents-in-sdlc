---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法で進める必要があるタスクや、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。重要な方法の1つが[instruction file][instruction-files]です。コード生成に関するガイダンスを提供します。

この演習では、次の作業を行います。

- リポジトリの custom instruction と、パスごとに適用される instruction file を使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がどのように Copilot に伝わるかを確認します。
- 現在の instruction を使って、フィルタリング用の最初のデータスライス (publishers helper) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。
- 同じ prompt を再実行し、生成コードが新しい標準に従うか確認します。
- 次の演習で Copilot が更新済みのガイダンスを利用できるよう、instruction の更新とフィルタリングの最初の作業を `main` に commit します。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は確率的に動作します。この演習では、instruction を更新した後に動作の傾向がどう変化するかを確認します。出力を1文字単位で一致させることが目的ではありません。

## Instruction file

### シナリオ

優れた開発チームと同様に、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。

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
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの instruction file と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使用します。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[別の標準に沿った instruction file][custom-instructions-support] もサポートしています。

### Instruction file を管理するためのベストプラクティス

instruction file の作成方法の詳しい説明は、このワークショップの範囲外です。サンプルプロジェクトには、代表的なアプローチが含まれています。

- `copilot-instructions.md` には、構築中のもの、プロジェクト構造、全体的なコーディング標準など、プロジェクトレベルのガイダンスを記載します。
- `*.instructions.md` は、unit test、Astro component、データレイヤーなどのファイル種別や、特定のタスクに合わせた指示に使います。
- 自然言語で明確に説明し、望ましいコードと望ましくないコードの例を示します。

instruction file の作成にも AI の使い方にも、唯一の正解はありません。試行錯誤しながら、自分のプロジェクトに合う方法を見つけてください。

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

## 変更用のブランチを作成する

ここではベストプラクティスに従って、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードやモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

Custom instruction の効果を確認するため、まず現在の instruction を使って prompt を送信します。その後、instruction を更新して同じ prompt をもう一度送り、違いを確認します。

1. 前の演習で開いたエディタータブを閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に示します。
3. Chat ビューの agent picker で **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューの agent picker を示す画面](../../../_images/shared-chat-mode-selector.png)

4. 次の prompt を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べてコードを適用します。helper とテストなど、複数のファイルが変更される場合があります。
6. 提案された helper が `db` client を第1引数に取り、型付きの publishers 配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくても doc comment を追加する場合があります。その場合も問題ありません。instruction の更新後に一貫性が向上することが、この演習の要点です。

## リポジトリ全体に適用する標準を追加する

`.github/copilot-instructions.md` は、プロジェクトレベルの情報を Copilot に提供するためのファイルです。コーディング標準を記載して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。コーディング標準は記載されていますが、コード内ドキュメントのルールはありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加して、ファイルコメントヘッダーと TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンス用のリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` としても作成できます。追加した doc comment のルールのように、プロジェクト全体に適用する標準にはリポジトリレベルのファイルが適しています。

## Prompt を再実行して違いを確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` を再び開き、Copilot に対象ファイルを示します。
3. 先ほどと**同じ prompt** を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を適用させました。次の演習で使う実際のコードに、この標準が反映されています。

## Instruction を commit してブランチを push する

instruction file もほかの資産と同様に、ソース管理で管理します。instruction の更新を commit し、ブランチをリポジトリに push します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、instruction の更新と helper の変更があることを確認します。

   ```bash
   git status
   ```

3. ターミナルで次のコマンドを実行し、instruction の更新と helper の基盤となる変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加のサポートファイル (例: テスト) が表示される場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチを push したら、バックログのドキュメント標準に関する Issue に関連付けたプルリクエストを作成します。手動でも作成できますが、すでに接続済みの GitHub ツールを Copilot に使わせましょう。Issue を見つけて、Issue を閉じる PR を作成し、マージするよう依頼します。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、この演習が初めてです。プロジェクトテンプレートには GitHub のツールが設定済みなので、セットアップは不要です。Copilot が初めてツールを使うときに、VS Code から GitHub へのサインインを求められる場合があります。画面の指示に従ってください。後の演習で、この接続 (Model Context Protocol) のしくみを確認します。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する Issue を検索し、現在のブランチから PR を作成するよう Copilot に依頼します。instruction の更新と、今後のフィルタリング作業に使う publishers helper の基盤の両方を PR に記載するよう伝えます。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue の検索と PR の作成を開始します。
5. Copilot が GitHub 操作を実行するために **Allow** を求めたら、コマンドを確認して適切に許可します。
6. PR が作成されたら、次の prompt でマージし、ローカルのブランチを `main` に戻すよう Copilot に依頼します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作と shell command の実行を許可するよう求めたら、操作を確認して適切に許可します。

GitHub Copilot の支援を受けて、プルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する仕組みを確認し、VS Code の Copilot Chat を使って次の作業を行いました。

- 既存の instruction を使ってコード生成の prompt を送り、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。
- 同じ prompt を再実行し、提案されたコードに新しい標準が反映されることを確認しました。
- 次の演習で使えるよう、instruction の更新と helper の基盤を `main` に commit しました。

次は、Copilot がコードベース全体に新機能を追加する[エージェントモード][next-lesson]で instruction を活用します。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [custom instruction 作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
