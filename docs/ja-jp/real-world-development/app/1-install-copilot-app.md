---
title: "レッスン 1 - GitHub Copilot app のインストール"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

[GitHub Copilot app][about-copilot-app] は、エージェント主導の開発に使うデスクトップアプリです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI pipeline をすぐに利用できます。各エージェントが個別の分離されたワークスペースで並列に動く中、複数のエージェントに作業を指示したり、繰り返しの作業を自動化したりするワークフロー向けに設計されています。Node.js のインストールとプロジェクトのコピーが完了したので、次は app をインストールしてリポジトリを接続します。

このレッスンでは、次の作業を行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub リポジトリからプロジェクトを app に追加します。
- テンプレートによって用意されたバックログを含め、ワークスペースを確認します。
- クイックチャットを試して、app 自体について学びます。

## シナリオ

チームは、増え続けるバックログに対応するために AI エージェントを導入しています。Copilot app では、Issue を選び、エージェントを実行し、変更をレビューして、pull request をマージできます。このレッスンでは、app をインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、またはいずれかの有料プラン (Pro、Pro+、Business、Enterprise) を利用できます。Copilot Business または Copilot Enterprise を使用する場合、管理者が **GitHub Copilot app** ポリシーを有効にしておく必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずアプリをインストールします。Windows、macOS、Linux 向けのバージョンがあります。app をインストールして認証し、Tailspin Toys リポジトリを追加します。

1. ブラウザーで [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用しているプラットフォーム向けの app をダウンロードし、ページの手順に従ってインストールします。
3. インストール後に app を開きます。
4. **Sign in to GitHub** を選択し、画面の指示に従って GitHub.com または GHE.com のアカウントでサインインします。データ所在地に対応した GitHub Enterprise Cloud を使用する場合は **GitHub Enterprise Cloud** を選択し、求められたら `*.ghe.com` のホスト名を入力します。

   GitHub Enterprise Server を使用する場合は、まずクラウドアカウントでオンボーディングを完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインインガイド][ghes-sign-in]に従い、ブラウザーで app を認証します。

5. オンボーディング中にリポジトリを選択する画面が表示された場合は、テンプレートから作成した Tailspin Toys リポジトリを選択します。リポジトリの選択を省略し、オンボーディング後に追加することもできます。
6. テーマの選択を求められたら選択し、オンボーディングを完了します。
7. サイドバーの **Sessions** にリポジトリが表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. まだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しいセッションを作成し、**Add GitHub repository** を選択します。前提条件のレッスンで控えた owner とリポジトリ名を使います。
9. サイドバーにリポジトリが表示されることを確認します。このレイアウトでは、`tailspin-toys` のようなリポジトリフォルダーが **Sessions** の下にまとめられ、その下に個々のセッションが表示されます。

## ワークスペースを確認する

プロジェクトを接続したら、アプリの使い方を確認しましょう。サイドバーには主に次の領域があります。

- **New** — 新しい chat session を開始します。
- **Pull requests** — app の GitHub ネイティブ統合を通じて pull request を表示します。アプリを離れずに pull request の参照や絞り込み、CI 状態の確認、レビューを行えます。
- **Issues** — Issue の参照や絞り込み、Issue からのセッション開始を行います。
- **Automations** — スケジュールまたはオンデマンドで実行する、保存済みエージェントタスクです。やることリストの管理、定期的なプロジェクトの保守、その他の手間のかかる作業を任せるのに役立ちます。まとめでは次のステップとして紹介し、別の演習では扱いません。
- **Customize** — MCP server、プラグイン、スキルなどを使って Copilot app に機能を追加します。Playwright MCP の設定で使用します。
- **Chats** — ブランチや独自のワークスペースを必要としない、質問やブレインストーミング向けの軽量な会話です。最初の chat を開始すると表示されます。表示されていない場合は、**Sessions** の横の **+** を選択して最初の chat を開始します。
- **Sessions** — リポジトリフォルダーとエージェントセッションをまとめます。`tailspin-toys` などのリポジトリ名を選択するとリポジトリ画面が開き、その下のセッションを選択すると会話に戻ります。各セッションは分離された独自のワークスペースで実行されるため、複数のセッションを同時に動かしても変更が競合しません。星評価の追加で最初のセッションを開始します。

ワークショップを進めながら、ワークスペースの各機能を確認していきます。

> [!TIP]
> 迷ったときは Copilot に質問しましょう。操作方法や実行可能なことを尋ねると、案内してくれます。

### 用意されたバックログを確認する

バックログのないプロジェクトはほとんどなく、Tailspin Toys も例外ではありません。テンプレートからリポジトリを作成したときに用意されたバックログを確認しましょう。

1. サイドバーの **Sessions** で、個々のセッションではなく Tailspin Toys のリポジトリフォルダーを選択します。次に、リポジトリの上部ナビゲーションで **Issues** を選択します。
2. Issue 番号を決めつけず、次のタイトルを探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選択して詳細を読みます。各 Issue はエージェントセッションを始めるきっかけにもなります。簡単な最初の変更を行った後、フィルタリングの Issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は自動的に絞り込まれ、Copilot app に追加したリポジトリの項目だけが表示されます。ほかのリポジトリの作業項目を確認するには、そのリポジトリも app に追加します。

## クイックチャットを試す

app に慣れるには、app 自体について質問してみましょう。その用途には **quick chat** が適しています。Quick chat ではブランチや worktree を作成せずに質問やブレインストーミングができます。セッションを必要としない、その場限りの簡単な質問に便利です。

1. サイドバーの **Chats** の横にある **+** を選択して、新しい chat を開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初の chat を開始します。その後、**Chats** が表示されます。
2. app のセッションの動作について、次の質問をします。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話ビューで回答を読みます。各セッションが独立した Git worktree で実行されるため、変更が競合せず複数のエージェントを並列に動かせることがわかります。会話はいつでも続けたり、新しい chat を開始したりできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して、ワークスペースを確認しました。次の作業を行いました。

- app をインストールして GitHub にサインインしました。
- GitHub リポジトリからプロジェクトを追加しました。
- ワークスペースを確認し、**Issues** で用意されたバックログを見つけました。
- quick chat で、その場限りの簡単な質問をしました。

次は、最初の[エージェントセッションを開始][next-lesson]し、ゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使用を開始する][getting-started]
- [GitHub Copilot app でエージェントセッションを操作する][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
