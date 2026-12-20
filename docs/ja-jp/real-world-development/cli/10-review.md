---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプル リクエスト、再利用できるカスタマイズ、参考リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローを進めました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、バックログに登録されたフィルタリング Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプル リクエスト (PR) を手動でマージしました。
- フィルタリング Issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- custom instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、unit test、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) server を追加し、実際のブラウザーでフィルタリングを確認しました。
- quality assurance (QA) custom agent を作成して選択し、要件、テスト範囲、skill の結果、ブラウザーの確認結果を評価しました。
- フィルタリングの変更全体をレビューし、フィルタリング PR に Agent Merge を使用しました。
- コンテキスト、モデル、共有、任意の cloud への委任に使う slash command を確認しました。

## 成果物

このワークショップでは、更新済みの `main` からそれぞれブランチを作り、2 つの PR を作成しました。

1. **星評価:** ゲーム カードに既存の `starRating` と未評価状態を表示します。
2. **フィルタリングと品質確認の workflow:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA profile と関連テストを追加します。

フィルタリングの計画から PR の作成まで、同じ会話とブランチを使いました。作業を 1 つの PR にまとめ、ワークショップに集中できるようにしています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー確認という複数の方法でコードを検証しました。`quality-checks` skill は unit test、lint、型チェックを実行し、新しい形式で結果を報告しました。QA agent は PR 作成前に要件とテスト範囲を確認し、その結果をまとめました。

追加するテストは、実際の不足を補うものである必要があります。QA の実行で新しいテストが不要と判断されても、問題ありません。マージを承認する前にコードと検証結果を確認し、変更後は影響する検証をやり直してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の進め方を左右します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA profile の作成、MCP server の設定を行いました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instruction は標準を設定し、skill は繰り返し可能なタスクを説明し、custom agent は専門的な役割を定義し、MCP server は外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合った **モードとモデル** を選びます。実装前に方針を考えるには **Plan**、範囲を絞った変更を対話しながら進めるには **Interactive**、明確に定義された作業を任せるには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

基盤と同じくらいコンテキストも重要です。*何を*作りたいか、*なぜ*必要か、*どのように*進めたいかを明確に伝えると、出力が大きく変わります。

## さらに試す

基本的なワークフローを学びました。Copilot CLI には、ほかにも次のような機能があります。

- `/review` で code review agent に変更を分析してもらいます。
- `/rubber-duck` で問題を相談し、別の視点を得ます。
- `/fleet` で独立したサブタスクを並行して調整します。
- `/worktree` で別の作業を分離します。
- `/delegate` でタスクを Copilot cloud agent に送ります。

## 次のステップ

どのツールでも、上達するには使い続けるのが一番です。本番コード、趣味のコード、長年作ろうと思っていた小さなアプリなどで活用してください。学んだことをチームと共有し、チームからも学びましょう。そして、ドキュメントも確認してください。

ターミナルから Tailspin Toys をさらに拡張するには、オプションの[Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境も試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプル リクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
