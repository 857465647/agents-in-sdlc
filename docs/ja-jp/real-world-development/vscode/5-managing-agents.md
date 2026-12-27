---
title: "演習 5 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタムエージェント][previous-lesson] |
|:--|

GitHub Copilot をエージェントモードで使うと、コードベースを調査し、変更を提案し、ファイルを編集し、command を実行します。VS Code の Copilot Chat では、ツール呼び出しやファイル編集をリアルタイムで確認できます。差分をインラインでレビューし、個々の変更を承認または取り消し、エディターを離れずに follow-up prompt を送って作業を調整・拡張できます。

この演習では、次の作業を行います。

- アクセシビリティエージェントの作業をリアルタイムで監視します。
- 提案されたファイル編集をレビューして承認します。
- 作業中のエージェントを誘導し、ハイコントラストに加えてライトモードの toggle を追加します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ用カスタムエージェントは、ハイコントラストモードを実装しています。作業中に、デザインチームから追加の依頼がありました。既定のテーマを暗すぎると感じるユーザー向けに、ライトモードの toggle も追加してほしいとのことです。最初から新しい会話を始めるのではなく、既存のセッションを誘導して作業を拡張します。

## Copilot の進捗を監視する

Copilot Chat ビューには、エージェントが行う各手順、調査したファイル、実行した command、提案された編集が表示されます。ファイルの編集は差分と **Keep** / **Undo** の操作とともに chat 内に表示されます。

1. 演習 4 で使用した Copilot Chat ビューに戻ります。
2. エージェントの作業中に chat をスクロールし、ツール呼び出しを確認します。ファイルの読み取りと編集、実行を求められた terminal command が表示されます。
3. エージェントがファイル編集を提案すると、差分がインラインに表示されます。
   - **Keep** を選択して変更を承認します。
   - **Undo** を選択して変更を取り消し、エージェントにもう一度試してもらいます。
4. Chat の上部にある **Files changed** を開くと、このセッションでエージェントが変更したファイル全体を確認できます。

> [!NOTE]
> terminal command の実行などで権限が必要な場合、エージェントは一時停止して **Allow** の確認を表示します。内容を確認し、許可する command のみ承認してください。

5. エージェントがハイコントラストモードの実装を完了するまで待ちます。最後に、変更内容の概要が表示されます。

## エージェントを誘導してライトモードを追加する

ハイコントラストモードが追加されたら、同じ会話でライトモードの toggle も依頼します。同じ chat session を続けるため、エージェントは以前の作業で扱った component、スタイル、local storage のパターンなどのコンテキストを維持します。

1. Copilot Chat の入力欄に次の follow-up prompt を送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. エージェントは既存の変更を調べ、ライトモードの追加を提案します。
3. 変更が提案されるたびにレビューし、**Keep** または **Undo** を使います。
4. エージェントの方針が意図と異なる場合 (たとえば toggle UI を予想外にリファクタリングしようとする場合) は、chat 入力欄の横にある **Stop** ボタンで停止し、補足の follow-up message を送ります。

> [!TIP]
> 作業中のセッションを誘導すると、最初からやり直すより速く調整できます。follow-up prompt で修正を依頼できます (「CSS を簡潔にして、selector の重複ではなく CSS variable を使う」など)。また、方向を修正する依頼 (「3つ目の toggle を追加せず、既存の設定パネルにライトモードを追加する」など) や、範囲を広げる依頼 (「両方の toggle にキーボードショートカットも追加する」など) もできます。

## 変更されたファイルをレビューする

作業を commit する前に、エージェントが変更した内容を確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧を確認します。Astro component、スタイル、関連テストなどが更新されているはずです。
3. 変更されたファイルをいくつか開き、差分を確認します。カスタムエージェントのアクセシビリティ指針 (ARIA 属性、キーボード操作、semantic HTML、local storage による設定保持) が反映されていることを確認します。
4. 問題がなければ **Source Control** パネルで変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat のエージェントモードを使って、作業中のセッションを監視し、誘導しました。ファイル編集を確認し、個別の変更を承認または取り消し、コンテキストを維持したまま follow-up prompt で作業を拡張しました。

このレッスンでは、次の作業を行いました。

- エージェントの作業をリアルタイムで監視しました。
- 個々のファイル編集を承認または取り消しました。
- follow-up prompt を使って、セッションの途中で作業を誘導しました。

次のレッスンでは、アクセシビリティに関する変更をプルリクエストとして公開し、このラボでローカルのカスタムエージェントが生成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [エージェントモードを使う][agent-mode]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
