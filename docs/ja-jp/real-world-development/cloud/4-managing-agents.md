---
title: "演習 4 - Agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直前の演習では、ユーザー エクスペリエンスの改善や機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の [agents page][agents-page] など、さまざまなツールで管理できます。この mission control では、開いているプル リクエスト (PR) があるすべての agent task を確認できます。実行された操作を調べたり、進行中の session に追加の指示を出したりできます。

このレッスンでは、次のことを行います。

- agents page で cloud agent のタスクを監視します。
- 進行中の session に追加機能を依頼します。

## シナリオ

高コントラスト モードの作成を agent に依頼した後、チームはライト モードも追加するよい機会だと考えました。サイトのスタイル更新と切り替え機能をすでに実装しているため、ライト モードも含めるのが自然です。高コントラストに加えてライト モードも追加するよう、agent の作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents page](https://github.com/copilot/agents) を開きます。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - codebase のドキュメントを更新する
   - ゲームを変更する API を生成する
   - Web サイトに高コントラスト モードを追加する
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。次のような操作が含まれます。
   - repository からコードを checkout する
   - Copilot が作業する環境を作る
   - MCP server をセットアップする
   - 割り当てられたタスクを完了するための各種手順を実行する

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプル リクエスト (PR) ペインも確認します。ここから PR と、監視対象の変更ファイルを確認できます。

## Cloud agent に追加の指示を出す

実行中のタスクを確認できました。次は、高コントラスト モードの作業中にライト モードの切り替えも追加するよう Copilot に依頼します。

1. 高コントラスト モードの追加に関する session を選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

    ![mission control に表示されたアクセシビリティ session](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで、数分間 session を確認します。次のようなメッセージが表示されたら作業が始まっています。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを追加します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents page の cloud agent task と、強調表示された「Steer active session while Copilot is working」ダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot が依頼を受け取り、作業に追加したことを確認します。

## Copilot に作業を進めてもらう

これまでと同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しい依頼を作業に取り込みます。

作業には数分かかります。これまで学んだことを振り返りながら、少し待ちましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して導くための中心的な場所である Copilot agents page を確認しました。この mission control では、進行中および完了したタスクを追跡し、作業内容を確認し、進行中のタスクの範囲を変更したり追加のガイダンスを与えたりできます。

次の内容を学びました。

- mission control と agents page で cloud agent のタスクを監視する
- 進行中の session に追加機能を依頼する

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプル リクエストを[反復して改善します][next-lesson]。

## リソース

- [Copilot agents page][agents-page]
- [Custom agent について][custom-agents]

---

| [← 前のレッスン: Custom agents][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
