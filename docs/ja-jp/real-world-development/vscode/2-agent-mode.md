---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

最も簡単なアプリケーションの更新でも、通常は複数の file を変更し、test などの処理を実行する必要があります。開発者は必要な file を見つけて変更し、test を実行し、問題を調べて、変更し忘れた file を探して、さらに更新することになります。作業は続いていきます。

このような場面で Copilot Agent Mode が役立ちます。

Copilot Agent Mode は IDE 内で、より自律的に作業するように設計されています。まず既存のプロジェクト構造を調べ、必要な変更を行い、test などの task を実行し、見つかった問題を自動的に修正します。Agent Mode でサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる利用体験を提供します。agent mode は IDE 内で作業し、すばやいフィードバックと対話を可能にします。cloud agent はチームの一員のように非同期で働くペア プログラマーとして、Issue とプル リクエストを通じてやり取りします。

この演習では、次の方法を学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連 file を特定し、複数の変更を調整する方法
- GitHub Copilot Agent Mode で UI とデータ レイヤーをまたぐ新機能を実装する方法
- codebase にマージする前に、Copilot Agent Mode が生成した変更と test をレビューする方法

## シナリオ

ゲームの一覧が増えてきたため、利用者がカテゴリと publisher で絞り込めるようにします。前の演習では publishers helper を追加しました。次は Copilot Agent Mode を使って、残りのデータ レイヤー、UI、test の作業を行います。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトの現在の機能を確認しましょう。

このサイトは開発者向けのテーマを持つボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro app で、build 時にページを静的 HTML として生成します。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite database に直接問い合わせます。別の backend API や client-side UI framework はありません。再利用可能なデータアクセス helper は `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小さな範囲の Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` task が用意されています。GitHub Codespace で次の手順を実行します。

1. Codespace に戻ります。前の演習を終えていれば `main` branch にいます。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング用の branch を作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次の command で Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro dev server の準備ができると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開く browser window の表示確認 dialog が出た場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro server address `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL の link を選ぶと、`https://<your-codespace-name>-4321.app.github.dev/` に自動転送されます。これは Codespace の Web server への private tunnel です。

### Web サイトを確認する

Web サイトが起動したら機能を確認できます。主な機能は次のとおりです。

- **Home Page**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **Game Details Page**: ゲームを選択すると、そのタイトル、説明、publisher、カテゴリなどの詳細ページを表示します。

## Copilot で backlog を確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、必要な箇所で説明します。

Web サイトの最初の実装は動作していますが、新しい機能を追加します。まず backlog を確認しましょう。template からプロジェクトをセットアップすると、Issue の backlog が自動的に作成されています。GitHub Copilot にそれらを表示するよう依頼します。

1. Chat view の agent dropdown で **Agent** を選択します。**Agent** は複数の file にまたがる変更を自律的に計画・実装し、ターミナル command や tool を実行します。

   ![Chat view の agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定のモデルを推奨しているわけではありません。このワークショップは Claude Sonnet 4.5 を使って作成したため、手順にも記載しています。提案の一貫性を高め、学習しやすくすることを意図しています。ただし LLM は確率的に動作するため、ワークショップの例とは異なる提案が表示されることがあります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP command を使うことがありますが、タスクは完了できるはずです。

3. 次の prompt を Copilot に送り、backlog の Issue を確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示する command を実行します。
5. 生成された Issue 一覧を確認します。

Copilot が利用者にとって役立つ度合いに基づいて優先順位も付けたことが分かります。

## Instruction file を確認する

Copilot にコードを生成させる前に、作業のコンテキストを与える instruction file を確認します。Web サイトの機能追加方法に関する情報を含む [user interface (UI)][ui-instructions] file を使います。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能を追加するときの全体的なガイダンスを確認します。次の内容が含まれます。
   - architecture の概要
   - component 設計、testability、accessibility の原則
   - Astro、Tailwind CSS、Drizzle などの file 種別ごとの instruction への link

> [!TIP]
> Instruction file から、ほかの instruction file やプロジェクト内の file を参照できます。path は instruction file からの相対パスです。これにより、再利用や複雑な instruction の分割が容易になり、例や template も示せます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくとも次の 3 つを更新します。

- データ レイヤー (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する
- フィルタリング動作の test を追加または更新する
- ゲーム一覧ページにフィルタリング UI を追加する

codebase にマージする前に test を実行して合格する必要もあります。Copilot Agent Mode にこれらの作業を依頼しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選んで新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** を選び、instruction file を追加します。

   ![UI instruction file を追加する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat view の agent dropdown で **Agent** が選択されていることを確認します。

   ![Chat view の agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. backlog の関連 Issue に基づいて機能を実装するよう、次の prompt で Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、目的の機能に関連する file を見つける様子を確認します。データ レイヤーの helper、UI、test を特定して変更し、test を実行します。

   ![Copilot がプロジェクトの file を調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、file の変更、test の実行などを行います。タスクや codebase の複雑さによっては数分かかります。処理中に code editor に **Keep** と **Undo** が表示される場合があります。完了するとすべての変更に **Keep** または **Undo** が表示されるため、作業中に選択する必要はありません。

7. Copilot に求められたら **Continue** を選んで test を実行します。

   ![Copilot Chat が test 実行の確認を求める dialog](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理中に一時停止したり、test が失敗したりする場合があります。問題ありません。Copilot は task が完了し、エラーを検出しなくなるまで、コード生成と test を繰り返します。

   ![Copilot Agent Mode との会話全体を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI tool が生成したコードは、必ずレビューしてください。

10. Web サイトを開いている browser に戻り、新しい機能を確認します。
11. すべて動作し、コードのレビューも完了したら、Copilot Chat window で **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode で Tailspin Toys Web サイトに機能を追加する方法を学びました。

- GitHub Copilot Agent Mode で UI とデータ レイヤーをまたぐ機能を実装する方法
- Copilot Agent Mode がプロジェクトを調べ、関連 file を特定し、複数の変更を調整する方法
- codebase にマージする前に、Copilot Agent Mode が生成した変更と test をレビューする方法

次は [Playwright MCP server で機能をテストし][next-lesson]、プル リクエストを作成します。

### 追加の演習 — ページ分割を実装する

ゲーム一覧が増えるとページ分割が必要になります。この演習で学んだ方法を使い、Copilot にページ分割を実装するよう依頼してください。次の点を検討します。

- 既存の instruction file を使うなど、既存のベスト プラクティスに従います。
- 利用者に page size を選択させるか、固定値にするかなど、ページ分割の方法を決めます。
- 希望どおりの実装になるよう、必要なガイダンスを prompt に含めます。
- 変更を依頼してコンテキストを追加するなど、GitHub Copilot との反復が必要な場合があります。Copilot を使うときの通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
