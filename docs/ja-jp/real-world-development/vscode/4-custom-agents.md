---
title: "演習 4 - Custom agents"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## Custom agent とは

GitHub Copilot の [custom agent][custom-agents-concept] を使うと、開発 workflow の特定のタスクや分野に合わせた、専門の AI アシスタントを作成できます。repository の `.github/agents` folder に Markdown file を作成して agent を定義し、目的に沿った instruction、ベスト プラクティス、コーディング パターン、専門知識を Copilot に提供できます。チームの知識を再利用可能な agent としてまとめられます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディング プラクティスに従うセキュリティ agent、一貫した test pattern を保つテスト agent などがあります。

Custom agent は、プロジェクト内の `.github/agents` folder、または `~/.copilot/agents` にある Markdown file で定義します。各 file には `name` と `description` を含む YAML frontmatter を記述し、その後に agent の動作、専門分野、instruction を定義する Markdown prompt を続けます。

### Custom agent と agent skill の違い

custom agent と [agent skill][agent-skills-concept] には役割が重なる部分があります。どちらも主に Markdown file で定義し、AI に作業方法を伝えます。分かりやすく言うと、**custom agent は作業者、skill はツール**です。

Custom agent は独自のコンテキスト ウィンドウを持ち、作業の一部として skill や別の agent を調整するように設計されています。この演習では、アクセシビリティ custom agent がアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その際、pull request workflow skill や test の実行・管理を行う skill を呼び出すこともできます。

> [!NOTE]
> custom agent の作成に唯一の正解はありません。AI のほかの使い方と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームにアクセスできるよう取り組んでいます。最近、暗い背景と文字色のコントラストが不十分で、現在のダーク テーマを読みづらいという意見が寄せられました。このアクセシビリティの課題に対応するため、デザイン チームは利用者が切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なので、できるだけ早く実装する必要があります。custom agent を使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ custom agent を確認します。
- Copilot Chat でアクセシビリティ agent を使い、高コントラスト モードを実装します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのように導くか理解するため、内容を確認しましょう。

Codespace に戻り、ターミナルを開いて `main` からアクセシビリティ作業用の新しい branch に切り替えます (演習 3 のフィルタリング PR とは分けて作業します)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、custom agent に必須です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成するときの中核となる責任
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある問題と避けるべき間違い

## Copilot Chat で custom agent を使う

VS Code の Copilot Chat view 下部にある agent dropdown には、`.github/agents` で定義されたすべての custom agent が表示されます。custom agent を選ぶと、その agent の instruction と tool を使う chat session を開始できます。

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、必要な箇所で説明します。

1. Chat view の agent dropdown で、まだ選ばれていない場合は **Agent** を選択します。

   ![Chat view の agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. Chat view 下部の agent dropdown を選択します。現在の agent が表示されます。既定では **default** です。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次の prompt をアクセシビリティ agent に送ります。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat が codebase を調べ、変更を提案してプロジェクト file を編集します。編集内容は file path と確認用の diff とともに chat に表示されます。
6. 編集が適用されると、agent が変更した作業対象を示す **Files changed** の表示が更新されます。

> [!NOTE]
> この作業には数分かかる場合があります。Copilot は実際に repository を変更し、作業に応じて Astro component、CSS、関連 test などの既存 file を編集します。

次の演習では、進行中の作業を確認して追加の指示を出します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた AI アシスタントである [GitHub Copilot の custom agent][custom-agents] を確認しました。custom agent を使うと、チームの専門知識や標準を再利用可能な形にまとめ、特定の種類の作業を Copilot がより効果的に進められるようにできます。

次の内容を学びました。

- custom agent の定義方法
- Copilot Chat agent mode で custom agent を使う方法

次は[agent の作業を監視して調整し][next-lesson]、変更を確認しながら、同じ session にライト モードの toggle を追加します。

## リソース

- [Custom agent について][custom-agents]
- [IDE で custom agent を作成する][creating-custom-agents-ide]
- [VS Code の custom agent][custom-agents-vscode]
- [Custom agent の構成][custom-agents-config]
- [awesome-copilot の custom agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP server で機能をテストする][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
