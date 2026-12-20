---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルター機能、指示、スキルの更新、QA profile、test をまとめてレビューし、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルター機能の実装、instruction の更新、skill の更新、quality assurance (QA) profile、test を1つの branch に保存しました。これらをまとめてレビューし、pull request を作成します。星評価の pull request (PR) は自分でマージしました。今回は **Agent Merge** に PR process を管理してもらいます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent を複数の PR に分けます。ワークショップを効率よく進めるため、フィルター機能と品質 workflow 全体を1つの session と branch で進め、この PR にまとめています。

このレッスンでは、次のことを行います。

- Agent Merge とは何か、merge lifecycle をどう自動化するかを学びます。
- 機能 PR 全体と検証結果を確認します。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルター機能の workflow 全体を通じて、Copilot で機能を計画、実装、検証しました。Tailspin Toys は、マージを許可する権限を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、GitHub Copilot app で pull request をマージするまでの残りの作業を自動化します。有効にすると、app の session が pull request を読み、マージを妨げている問題に対処します。たとえば、失敗した continuous integration (CI) check の修正、レビューコメントへの対応、必要な場合の rebase などです。GitHub が許可すると PR をマージします。処理はバックグラウンドで実行され、app を再起動しても継続し、PR がマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge に任せることもできますが、コード編集とマージには明示的な許可が必要です。許可される操作と作業をレビューしてから、マージ権限を与えてください。

## Agent Merge で PR を管理する

コードの作成とレビューが完了したので、Agent Merge に PR process を管理してもらいます。

1. agent picker で **Default agent** を選択します。
2. **Create PR** の横にある dropdown を選択します。
3. **Agent Merge** を選択します。button が **Agent Merge** に変わります。
4. **Agent Merge** button を選択して処理を開始します。dropdown の項目を選択しただけでは開始されません。

Agent Merge process が開始され、次の処理を行います。

- title と説明を含む pull request を作成します。
- Issue から session を開始していれば、説明本文で関連する Issue を参照します。
- target branch に対して rebase を行うか、merge conflict に対処します。
- CI を監視して、すべての check が成功することを確認します。
- 他の開発者や Copilot code review からの feedback がないか PR を監視し、コメントを解決するために更新します。
- 任意で、すべての check が成功した後に PR を自動的にマージします。

すべての check が成功した後に、Agent Merge が PR もマージするよう許可しましょう。

5. マージを許可する前に、PR の diff と検証結果をレビューします。
6. **Agent Merge** の横にある dropdown を選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. 次の prompt で agent にマージを明示的に依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 進捗を確認し、報告された問題を解決します。続行前に、PR の状態が **Merged** であることを確認します。マージ権限が有効になったことや agent が動作中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は repository の保護設定や権限不足を回避しません。続行する前に、それらの問題を解決してください。

## まとめと次のステップ

コード生成、test と検証、pull request process など、開発プロセスの複数の部分を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge とは何か、merge lifecycle をどう自動化するかを学びました。
- 機能 PR 全体と検証結果を確認しました。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認しました。

次は[既存の canvas を使い、triage canvas を作成して][next-lesson]、agent と作業を確認、計画、視覚化するための、より豊かな方法を学びます。

## リソース

- [GitHub Copilot app で Issue と pull request を管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
