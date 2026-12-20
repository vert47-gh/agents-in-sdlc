---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom instructions][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどないでしょう。未解決のセキュリティ Issue、更新が必要なレガシー コード、実装する時間がなくバックログに残り続ける機能リクエストなどがあります。GitHub Copilot cloud agent は、コードの更新や機能追加などのタスクを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を速め、開発者がより大きな課題に集中できるようにします。

Copilot cloud agent では、次の内容を確認します。

- コード生成環境のカスタマイズ
- 操作を安全に実行する方法
- 範囲を明確に定めた Issue の重要性
- Copilot への Issue の割り当て

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初の Web サイトを作成した委託先が、ドキュメントを十分に整備しませんでした。現状、ドキュメントはほとんどありません。まず、アプリケーションの export された関数すべてに TSDoc doc comment を追加します。

また、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリに属する関連ゲームを表示し、利用者がほかのゲームも閲覧できるようにします。まだ仕上げられた実装は必要なく、UX の受け入れテストに使えるものを求めています。現在は作業をブロックしているものの、優先度がより高い Issue がほかにあります。

どちらも、優先順位が下がりやすいタスクです。Copilot cloud agent に割り当てると、非同期で処理されるため、開発者は別の作業に集中できます。その後、戻ってきて Copilot の成果を確認できます。

## GitHub Copilot cloud agent とは

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じようにバックグラウンドで作業できます。[GitHub Issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、いくつかの方法でタスクを渡せます。割り当て後、Copilot は進捗を追跡するドラフト プル リクエストを作成し、環境をセットアップして、タスクに取り組み始めます。作業中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プル リクエストであなたに通知します。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な操作でも、詳しく見ると複雑なことがあります。[Copilot cloud agent に割り当てるタスクの範囲][cloud-agent-best-practices]を慎重に決めてください。AI ペア プログラマーとして扱い、段階的に進め、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## この repository の custom instruction

これまでの演習では、custom instruction と Copilot への影響を確認しました。custom-instructions の演習をすでに行っていれば、`.github/copilot-instructions.md` の動作を確認したはずです。まだの場合は、ここで簡単に確認しましょう。Copilot cloud agent に作業を割り当てる前に、この repository に含まれる instruction file を読み取り専用で確認し、後からその影響を見つけられるようにします。

repository の GitHub Web UI、または起動済みの Codespace で次の file を開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript 規約と TSDoc doc comment の要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` frontmatter を確認します。この instruction は `**/*.test.ts` file に適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てたら、生成された PR で TSDoc doc comment、TypeScript 規約、file comment header を確認します。後の演習で PR をレビューするときにも、改めて取り上げます。

## Copilot cloud agent の開発環境をセットアップする

誰がコードを書く場合でも、通常は適切な環境と初期セットアップが必要です。タスクを割り当てられた Copilot も同様に、ソフトウェア エンジニアのように作業します。

cloud agent は作業環境に [GitHub Actions][github-actions] を使います。作業開始前に実行する[専用の setup workflow][setup-workflow]を `.github/workflows/copilot-setup-steps.yml` に設定して、この環境をカスタマイズできます。必要な開発ツールや依存関係を利用できるようにします。演習の流れを円滑にして学習機会を提供するため、この workflow は事前に設定されています。単一の Astro app 用に、Node.js、プロジェクトの依存関係、end-to-end test 用の browser binary、migration と seed 済みの SQLite database を Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブから setup steps をテストできるようにします
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に必要な最小限の権限を設定します。Copilot は操作用の独自 token を使います。
    permissions:
      # setup steps で依存関係のインストールなどのために repository を clone する場合は `contents: read` が必要です。clone しない場合は、手順の完了後に Copilot が自動で実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / app のセットアップ - Node.js (現在は app 全体が Astro + Drizzle/libSQL)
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

      # ローカル SQLite database を migration して seed し、build と test にデータを用意します。
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub workflow と同じ形式ですが、いくつか重要な点があります。

- `copilot-setup-steps` という単一の job が含まれています。この job は、Copilot がプル リクエストに取り組む前に GitHub Actions で実行されます。
- `workflow_dispatch` trigger を使うと、repository の **Actions** タブから workflow を手動で実行できます。Copilot が実行するのを待たずに、workflow が成功するかテストできます。

## ドキュメントを追加する

ドキュメントが重要だと理解していても、多くのプロジェクトでは情報が古かったり、そもそも存在しなかったりします。このような技術的負債は放置されやすく、生産性を下げ、codebase の保守や新しい開発者の参加を難しくします。Copilot はドキュメントの作成を得意としているため、Copilot cloud agent に依頼するのに適した Issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で成果を確認します。

1. 新しい browser tab で github.com の repository を開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当て画面を開きます。

    ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

    ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプル リクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。PR が一覧に表示されない場合は、少し待ってから browser を更新してください。
12. 数分後、Copilot が todo list を作成したことを確認します。

> [!NOTE]
> Copilot の todo list が PR に表示されるまで、数分かかることがあります。Copilot は先ほど紹介した workflow を実行して環境を作り、プロジェクトを分析して、問題に取り組む最善の方法を検討しています。

13. todo list と、実行予定のタスクを確認します。
14. プル リクエストの timeline を下にスクロールし、Copilot が Issue に取り組み始めたことを示す更新を確認します。
15. **View session** ボタンを選択します。

    ![Copilot のセッションを表示する](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新された状態が表示されない場合は、browser を更新してください。

16. live session をスクロールして、Copilot が問題にどう取り組むか確認します。コードを調査して現状を理解し、適切な計画を考え、コードを作成する様子を確認できます。

作業には数分かかります。Copilot cloud agent の主な利点は、非同期で作業を進めている間、別のタスクに集中できることです。この利点を活かすため、もう 1 つのタスクを Copilot cloud agent に割り当て、その間にアプリケーションの機能を実装します。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チーム向けの関連ゲーム セクションの追加は長時間かからないかもしれませんが、その時間をほかの作業に使えます。Copilot cloud agent に割り当てましょう。

1. github.com の repository に戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue 作成画面を開きます。
4. **Blank issue** を選択します。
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
8. 右側の **Assign to Copilot** を選択し、割り当て画面を開きます。

    ![Copilot を Issue に割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

Issue の最初のコメントに 👀 が表示され、Copilot が作業を開始したことが分かります。

![目の絵文字で Issue に取り組んでいることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼にも取り組んでいます。Copilot cloud agent はソフトウェア エンジニアのように動くため、常に監視する必要はありません。完了後にレビューすればよいのです。次は custom agent の作成と使用を確認します。

## まとめと次のステップ

このレッスンでは [GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に Issue を割り当てると、非同期で作業を進めてもらえます。技術的負債の解消、新しい機能の作成、別の framework へのコード移行などに使えます。

次の内容を学びました。

- コード生成環境のカスタマイズ
- 操作を安全に実行する方法
- 範囲を明確に定めた Issue の重要性
- Copilot への Issue の割り当て

cloud agent がバックグラウンドで作業する間、custom agent の作成と使用に進みます。[Copilot cloud agent は MCP server も使用できます][cloud-agent-mcp]。また、前のモジュールで確認した custom instruction も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: Custom agents →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
