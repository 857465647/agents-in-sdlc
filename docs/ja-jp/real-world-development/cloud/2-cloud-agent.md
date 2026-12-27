---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などを自律的に行います。作業が完了すると、人間がレビューできる draft PR を作成します。これにより、手間のかかる作業を任せ、開発者はより大きな課題に集中できます。

この演習では、Copilot cloud agent を使って次の内容を確認します。

- コード生成用の環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定めた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作成した請負業者はドキュメントを適切に整備しておらず、実際にはほとんど存在しません。まず、アプリケーションのエクスポートされた関数すべてに TSDoc の doc comment を追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーのほかのタイトルを「関連ゲーム」として表示し、閲覧を続けられるようにします。まずは UX の受け入れテストに使える実装があればよく、完成度の高いものは必要ありません。この作業は現在ブロックされていますが、優先度の高い別の Issue もあります。

このような作業は後回しになりがちです。Copilot cloud agent に割り当てれば、開発者が別の作業を進めている間に非同期で対応させ、後から結果をレビューできます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、いくつかの方法があります。割り当てると、Copilot は進捗を記録する draft pull request を作成し、環境をセットアップしてタスクを開始します。作業中でも完了後でもセッションを確認できます。提案された解決策をレビューできる状態になると、プルリクエストで通知されます。

## 範囲を明確に定めた指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見単純な作業にも複雑さがあるため、[Copilot cloud agent に依頼するタスクの範囲を慎重に定めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整してください。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot の動作への影響を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を割り当てる前に、リポジトリにある instruction file を読み取り専用で確認してください。後でプルリクエストをレビューする際に、その影響を確認できます。

リポジトリの GitHub Web UI、または起動済みの Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc doc comment に関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter が `**/*.test.ts` ファイルに適用されることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、instruction file に由来する TSDoc doc comment、TypeScript の規約、コメントヘッダーが PR に含まれるか確認できます。後の演習で PR をレビューする際にも取り上げます。

## Copilot cloud agent 用の開発環境をセットアップする

コードを作成するときは、誰が作業する場合でも通常は特定の環境とセットアップ用スクリプトが必要です。Copilot にタスクを割り当てる場合も同じです。cloud agent はソフトウェアエンジニアと同様に作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する専用のセットアップワークフローを `.github/workflows/copilot-setup-steps.yml` に作成し、[環境をカスタマイズ][setup-workflow]できます。これにより、必要な開発ツールや依存関係を利用できます。このラボでは作業を円滑にし、学習機会を提供するため、ワークフローが事前に構成されています。単一の Astro app に必要な Node.js、プロジェクトの依存関係、E2E テスト用のブラウザーバイナリ、マイグレーションとシードを済ませた SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Copilot には操作用の独自トークンが渡されます。セットアップ手順に必要な最小限の権限を設定してください。
    permissions:
      # セットアップ手順の一部としてリポジトリを clone する (たとえば依存関係をインストールする) 場合は、contents: read が必要です。clone しない場合は、手順の完了後に Copilot が自動で実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ — Node.js (app 全体は Astro + Drizzle/libSQL です)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 単一 Astro app のビルドとテスト用に、ローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub Actions ワークフローと同様のファイルですが、いくつか重要な点があります。

- `copilot-setup-steps` という単一の job を含みます。この job は、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーを使うため、リポジトリの **Actions** タブから手動で実行できます。Copilot の実行を待たずにワークフローをテストできます。

## ドキュメントを追加する

ドキュメントの重要性は誰もが知っていますが、古い情報が残っていたり、ドキュメント自体がなかったりするプロジェクトは少なくありません。こうした技術的負債は放置され、生産性を下げたり、コードベースの保守や新しい開発者の参加を難しくしたりします。Copilot はドキュメント作成を得意とするため、cloud agent に依頼するのに適した作業です。バックグラウンドで必要なドキュメントを作成し、後の演習で結果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue の作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. `[WIP]: Code lacks documentation` のようなタイトルの新しいプルリクエスト (PR) を開きます。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo list を作成したことを確認します。

> [!NOTE]
> Copilot が PR に todo list を表示するまで数分かかることがあります。Copilot は環境を作成し (前述のワークフローを実行し)、プロジェクトを分析して、問題に取り組む方法を決めています。

13. todo list と、Copilot が実行するタスクを確認します。
14. プルリクエストのタイムラインを下へスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot セッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターが表示されるまで、ブラウザーの更新が必要な場合があります。

16. ライブセッションをスクロールして、Copilot の作業を確認します。コードを調べて状態を理解し、計画を考えて決定しながら、コードを作成する様子を確認できます。

作業には数分かかる場合があります。Copilot cloud agent の主な目的の1つは、タスクを非同期で実行し、開発者がほかの作業に集中できるようにすることです。この機能を活用して、別のタスクも cloud agent に割り当ててから、アプリケーションに機能を追加する作業に取りかかります。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分担できることです。デザインチーム向けの関連ゲームの追加に時間がかかるかどうかにかかわらず、その間に別の作業を進められます。cloud agent に割り当てましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue の作成画面を開きます。
4. 空白のテンプレートを使うため、**Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当て画面を開きます。

    ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことがわかります。

![Copilot が作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェアエンジニアと同様に作業するため、完了まで常に監視する必要はありません。完了後にレビューできます。次は、カスタムエージェントの作成と使用を確認します。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を確認しました。Issue を Copilot に割り当て、非同期に作業させることができます。技術的負債の解消、新機能の作成、別のフレームワークへのコード移行などに活用できます。

この演習では、次の内容を確認しました。

- コード生成用の環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定めた Issue の重要性を理解する。
- Issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業している間に、次はカスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバーも使用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
