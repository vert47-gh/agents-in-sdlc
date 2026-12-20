---
title: "レッスン 1 - GitHub Copilot app のインストール"
description: "GitHub Copilot app をインストールし、テンプレートから作成したリポジトリを接続して、ワークスペースを確認し、クイックチャットを試します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** は、エージェント主導の開発に使用するデスクトップアプリケーションです。GitHub Copilot CLI を基盤とし、GitHub とネイティブに統合されているため、リポジトリ、ブランチ、CI パイプラインをすぐに利用できます。複数のエージェントに並列で作業を指示し、それぞれ独立したワークスペースで作業させ、繰り返し作業を自動化するワークフローに適しています。Node.js のインストールとプロジェクトの準備ができたので、次はアプリをインストールしてリポジトリを接続します。

このレッスンでは、次のことを行います。

- GitHub Copilot app をインストールしてサインインします。
- GitHub repository からプロジェクトをアプリに追加します。
- テンプレートで用意された backlog を含め、workspace を確認します。
- クイックチャットを試し、アプリについて質問します。

## シナリオ

チームは、増え続ける backlog に取り組むため、AI agent を導入しています。Copilot app では、Issue を選び、agent を実行し、変更をレビューして pull request をマージするまで、作業を一か所から指示できます。このレッスンでは、アプリをインストールして接続し、プロジェクトについての会話を始められるようにします。

> [!NOTE]
> 対象となる Copilot プランが必要です。Copilot Free、Copilot Student、または有料プラン (Pro、Pro+、Business、Enterprise) を利用してください。Copilot Business または Copilot Enterprise を使用している場合、管理者が **GitHub Copilot app** ポリシーを有効にしている必要があります。

## GitHub Copilot app をインストールして構成する

GitHub Copilot app を使うには、まずインストールします。Windows、macOS、Linux 向けのバージョンがあります。アプリをインストールして認証し、Tailspin Toys repository を追加しましょう。

1. browser で [GitHub Copilot app のランディングページ][download-app]を開きます。
2. 使用中のプラットフォーム向けアプリをダウンロードし、ランディングページの手順に従ってインストールします。
3. インストール後、アプリを開きます。
4. **Sign in to GitHub** を選択し、画面の案内に従って GitHub.com または GHE.com account でサインインします。データ所在地に対応する GitHub Enterprise Cloud を利用している場合は **GitHub Enterprise Cloud** を選び、求められたら `*.ghe.com` hostname を入力します。

   GitHub Enterprise Server を使用する場合は、まず cloud account で onboarding を完了します。その後、**Settings** を開き、**Accounts**、**Add account**、**GitHub Enterprise Server** の順に選択します。[Enterprise Server のサインイン ガイド][ghes-sign-in]に従い、browser でアプリを承認してください。

5. onboarding で repository を選ぶ画面が表示されたら、template から作成した Tailspin Toys repository を選択します。repository の選択をスキップし、後から追加することもできます。
6. prompt が表示されたら theme を選び、onboarding を完了します。
7. sidebar の **Sessions** に repository が表示されているか確認します。すでに表示されている場合は、再度追加する必要はありません。
8. repository がまだ接続されていない場合は、**Sessions** の横にある **+** を選択して新しい session を作成し、**Add GitHub repository** を選択します。前提条件のレッスンで記録した owner と repository 名を使います。
9. sidebar に repository が表示されていることを確認します。このレイアウトでは `tailspin-toys` などの repository folder が **Sessions** の下にまとまり、それぞれの repository の下に個別の session が表示されます。

## Workspace を確認する

プロジェクトを接続したら、workspace の各領域を確認しましょう。sidebar には、主に次の項目があります。

- **New** - ここから Copilot との新しい chat session を開始できます。
- **Pull requests** - アプリと GitHub のネイティブ統合を通じて pull request を表示します。アプリを離れずに PR の参照や絞り込み、CI 状態の確認、レビューができます。
- **Issues** - Issue を参照して絞り込み、Issue から session を開始できます。
- **Automations** — schedule またはオンデマンドで実行する、保存済みの agent task です。todo list や定期的な project maintenance など、繰り返し作業を任せるのに役立ちます。振り返りでは追加の演習ではなく、次のステップとして紹介します。
- **Customize** - MCP server、plugin、skill、その他の component を追加して Copilot app の機能を拡張します。Playwright MCP の設定で使用します。
- **Chats** — branch や独立した workspace を必要としない、質問やブレインストーミング向けの簡易的な会話です。初めて chat を開始すると表示されます。見当たらない場合は、**Sessions** の横にある **+** を選択して最初の chat を始めます。
- **Sessions** — repository folder と agent session をまとめます。`tailspin-toys` などの repository 名を選択すると repository view が開き、その下の session を選ぶと会話に戻れます。各 session は独立した workspace で実行されるため、変更を競合させずに複数の session を同時に使えます。星評価を追加するときに最初の session を開始します。

ワークショップを進めながら、workspace の機能を確認していきます。

> [!TIP]
> 迷ったときは Copilot に質問しましょう。操作方法が分からない場合や、何かが可能かどうか知りたい場合は、Copilot が案内してくれます。

### 用意された backlog を確認する

backlog のない project はほとんどなく、Tailspin Toys も例外ではありません。template の作成時に用意された backlog を確認しましょう。

1. sidebar の **Sessions** で、個別の session ではなく Tailspin Toys の repository folder を選択します。その後、repository 上部の navigation で **Issues** を選びます。
2. Issue 番号を決めつけず、タイトルで次の Issue を探します。

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. Issue を選んで詳細を読みます。各 Issue は agent session の開始点にもなります。簡単な最初の変更を終えた後、フィルター機能の Issue から作業を始めます。

> [!NOTE]
> **Issues** と **Pull requests** の一覧は自動的に絞り込まれ、Copilot app に追加した repository の項目だけが表示されます。ほかの repository の作業項目を表示するには、その repository をアプリに追加します。

## クイックチャットを試す

アプリ自体について質問すると、アプリに慣れることができます。**quick chat** は、branch や worktree を作らずに質問したりアイデアを出し合ったりできるため、すぐに終わる簡単な質問に適しています。session は必要ありません。

1. sidebar の **Chats** の横にある **+** を選択し、新しい chat を開きます。**Chats** がまだ表示されていない場合は、**Sessions** の横にある **+** を選択して最初の chat を開始します。開始後に **Chats** が表示されます。
2. アプリの session の仕組みを質問します。

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 会話 view で回答を読みます。各 session は独立した git worktree で実行されるため、変更を競合させずに複数の agent を並列実行できます。会話は続けることも、新しい chat をいつでも始めることもできます。

## まとめと次のステップ

GitHub Copilot app をインストールし、プロジェクトを接続して workspace を確認しました。次のことを学びました。

- アプリをインストールして GitHub にサインインする
- GitHub repository から project を追加する
- workspace の使い方と、**Issues** にある backlog を確認する
- quick chat で簡単な質問をする

次は[最初の agent session を開始し][next-lesson]、ゲームカードに星評価を表示する変更を加えます。

## リソース

- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app の使い始め方][getting-started]
- [GitHub Copilot app で agent session を使う][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app
