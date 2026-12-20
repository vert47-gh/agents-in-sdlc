---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、報告形式をカスタマイズして、フィルター機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動で動作を確認し、instruction file を使って標準に従わせました。では、test、lint、その他の continuous integration (CI) の作業はどうでしょうか。

このような作業には **agent skill** が適しています。skill は、こうした処理を適切に実行する方法を Copilot に伝えます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 報告形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では unit test、lint、型チェックに `quality-checks` skill を使います。チームは、結果を読みやすくするため、報告形式を改善したいと考えています。

## Instruction、script、resource

Agent skill は、再利用可能な task instruction、実行可能な script、補助 resource をひとまとめにし、agent が必要に応じて読み込めるようにします。skill の基本は、skill 名を付けた folder と、その中の `SKILL.md` という Markdown file です。この Markdown file には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すタイミングのガイダンスを記載します。呼び出された skill が使用する script やその他の resource を、folder 内に含めることもできます。

> [!NOTE]
> skill に追加の folder や file は必須ではありません。Tailspin Toys の `quality-checks` skill は、project にある既存の command を使用するため `SKILL.md` のみで構成されています。

skill は、team で共有して再利用する repository asset として project の `.github/skills` folder に置くことも、user skill として `~/.copilot/skills` に置くこともできます。

## Skill を確認する

unit test、lint、型チェックを実行するために Tailspin Toys team が作成した `quality-checks` skill を見てみましょう。

1. Codespace に戻り、Codespaces editor で `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭にある `name` と `description` を読みます。description から Copilot は skill を呼び出すタイミングを判断します。
3. instruction を読み、test と lint の処理をどのように進めるか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接、または自然言語で skill を呼び出せます。skill の 3 つの check を実行するよう Copilot に依頼しましょう。

1. Interactive mode のフィルタリング会話に戻ります。
2. 次の prompt を送ります。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に出力される報告を確認します。

## 報告形式をカスタマイズする

何を実行したか、成功したか、tool がどのような結果を報告したかが分かる報告に改善しましょう。skill を更新して、その形式で報告するようにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションを file の末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. file は自動的に保存されます。

## 更新した skill を実行する

変更を加えたので、動作を確認します。Copilot CLI は会話を再起動せずに、編集された skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 前とまったく同じ prompt を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に出力される報告を確認し、最初の報告と比べます。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- unit test、lint、型チェックを実行する `quality-checks` skill を確認しました。
- 結果の報告形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルター機能の PR に含めます。次は [Playwright MCP server][next-lesson] を使い、Copilot が site を直接操作できるようにします。

## Skill の例

以下の community 例は参考資料です。追加の作業ではありません。

- [Agent Skills specification][skill-spec]
- [コントリビューション workflow: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図と export script: `drawio`][drawio-example]
- [browser test: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
