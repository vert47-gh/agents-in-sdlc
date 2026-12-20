---
slug: ja-jp/real-world-development/app
title: "GitHub Copilot app"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app](https://docs.github.com/copilot/concepts/agents/github-copilot-app)** は Copilot CLI を基盤とするデスクトップアプリケーションです。agent 主導の開発に集中できる単一の workspace を提供します。並列 agent session、切り替え可能な session mode、共有 canvas、GitHub Issue と pull request のネイティブな管理機能があります。さらに **Agent Merge** を使うと、rebase、レビューの feedback、continuous integration (CI) の修正、merge に至るまで pull request の処理を支援します。

このワークショップでは、Tailspin Toys の一連の workflow に取り組みます。

1. プロジェクトを準備し、app をインストールして repository を接続し、workspace と用意された backlog を確認します。
2. 星評価の小さな変更を行い、browser でレビューして、最初の pull request (PR) を手動でマージします。
3. フィルター Issue から開始し、**Plan** mode で方針を決め、**Autopilot** mode で実装して、**Interactive** mode でレビューします。
4. repository instruction を更新し、フィルター機能の作業に適用します。
5. 既存の `quality-checks` skill をカスタマイズし、project の check に使用します。
6. Playwright Model Context Protocol (MCP) server を追加し、browser でフィルター機能を確認します。
7. quality assurance (QA) custom agent を作成し、要件、coverage、検証結果をレビューします。
8. フィルター機能全体をレビューし、2 つ目の PR に Agent Merge を使用します。
9. canvas が利用可能か確認し、Database Explorer を使います。その後、repository に保存する triage canvas を作成してテストします。必要な機能が利用できない場合は、問題を記録し、読み取り専用の代替手段を使うか、振り返りに進みます。

ワークショップでは PR を 2 つ作成します。1 つ目は星評価、2 つ目は instruction の更新、skill の更新、QA profile、test を含むフィルター機能です。どちらも更新済みの `main` から始めます。フィルター機能と品質 workflow は1つの session、worktree、branch を共有するため、各 tool を試しながら作業を積み重ねられます。最後の canvas 演習も同じ session で行い、PR workflow を繰り返さずに共有 surface の作成とテストに集中します。

## レッスン

| レッスン | トピック | 説明 |
|--------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | Node.js をインストールし、Tailspin Toys project の自分用コピーを作成します |
| [1. Copilot app のインストール][ex1] | セットアップ | app をインストールして project を接続し、workspace を確認します |
| [2. 星評価の追加で小さな成果を得る][ex2] | 最初の変更 | 既存の評価と未評価時の表示を追加し、PR 1 をマージします |
| [3. エージェントモード: Plan と Autopilot][ex3] | エージェントモード | Issue から機能を計画し、Autopilot で実装して Interactive mode でレビューします |
| [4. カスタム指示による Copilot のガイド][ex4] | コンテキスト | instruction を確認して更新し、フィルター機能に適用します |
| [5. quality-checks skill のカスタマイズと使用][ex5] | 繰り返し実行できる check | 既存の skill を確認し、報告形式を変更して実行します |
| [6. Playwright MCP による機能の検証][ex6] | browser での観察 | Customize から MCP を設定し、フィルターの動作を確認します |
| [7. QA agent の作成と使用][ex7] | 要件と coverage | 専門 profile を作成して選び、最後の検証結果を集めます |
| [8. 機能 PR の作成とマージ][ex8] | レビューと merge | フィルター、instruction、skill、QA profile、test をレビューし、2 つ目の PR に Agent Merge を使用します |
| [9. Canvas の確認と作成][ex9] | コラボレーション | Database Explorer を使用し、repository に保存する triage canvas を作成してテストします |
| [10. 振り返りと次のステップ][ex10] | まとめ | workflow、成果物、参考リソースを確認します |

## 前提条件

ワークショップに参加する前に、次のものを用意してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランを持つ GitHub account
- [ ] **macOS、Linux、Windows** のいずれかを実行する computer
- [ ] computer に[インストールされた Git][install-git]

> [!TIP]
> 有料プランを利用していない場合、認定された学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、code review、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

> [!NOTE]
> Copilot app は Codespace ではなく自分の computer で動作します。[前提条件の演習][ex0]では、app をインストールする前に Node.js をインストールし、project の自分用コピーを作成します。

> [!NOTE]
> Copilot Business または Copilot Enterprise を使う場合は、管理者が **GitHub Copilot app** policy を有効にしている必要があります。これは Copilot CLI policy とは別です。

## はじめる

**[前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-app/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-canvases/
[ex10]: 10-review/
[install-git]: https://github.com/git-guides/install-git
[callout-student-plan-education]: https://github.com/education/students
