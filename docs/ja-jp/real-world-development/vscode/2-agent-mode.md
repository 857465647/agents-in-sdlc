---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの小さな更新でも、複数のファイル変更やテストの実行が必要になることがあります。開発者は、必要なファイルを探して変更し、テストを実行し、問題を調べ、変更漏れがあれば再び更新します。作業は次々と発生します。

こうした作業を支援するのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内でより自律的に動作します。プロジェクト構造を調べ、必要なファイルを更新し、テストなどのタスクを実行し、問題が見つかった場合は自動的に修正を試みます。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、エージェントモードと cloud agent は異なる用途を想定しています。エージェントモードは IDE 内で作業するため、短いフィードバックサイクルで対話できます。Cloud agent はチームの一員のように非同期で作業し、Issue やプルリクエストを通じてやり取りします。

この演習では、次の方法を学びます。

- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、複数ファイルにまたがる変更を行う。
- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる機能を実装する。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする。

## シナリオ

ゲーム一覧が増えてきたので、ユーザーがカテゴリーやパブリッシャーで絞り込めるようにします。前の演習で publishers helper を追加しました。今回は Copilot Agent Mode を使い、残りのデータレイヤー、UI、テストを実装します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを見て現在の機能を確認しましょう。

Web サイトは開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲーム一覧を表示し、ゲームの詳細を確認できます。サイトは Astro app 1つで構成され、ビルド時に静的 HTML としてページをレンダリングします。ページは frontmatter から Drizzle ORM を使ってローカル SQLite データベースを直接検索します。別のバックエンド API やクライアント側 UI framework はありません。再利用可能なデータアクセス helper は `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使った小さな Astro `<script>` を追加します。

### Web サイトを起動する

Web サイトを簡単に起動できるように、単一の Astro dev server を起動する `npm run dev` タスクが用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習後なので、`main` にいるはずです。
2. Codespace で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備ができると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザーウィンドウを開くか尋ねるダイアログが表示されたら、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルに表示された Astro server のアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、自動的に `https://<your-codespace-name>-4321.app.github.dev/` にリダイレクトされます。これは Web server をホストしている Codespace への非公開トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。

- **Home Page**: タイトル、画像、説明があるボードゲームの一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、パブリッシャー、カテゴリーなどの情報を含む詳細ページが表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードやモデルの選択は演習ごとに異なります。必要な場合は各手順で説明します。

サイトの初期実装は動作していますが、新しい機能を追加したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップすると、Issue のバックログが自動的に作成されています。GitHub Copilot に一覧を表示してもらいます。

1. Chat ビューの agent picker で **Agent** を選択します。Agent は複数のファイルにまたがる変更を自律的に計画・実装し、terminal command やツールを実行します。

   ![Chat ビューの agent picker を示す画面](../../../_images/shared-chat-mode-selector.png)

2. 使用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。ワークショップを作成したときに Claude Sonnet 4.5 を使ったため、指示に含めています。参加者が得る提案をある程度そろえて学習しやすくするためですが、LLM は確率的に動作するため、提案が説明と異なる場合があります。これは正常であり、想定される動作です。

> [!NOTE]
> 確率的な動作のため、Copilot が異なる MCP command を使う場合がありますが、タスクを完了できるはずです。

3. 次の prompt を送信し、バックログの Issue を表示するよう Copilot に依頼します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、Issue 一覧を取得する command を実行します。
5. 生成された Issue 一覧を確認します。

Copilot がユーザーに最も役立つと思われる項目に基づいて、優先順位を提案したことを確認してください。

## Instruction file を確認する

エージェントにコードを生成してもらう前に、作業のコンテキストを伝える instruction file を確認しましょう。この Web サイトへの機能追加の進め方を説明している [user interface (UI)][ui-instructions] file を使用します。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加の進め方に関する全体的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要。
   - component の設計、テスト容易性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、ファイル種別ごとの instruction file へのリンク。

> [!TIP]
> Instruction file から、別の instruction file やプロジェクト内のファイルを参照できます。パスは instruction file の場所からの相対パスです。複雑な指示を再利用できる小さなファイルに分割し、例やテンプレートを示せます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の3つの更新が必要です。

- データレイヤー (`src/lib/`) のフィルタリングロジックを追加または調整する。
- フィルタリング動作のテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前にテストを実行し、成功させる必要もあります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択し、UI instruction file を追加します。

   ![UI instruction file を選択する画面の例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent picker で **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker を示す画面](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づき、次の prompt で機能を実装するよう Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを探す様子を確認します。データレイヤー helper、UI、テストを見つけてファイルを変更し、テストを実行します。

   ![Copilot がプロジェクトのファイルを調べている画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調査し、ファイルを変更してテストを実行します。タスクやコードベースの複雑さによっては数分かかる場合があります。作業中にコードエディターに **Keep** と **Undo** が表示される場合があります。作業が完了すると、すべての変更に対して **Keep** または **Undo** を選べるため、処理中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![テストを実行してよいか Copilot Chat で確認する画面](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、テストが失敗したりする場合があります。Copilot はエラーがなくなるまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode の Chat セッションが完了した画面](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot やその他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いているブラウザーに戻り、新しい機能を確認します。
11. 動作を確認してコードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys Web サイトに機能を追加する方法を確認しました。次の内容を学びました。

- GitHub Copilot Agent Mode で UI とデータレイヤーにまたがる機能を実装できる。
- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、連携した変更を行える。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする。

次は [Playwright MCP server で機能をテスト][next-lesson]し、プルリクエストを作成します。

### ボーナス演習 — ページネーションを実装する

ゲーム一覧が増えると、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを依頼してください。実装時には次の点を検討します。

- 既存の instruction file を使うなど、ベストプラクティスに従う。
- ページサイズをユーザーが選べるようにするか、固定値にするかを決める。
- 望む実装に必要なガイダンスを prompt に含める。
- 必要に応じて GitHub Copilot に変更を依頼し、コンテキストを追加して反復する。これは Copilot を使う通常のワークフローです。

## リソース

- [Copilot の ask、edit、agent mode — 各モードの役割と使い分け][choose-mode]
- [VS Code のエージェントモード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
