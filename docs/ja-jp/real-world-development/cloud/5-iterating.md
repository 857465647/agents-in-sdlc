---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験を改善して機能を追加する複数のタスクについて、GitHub Copilot と作業しました。Copilot にコードのドキュメント追加、デザインチームが検討する関連ゲーム機能の作成、ハイコントラストとライトモードの切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝え、改善してもらいましょう。

### シナリオ

生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスを進めます。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した変更を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は監督なしで非同期にタスクを実行します。安全性を保つため、次のようなセキュリティ上の制約があります。

- Copilot はリポジトリへの読み取りアクセスのみを持ち、書き込みアクセスはコード作成に使うブランチ**だけ**に制限されます。
- Cloud agent は GitHub Actions 内で、作業用の一時的な独立環境を作成します。
- GitHub Actions ワークフローを実行するには、人間による承認が必要です。
- MCP サーバーを含め、[外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が作成した最初のプルリクエスト (PR)、つまりコードへのドキュメント追加を確認します。github.com の通常の PR 画面を使用します。

> [!NOTE]
> PR を確認すると、GitHub Copilot がファイアウォールによってブロックされたという警告が表示される場合があります。Copilot は外部 MCP サーバーへのアクセスを含む外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要に応じて [Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して PR の一覧を開きます。
3. **Add missing documentation** など、ドキュメントを追加する PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が付いています。完了するまで待ちます。数分かかる場合があるため、休憩したり、これまでに学んだことを振り返ったりしてください。

4. PR の準備ができたら、**Files changed** タブを選択して変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc doc comment など、更新されたコードとドキュメントを確認します。変更の内容は状況によって異なります。レビュー中は、演習 2 の冒頭で確認した custom instruction file に由来する TSDoc doc comment、TypeScript の規約、コメントヘッダーに注目してください。
6. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. ワークフローの承認待ちを示すインジケーターがあることを確認します。
8. ワークフローの承認待ちがある場合は、**Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。単一の Astro app に対するプロジェクトのチェックが成功するまで待ちます。完了には数分かかることがあります。

## GitHub Copilot に変更を依頼する

Copilot と PR 上で作業する方法は一方通行ではありません。チームメンバーと同じように、PR のコメントやコードへのインラインコメントで Copilot にメンションできます。Copilot はコメントを受け取ると、それに対応する新しいセッションを開始します。結果は確率的に変わるため、決まった依頼文はありません。たとえば次のような更新を依頼できます。

- 各コードファイルの先頭に、ファイルの役割を簡潔に説明するコメントヘッダーを追加する。
- TypeScript と Astro のファイルに TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. 上記の例などから、コードベースに追加したいドキュメント変更を選び、ユーザーと同じように **@copilot** にメンションしてコメントします。
2. **View Session** を選択し、Copilot の作業を確認します。Copilot が更新用の新しいセッションを開始したことに注目してください。
3. **Back to pull request** を選択して PR に戻ります。

    ![プルリクエストに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しい commit が表示されます。
5. **Files changed** タブを選択して変更をレビューします。

納得できるまで反復して依頼できます。満足したら PR を draft から ready に変更し、`main` ブランチにマージします。

![PR をレビュー可能にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などの PR を選択します。
4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
6. ワークフローの承認待ちを示すインジケーターがあることを確認します。
7. 承認待ちがある場合は、**Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

8. PR のチェック欄にワークフローが追加されます。単一の Astro app に対するプロジェクトのチェックが成功するまで待ちます。完了には数分かかることがあります。
9. **任意:** Codespace でこのブランチに切り替え、関連ゲーム機能を手動でテストできます。Codespace でターミナルを開き、Copilot が作成したブランチ名 (例: **copilot/fix-8**) を `<branch-name>` に置き換えて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を実装しました。前と同様に、Copilot cloud agent に更新を依頼して反復できます。たとえば、表示する関連ゲームの数の調整や、コメントヘッダーと TSDoc doc comment の追加を依頼できます。この Issue はカスタム指示を更新する**前**に割り当てられたことを思い出してください。**Conversation** タブでコメントを追加すると、Copilot が新しいセッションで対応します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ用カスタムエージェントで実装した機能をレビューします。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 の mission control から追加したライトモードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などの PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR には **[WIP]** が付いています。完了するまで数分待ちます。

4. **Files changed** タブを選択して、生成されたコードをレビューします。
5. 特に次の実装を確認します。
   - 表示モードを切り替える UI component
   - ユーザー設定を保持する local storage の使用
   - ハイコントラストモードとライトモードの CSS またはスタイル変更
   - アクセシビリティ属性 (ARIA label、キーボード操作など)
   - モード切り替えを管理する JavaScript / TypeScript コード
6. 問題がなければ **Conversation** タブに戻り、下へスクロールします。
7. ワークフローの承認待ちを示すインジケーターがあることを確認します。
8. 承認待ちがある場合は、**Approve and run workflows** を選択します。

    ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

9. PR のチェック欄にワークフローが追加されます。単一の Astro app に対するチェックが成功するまで待ちます。完了には数分かかることがあります。
10. **任意:** Codespace で Copilot が作成したブランチに切り替え、アクセシビリティ機能を手動でテストできます。`<branch-name>` をブランチ名に置き換えて、Codespace のターミナルで次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    その後、アプリケーションを起動し、ハイコントラストモードとライトモードをブラウザーで切り替えます。ページを再読み込みした後も設定が保持されることを確認してください。

アクセシビリティ用カスタムエージェントが、アクセシビリティのベストプラクティスに従ってこれらの機能を実装するよう Copilot を導いたことを確認してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent には、実際のバックログ項目を割り当て、その間に別の作業へ取り組む方法が適しています。いくつか Issue を作成して Copilot に割り当て、この習慣を身につけましょう。たとえば次の作業を依頼できます。

- ゲーム詳細ページに支援者向けの関心フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセス helper に入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンを通じて、次の作業を行いました。

- このリポジトリに用意された custom instruction file を確認し、cloud agent の出力への影響を理解しました。
- Issue を Copilot cloud agent に割り当て、環境のセットアップ、計画、非同期の実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使用し、ハイコントラストモードとライトモードを追加しました。
- Copilot agents ページを mission control として使い、進行中のアクセシビリティセッションを監視して誘導しました。
- Copilot の PR をレビューし、`@copilot` に変更を依頼してワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学習する場合は、ほかのハーネスも試してください。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェントモードと MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot モード、agent skill、カスタム QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への連携を使い、ターミナルからレビュー済みの変更を2つリリースします。

自分のリポジトリで、次のアイデアを試してください。

- リファクタリングやテストカバレッジの Issue を cloud agent に割り当てる。
- ほかの分野向けのカスタムエージェントを作成する。
- 別のスタック用に `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
