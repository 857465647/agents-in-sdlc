---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: エージェントモード][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

エージェントモードでフィルタリング機能を実装しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに **Playwright MCP server** を接続し、Copilot に実際のブラウザーを操作させて機能をテストしてもらいます。その後、ブランチを公開して PR を開きます。

この演習では、次の作業を行います。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する仕組みを学びます。
- Playwright MCP server をワークスペースに追加します。
- Copilot に MCP server を使わせ、ブラウザーでフィルタリング機能を手動テストします。
- ブランチを公開して、フィルタリング作業のプルリクエストを開きます。

## Model Context Protocol (MCP) とは

エージェントモードは、エディターの外部にアクセスできると、さらに強力になります。Copilot が外部に接続するための標準的な方法が Model Context Protocol (MCP) です。MCP を通じて、エージェントは外部のツールやサービスとやり取りできます。

![エージェントモードがコンテキスト、LLM、ツールと連携するしくみを示す図。MCP server と VS Code extension が提供するツールを含む](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントが外部のツールやサービスと通信できます。MCP では、エージェントが最新情報 (resource) にアクセスしたり、ユーザーに代わって操作 (tool) を実行したりできます。

これらのツールや resource は、AI エージェントと外部のツール・サービスを仲介する MCP server を通じて利用します。MCP server は、既存の API や NPM package などのローカルツールとエージェントの間で通信を管理します。各 MCP server は、エージェントが利用できるツールと resource のセットを提供します。

よく使われる MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API にアクセスできます。リポジトリの作成や更新、Issue とプルリクエストの管理などを AI エージェントが実行できます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright を使ったブラウザー自動化機能を提供します。Web ページの移動、フォームへの入力、ボタンの選択などを AI エージェントが実行できます。

ほかにも、さまざまなツールや resource を提供する MCP server があります。GitHub はエコシステムの発見と貢献を促進するために [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP server はプロジェクトのほかの依存関係と同じように扱ってください。使用前にソースコードを確認し、発行元を検証し、セキュリティへの影響を検討します。信頼できる MCP server のみを使用し、機密 resource や操作へのアクセスを許可する際は注意してください。

## MCP の設定を確認する

`.vscode/mcp.json` は、この VS Code ワークスペースで利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. `github` server がすでに設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` entry はプロジェクトテンプレートに含まれているため、前の演習で Copilot が Issue のバックログを読み取れました。[リモート GitHub MCP server][remote-github-mcp-server]を使用します。ローカルにインストールする必要はありません。VS Code が HTTP で接続し、Copilot が初めてツールを使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に2つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] を使うと、Copilot がブラウザーを操作できるため、機能をテストできます。

1. `.vscode/mcp.json` を編集し、`github` と並べて `playwright` entry を追加します。ファイルは次のようになります。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` server と異なり、`playwright` はローカル server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は画面を表示せずにブラウザーを実行します。Codespace にはブラウザーを表示するデスクトップがないため、この flag が必要です。

> [!NOTE]
> Tailspin Toys プロジェクトでは E2E test に Playwright をすでに使用しているため、必要なブラウザーは通常インストール済みです。Copilot からブラウザーがないと報告された場合は、`npx playwright install chromium` を実行してから再試行します。

## Server を起動して信頼する

VS Code は MCP server を**必要に応じて**起動します。Copilot が初めて server のツールを必要としたとき、VS Code は server を起動して信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上に **Start** が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code から server を信頼するか確認された場合は、設定をレビューして、起動できるように信頼を選択します。

手動での起動は任意です。省略した場合は、次の手順で Copilot が初めてツールを必要としたときに VS Code が server を起動し、信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] を使うと、Copilot が実際のブラウザーを操作できます。自分でアプリを操作する代わりに、エージェントがページを開き、移動し、filter を適用して、表示結果を読み取り、確認内容を要約できます。会話から離れず、機能が期待どおりに動作することを手早く確認できます。

Playwright MCP server は、スクリーンショットではなくページの [accessibility tree][playwright-mcp-server] を使います。つまり、エージェントは button、link、list item など、ラベル付きの構造化された要素を使って判断します。これは支援技術と同様の情報を使うため、簡単な機能確認と軽いアクセシビリティ確認を同時に行えます。

server を接続してアプリを起動した状態で、次の prompt を使ってフィルタリング機能をテストするよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server からブラウザーを起動し、各手順を実行して結果を報告します。Issue の受け入れ条件と照らし合わせて報告を読みます。問題がある場合は、プルリクエストを開く前に質問を続けるか、コードの修正を依頼します。

> [!NOTE]
> このテストでは、アプリが `http://localhost:4321` で実行されている必要があります。dev server を停止した場合は、prompt を送信する前に再起動してください。Copilot が Playwright MCP server を初めて使うときにブラウザーをダウンロードする場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認できたので、チームがレビューできるようプルリクエスト (PR) を開きます。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルを開き、Copilot が行った変更を確認します。
2. **+** アイコンを選択して変更を stage します。
3. **Sparkle** ボタンを使って commit message を生成します。

   ![Copilot が行った変更を示す Source Control パネルの画面](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択し、ブランチをリポジトリに push します。

## プルリクエストを作成する

github.com や GitHub command-line interface (CLI) など、PR を作成する方法はいくつかあります。ここでは GitHub Copilot に PR を作成してもらいます。関連する Issue を見つけ、その Issue と関連付けて PR を作成できます。

1. Copilot Chat パネルを開き、**New Chat** を選択して新しいセッションを開始します。
2. GitHub ツールを利用できるよう、agent picker で **Agent** が選択されていることを確認します。
3. 次の prompt を使って PR を作成するよう Copilot に依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を取得して操作を実行するときに、必要に応じて **Continue** を選択します。初めて GitHub tool を使うときは、GitHub の認証を求められる場合があります。画面の指示に従ってください。
5. Copilot が Issue を検索し、正しい Issue を見つけて PR を作成する様子を確認します。
6. Copilot が生成したリンクを選択して PR をレビューします。ただし、**まだマージしないでください**。

## まとめと次のステップ

この演習では、次の作業を行いました。

- Model Context Protocol (MCP) と、MCP server が Copilot にツールを追加する仕組みを学びました。
- Playwright MCP server をワークスペースに追加しました。
- ブラウザーでフィルタリング機能を手動テストしました。
- ブランチを公開し、フィルタリング作業のプルリクエストを作成しました。

MCP server を使って機能を**テスト**しました。Copilot を拡張する方法は MCP だけではありません。次は[カスタムエージェント][next-lesson]を作成し、アクセシビリティレビューなどの対象を絞ったタスクを効率化します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP server][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
