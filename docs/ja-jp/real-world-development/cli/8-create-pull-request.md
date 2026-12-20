---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instruction、skill の更新、QA profile、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、quality assurance (QA) profile、テストはすべて 1 つのブランチに保存されています。これらをまとめてレビューし、プル リクエストを作成しましょう。星評価のプル リクエスト (PR) は自分でマージしました。今回は **Agent Merge** にマージの作業を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent を複数の PR に分けます。ワークショップを効率よく進めるため、フィルタリングと品質確認の workflow 全体を 1 つの会話とブランチで進め、この PR にまとめています。

このレッスンでは、次のことを行います。

- Agent Merge とは何か、マージまでの workflow をどう自動化するかを学びます。
- 機能全体の変更と検証結果を確認します。
- フィルタリングの PR を作成します。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルタリングの workflow 全体を通して、Copilot で機能を計画、実装、検証しました。Tailspin Toys では、開発者がマージを承認する権限を保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プル リクエストをマージ可能な状態にするための残りの作業を自動化します。有効にすると、Copilot は PR をブロックしている問題に対処します。continuous integration (CI) チェックの失敗を修正し、レビュー コメントに対応し、必要に応じて rebase を行います。その後、repository で許可されていれば GitHub の auto-merge を有効にします。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその役割を任せることもできます。Agent Merge を有効にする前に、作業をレビューして問題ないと判断してください。

## Agent Merge で PR を管理する

コードの作成が完了したので、全体をレビューし、PR を作成して、残りの処理を Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力して agent の選択画面を開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドを使って PR を作成します。
5. `/pr agentmerge` を使って Agent Merge を有効にします。
6. Copilot が PR の continuous integration 処理を監視します。すべて成功したら、マージが実行されます。
7. Copilot から「PR #14 was squash-merged successfully.」のようなメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、merge queue、repository の設定、権限不足を回避しません。処理がブロックされた場合は報告された理由を確認し、repository で許可されている方法でレビュー済みのマージを手動で完了してください。

## まとめと次のステップ

コード生成、テストと検証、プル リクエストの処理など、開発プロセスの複数の部分を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge とは何か、マージまでの workflow をどう自動化するかを学びました。
- 機能全体の変更と検証結果を確認しました。
- フィルタリング PR を作成しました。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認しました。

次は、コンテキスト、モデル、共有、任意の cloud への委任に役立つ [Copilot CLI の slash command][next-lesson]を確認します。

## リソース

- [Copilot CLI でプル リクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
