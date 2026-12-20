---
title: "演習 3 - Custom agents"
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

Custom agent では、次の内容を確認します。

- custom agent の定義方法
- custom agent へのタスクの割り当て

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームにアクセスできるよう取り組んでいます。最近、暗い背景と文字色のコントラストが不十分で、現在のダーク テーマを読みづらいという意見が寄せられました。このアクセシビリティの課題に対応するため、デザイン チームは利用者が切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なので、できるだけ早く実装する必要があります。custom agent を使って機能を生成します。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent はすでに作成されています。Copilot をどのように導くか理解するため、内容を確認しましょう。

Codespace に戻り、アクセシビリティ custom agent の file を確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` field を含む YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、custom agent に必須です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコードを生成するときの中核となる責任
   - アクセシビリティのベスト プラクティス
   - HTML、CSS、JavaScript のコード例
   - よくある問題と避けるべき間違い

## Issue を作成して割り当てる

mission control は、環境内のすべての agent を管理する場所です。Copilot cloud agent にタスクを割り当てたり、進行中の作業を監視したり、追加のガイダンスを伝えたりできます。まず、高コントラスト モードを作成するタスクを Copilot に割り当てます。

1. repository を開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して Issue 作成画面を開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当て画面を開きます。
9. custom agent の一覧から **Accessibility agent** を選びます。

    ![cloud agent の割り当て画面。custom agent と Accessibility が選択されている](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドでタスクを開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた AI アシスタントである [GitHub Copilot の custom agent][custom-agents] を確認しました。custom agent を使うと、チームの専門知識や標準を再利用可能な形にまとめ、特定の種類の作業を Copilot がより効果的に進められるようにできます。

次の内容を学びました。

- custom agent の定義方法
- custom agent へのタスクの割り当て

Copilot が高コントラスト モードを実装している間に、mission control から[agent session を監視して作業を調整します][next-lesson]。

## リソース

- [Custom agent について][custom-agents]
- [組織で custom agent を使うための準備][org-custom-agents]
- [Enterprise で custom agent を使うための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: Agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
