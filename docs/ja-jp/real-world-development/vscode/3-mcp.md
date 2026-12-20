---
title: "演習 3 - Playwright MCP server で機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: Custom agents →][next-lesson]

agent mode でフィルタリング機能を作成しました。プル リクエストを開く前に、browser で実際に動作することを確認しましょう。自分でアプリを操作する代わりに、**Playwright MCP server** を接続し、Copilot に実際の browser を操作して機能をテストしてもらいます。その後、branch を公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) とは何か、MCP server が Copilot に tool を追加する仕組みを学びます。
- workspace に Playwright MCP server を追加します。
- browser からフィルタリング機能を手動でテストするよう Copilot に依頼します。
- branch を公開し、フィルタリング作業のプル リクエストを作成します。

## Model Context Protocol (MCP) とは

agent mode は、editor の外にあるものを利用できると、さらに強力になります。Copilot は Model Context Protocol (MCP) を使って、agent が外部の tool や service と通信できるようにします。

![agent mode の内部構造と、context、LLM、tool (MCP server や VS Code 拡張機能が提供する tool を含む) との連携を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) は、AI agent が外部の tool や service と通信するための仕組みです。MCP を使うと、AI agent は外部の tool や service とリアルタイムにやり取りできます。resource を使って最新情報にアクセスしたり、tool を使って依頼された操作を実行したりできます。

tool と resource への接続には MCP server を使います。MCP server は AI agent と外部の tool や service の間の通信を管理します。既存 API や NPM package などのローカル tool とやり取りできます。各 MCP server は、AI agent が利用できる別の tool と resource を提供します。

広く使われている MCP server の例を紹介します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub repository を管理する API にアクセスできます。AI agent で repository を新規作成したり、既存のものを更新したり、Issue やプル リクエストを管理したりできます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright による browser 自動化機能を提供します。Web page の移動、form の入力、button の選択などを AI agent が実行できます。

さまざまな tool や resource を利用できる MCP server がほかにもあります。GitHub は、エコシステム内の MCP の発見や貢献を促進するために [MCP registry](https://github.com/mcp) を運営しています。

> [!CAUTION]
> セキュリティの観点から、MCP server もプロジェクト内のほかの依存関係と同様に扱ってください。利用前にソース コードを慎重に確認し、発行元を検証して、セキュリティへの影響を検討します。信頼できる MCP server のみを使い、機密 resource や操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` file で、この VS Code workspace で利用できる MCP server を設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. 次のように、`github` server がすでに設定されています。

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

`github` entry はプロジェクト template に含まれているため、前の演習で Copilot は Issue の backlog を確認できました。[リモート GitHub MCP server][remote-github-mcp-server]を使うため、ローカルに何もインストールする必要はありません。VS Code は HTTP 経由で接続し、Copilot が初めて tool を使うときに GitHub で認証します。

## Playwright MCP server を追加する

次に 2 つ目の server を追加します。[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる browser を提供します。今回の機能をテストするのに役立ちます。

1. `.vscode/mcp.json` で `github` と並ぶように `playwright` entry を追加し、file を次のようにします。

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

2. file を保存します。

リモートの `github` server とは異なり、`playwright` は**ローカル** server です。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` flag は browser を画面に表示せずに実行します。デスクトップ画面がない Codespace では、この設定が必要です。

> [!NOTE]
> Tailspin Toys project では end-to-end test に Playwright をすでに使用しているため、通常は Playwright 用 browser もインストール済みです。後で Copilot が browser がないと報告した場合は、`npx playwright install chromium` を実行するよう依頼してから再試行します。

## Server を起動して信頼する

VS Code は MCP server を**必要に応じて**起動します。Copilot が初めて server の tool を使うときに server を起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` entry の上に **Start** が表示されます。選択して server を起動し、設定が正しいことを確認します。
2. VS Code から server を信頼するか確認されたら、設定を確認し、server を起動できるよう信頼を選択します。

手動での起動は任意です。省略した場合は、次の手順で Copilot が初めて tool を使うときに、VS Code が server を起動して信頼を確認します。

## フィルタリング機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作する実際の browser を提供します。自分でアプリを操作する代わりに、agent が page を開き、移動し、filter を適用して、その結果を読み上げ、確認内容をまとめます。会話を中断せず、機能が期待どおりに動くかをすばやく確認できます。

Playwright MCP server は、screenshot ではなく page の [accessibility tree][playwright-mcp-server] を参照します。つまり、agent は button、link、list item など、構造化されてラベルの付いた要素を、支援技術と同じように扱います。そのため、簡単な機能確認がアクセシビリティの基本的なチェックにもなります。

server を接続し、アプリを実行した状態で、作成したフィルタリング機能を試すよう Copilot に依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot は Playwright MCP server から browser を起動し、各手順を実行して結果を報告します。Issue の受け入れ条件と照らし合わせて報告内容を読みます。問題がある場合は、追加の質問をするか、プル リクエストを開く前にコードの修正を依頼します。

> [!NOTE]
> この test には、アプリが `http://localhost:4321` で実行されている必要があります。dev server を停止していた場合は、prompt を送る前に再起動します。Copilot が Playwright MCP server を初めて使うときは browser のダウンロードが必要な場合があります。browser がないと報告されたら、`npx playwright install chromium` を実行するよう依頼してから再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Branch を公開してプル リクエストを作成する

機能が動作することを確認できたので、チームでレビューするプル リクエスト (PR) を作成します。まず `filtering-vscode` branch を公開します。

1. Codespace で **Source Control** panel を開き、Copilot が行った変更を確認します。
2. **+** icon を選択して変更を stage します。
3. **Sparkle** button を使って commit message を生成します。

   ![変更された file を表示する Source Control panel のスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択して branch を repository に push します。

## プル リクエストを作成する

github.com や GitHub command-line interface (CLI) など、PR を作成する方法はいくつかあります。GitHub Copilot を使っているので、PR の作成も依頼しましょう。関連する Issue を見つけ、PR と関連付けられます。

1. Copilot Chat panel に移動し、**New Chat** を選択して新しい session を開始します。
2. agent dropdown で **Agent** が選択され、Copilot が GitHub tool を使えることを確認します。
3. 次の prompt で PR の作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Copilot が情報を取得したり操作を実行したりするとき、必要に応じて **Continue** を選択します。GitHub tool を初めて使うときは GitHub への認証を求められる場合があります。案内に従って許可してください。
5. Copilot が Issue を検索し、該当するものを見つけて PR を作成する様子を確認します。
6. Copilot が生成した link を選択して PR をレビューします。ただし、まだ**マージしないでください**。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) とは何か、MCP server が Copilot に tool を追加する仕組みを学びました。
- workspace に Playwright MCP server を追加しました。
- browser からフィルタリング機能を手動でテストしてからリリースする方法を確認しました。
- branch を公開し、フィルタリング作業のプル リクエストを作成しました。

MCP server を使って機能を*テスト*しましたが、MCP は Copilot を拡張する方法の 1 つにすぎません。次は、アクセシビリティのレビューなど、対象を絞ったタスクを効率化する[custom agent を作成します][next-lesson]。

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
