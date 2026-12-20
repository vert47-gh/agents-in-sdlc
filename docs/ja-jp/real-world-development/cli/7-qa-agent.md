---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせる QA custom agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーからフィルタリングの動作を確認しました。今度は、これらの機能を QA プロセスが定義された custom agent にまとめます。

このレッスンでは、次のことを行います。

- custom agent が instruction、skill、MCP tool と連携する方法を確認します。
- 再利用可能な quality assurance profile を作成してレビューします。
- QA agent を選択し、フィルタリング Issue に照らして結果を確認します。

## シナリオ

Tailspin Toys では、プル リクエスト (PR) を作る前に、要件、コード品質、自動チェック、テスト範囲、ブラウザー上の動作を一貫した方法でレビューしたいと考えています。custom agent に QA プロセスを調整させると、再利用できるレポートも作成できます。

## Custom agent とは

custom agent は、Markdown profile で定義する専門化された Copilot です。profile では、エージェントの目的、instruction、使用できる tool を指定します。このワークショップでは `.github/agents/qa.agent.md` に QA の役割を定義し、Copilot CLI で選択します。

これまでに使ったカスタマイズには、それぞれ異なる役割があります。repository instruction はチームの標準を説明し、`quality-checks` skill は繰り返し実行できるチェックをまとめます。Playwright MCP はブラウザー ツールを提供します。QA profile は、それらを使って要件を評価し、結果を報告する方法を Copilot に伝えます。どれもほかの機能を置き換えるものではなく、別の会話も必要ありません。

## QA profile を作成する

機能の PR を作成する前に、再利用可能な QA profile の作成を Copilot に依頼します。この profile では、QA が実施するチェックと守るべき境界の両方を定義します。

1. Codespace に戻り、フィルタリングの会話が Interactive モードであることを確認します。
2. 既定のエージェントに、次の custom agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Profile を確認する

新しい agent を使う前に、意図した QA ワークフローと境界が profile に反映されているかを確認します。確認だけを依頼したのに、エージェントが機能を変更してしまう事態を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. frontmatter を確認します。`description` は必須です。`name` は省略できますが、設定すると agent の表示名が分かりやすくなります。
3. profile の指示を読み、QA が要件を確認し、repository instruction に従い、`quality-checks` skill を実行し、Playwright MCP を使うことを確認します。
4. QA が根拠を示して結果を報告し、実装コードを変更する前に確認を求め、変更を commit したりプル リクエストを作成したりしないことを確認します。
5. 必要な責任や境界が記載されていない場合は、続行する前に既定のエージェントに修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話の開始時にプロジェクトの agent を読み込みます。profile を作成したら同じフィルタリングの会話を再開し、QA を選択します。これで、それまでの会話にある Issue と計画の内容を使えます。

1. 次のプロンプトで agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成したばかりの agent は、利用可能な agent の一覧にまだ表示されない場合があります。agent は登録済みなので、上のコマンドで有効にできます。

2. 次のプロンプトで QA agent に機能をレビューするよう依頼します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したら、結果のレポートを確認します。

## まとめと次のステップ

再利用可能な専門の役割を workflow に加え、その結果を確認しました。このレッスンでは、次のことを行いました。

- custom agent が instruction、skill、MCP tool と連携する方法を確認しました。
- 再利用可能な quality assurance profile を作成して確認しました。
- QA agent を選択し、フィルタリング Issue に照らして結果を確認しました。

これで、実装、skill の更新、QA profile、テスト、検証レポートが揃いました。次は[機能 PR を作成して Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用 custom agent を作成する][create-agents]
- [Custom agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
