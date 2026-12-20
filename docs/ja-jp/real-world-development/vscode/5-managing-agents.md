---
title: "演習 5 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Custom agents][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、codebase を調べ、変更を提案して file を編集し、command を実行するなど、自律的に作業します。Copilot Chat in VS Code は、あなたの machine 上でリアルタイムに実行される tool call と file 編集を表示します。diff を確認し、変更ごとに採用または取り消しを選び、follow-up prompt で会話を調整または拡張できます。editor を離れる必要はありません。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視します。
- 提案された file 編集を確認して採用します。
- 高コントラスト モードに加えてライト モードの toggle を追加するよう、session の途中で agent に指示します。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ custom agent は、高コントラスト モードを実装しています。作業中、デザイン チームから追加の依頼がありました。既定のテーマが暗すぎると感じる利用者向けに、ライト モードの toggle も追加したいとのことです。新しい会話を始める代わりに、進行中の session に追加の作業を依頼します。

## Copilot の進捗を監視する

Copilot Chat view には、agent が実行する各手順が表示されます。調査した file、実行した command、提案した編集を確認できます。各 file の編集は diff と **Keep** / **Undo** controls とともに chat 内に表示されます。

1. 演習 4 で使った Copilot Chat view に戻ります。
2. agent が作業している間、chat をスクロールして tool call を確認します。file の読み込みや編集、実行許可を求める terminal command などが表示されます。
3. agent が file の編集を提案すると、diff が chat 内に表示されます。
   - **Keep** を選択して変更を採用します。
   - **Undo** を選択して変更を取り消し、agent に別の方法を試させます。
4. chat 上部の **Files changed** 表示を開くと、この session で agent が変更した file 全体を確認できます。

> [!NOTE]
> terminal command の実行などで許可が必要な場合、agent は一時停止して **Allow** を表示します。内容を確認し、許可してもよい command のみ承認してください。

5. agent が高コントラスト モードの実装を終えるまで待ちます。最後に、変更内容の概要が表示されます。

## Agent にライト モードを追加するよう指示する

高コントラスト モードができたので、同じ会話でライト モードの toggle を追加します。同じ chat session を続けるため、agent はこれまでの作業、変更した component、styling の方法、設定した local storage の pattern を把握しています。

1. Copilot Chat の入力欄に次の follow-up prompt を送ります。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent は前の作業を確認し、ライト モードの追加を提案します。
3. 高コントラストと同様に、適用される各編集をレビューし、diff ごとに **Keep** または **Undo** を使います。
4. agent が意図と異なる方法で進める場合 (たとえば toggle UI を望まない形に refactor する場合) は、chat 入力欄の隣にある **Stop** button で停止し、補足の prompt を送ります。

> [!TIP]
> 進行中の session に指示を出すほうが、最初からやり直すより効率的です。follow-up prompt で変更を依頼したり (「CSS を簡潔にして、selector の重複ではなく CSS variable を使ってください」)、方向を修正したり (「3 つ目の toggle は追加せず、既存の設定 panel にライト モードを統合してください」)、範囲を広げたり (「両方の toggle に keyboard shortcut も追加してください」)できます。

## 変更された file をレビューする

作業を commit する前に、agent が変更したすべての内容を確認します。

1. VS Code で **Source Control** view を開きます。
2. 変更された file の一覧をレビューします。Astro component、style、関連 test などが含まれます。
3. 変更された file をいくつか開き、diff を確認します。custom agent のアクセシビリティ パターンである ARIA attribute、keyboard navigation、semantic HTML、local storage による設定保持などが反映されていることを確認します。
4. 内容に問題がなければ、Source Control panel で変更を stage して commit します。次のレッスンで公開します。

## まとめと次のステップ

Copilot Chat agent mode で進行中の session を監視して調整しました。file 編集ごとに内容をレビューして採用または取り消し、コンテキストを保ったまま follow-up prompt で作業を広げました。

このレッスンでは、次の内容を確認しました。

- agent の作業をリアルタイムで監視する
- file 編集を個別に採用または取り消す
- follow-up prompt で進行中の session を調整する

[次のレッスン][next-lesson]では、アクセシビリティの作業をプル リクエストとして公開し、このハーネスで custom agent が行った変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode を使う][agent-mode]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
