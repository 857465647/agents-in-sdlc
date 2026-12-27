---
title: "レッスン 8 - 機能の PR を作成してマージする"
description: "フィルタリング、instruction、スキルの更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、スキルの更新、品質保証 (QA) プロファイル、テストは、1つのブランチに保存されています。これらをまとめてレビューし、プルリクエストを開きましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にマージプロセスを任せます。

> [!NOTE]
> 通常は機能、instruction、スキル、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質確認の作業全体を1つの会話とブランチで進め、この PR にまとめました。

このレッスンでは、次の作業を行います。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを確認します。
- 機能の変更全体と検証結果を調べます。
- フィルタリングの PR を作成します。
- レビューを完了してから Agent Merge を有効にし、PR のマージを確認します。

## シナリオ

フィルタリングのワークフローを通じて、Copilot で機能の計画、実装、検証を行いました。Tailspin Toys は、マージの承認を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge の概要

**Agent Merge** は、プルリクエストをマージするために残っている作業を自動化します。有効にすると、Copilot は PR を妨げている問題に対応します。たとえば、失敗した継続的インテグレーション (CI) チェックの修正、レビューコメントへの対応、必要に応じたリベースを行います。その後、リポジトリで許可されていれば GitHub の自動マージを有効にします。

これまでは自分で **プルリクエストをマージ**を選択していました。Agent Merge にその作業を任せることもできます。Agent Merge を有効にする前に変更をレビューし、準備ができていることを確認してください。

## Agent Merge で PR を管理する

コードを作成したら、まとめてレビューして PR を作成し、残りの処理を Agent Merge に任せます。

1. Codespace に戻ります。
2. `/agent` を実行してエージェントのダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` を実行して PR を作成します。
5. `/pr agentmerge` を実行して Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションを監視します。すべてのチェックが成功すると、マージが実行されます。
7. 「PR #14 was squash-merged successfully.」のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は必須の承認、ブランチ保護、マージキュー、リポジトリ設定、権限不足を回避しません。ブロックされた場合は、報告された理由を確認し、リポジトリで許可されていればレビュー済みの変更を手動でマージしてください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストのプロセスなど、開発作業の一部を自動化しました。このレッスンでは、次の作業を行いました。

- Agent Merge と、マージのライフサイクルを自動化する仕組みを確認しました。
- 機能の変更全体と検証結果を調べました。
- フィルタリングの PR を作成しました。
- レビューを完了してから Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、クラウドへの任意の委任に便利な[Copilot CLI のスラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンドのリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
