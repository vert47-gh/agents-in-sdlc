---
title: "レッスン 3 - エージェントモード: Plan と Autopilot"
description: "エージェントモードを確認します。Plan で方針に合意し、Autopilot で Issue からフィルター機能を構築して、Interactive で結果をレビューおよび検証します。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

プロジェクトに小さな機能を追加しました。より大規模な変更には、さらに堅牢なプロセスが必要です。GitHub Copilot app は組織の既存の workflow に沿って作業できるように設計されており、適切なものを適切な方法で構築できます。このレッスンから数回にわたり、一般的な agent 主導の開発プロセスを実践します。Issue から新機能を始め、コードの妥当性と機能の動作を確認して、最終的に project にマージします。

> [!NOTE]
> 機能の workflow を続ける間は同じ session を使います。通常は file の種類ごとに異なる session や PR を使いますが、ここでは主な概念に集中するため手順を簡略化します。

このレッスンでは、次のことを行います。

- GitHub Issue から新しい agent session を開始します。
- **Plan** mode で要件を定義します。
- **Autopilot** mode を使って新機能を実装します。
- コードをレビューします。
- browser canvas で機能を手動検証します。

機能の作業を続けながら、repository instruction を更新し、既存の quality-checks skill をカスタマイズして、MCP 検証を追加し、QA agent を作成して、機能 PR を開きます。

## シナリオ

Tailspin Toys のカタログが増え、利用者がカテゴリと publisher でゲームを絞り込む機能が必要になりました。backlog の Issue に機能は記載されていますが、カテゴリを組み合わせる方法などはコーディング前に合意が必要です。Plan mode で決定事項を整理してから、Autopilot で範囲を限定した実装を行います。

## 背景

AI コーディング agent を開発 workflow に導入しても、基本は変わりません。むしろ、さらに重要になります。多くの開発者は、次のような流れで作業します。

1. 必要な作業の詳細を記載した Issue を開きます。
2. 構築する内容の計画を作成します。
3. コードを実装してレビューします。
4. test を実行してコードを検証します。
5. 新機能を手動で検証します。
6. pull request (PR) を作成します。
7. コードのレビューと継続的インテグレーションが成功したら、コードをマージします。

> [!NOTE]
> 正確な手順はチームや Organization によって異なりますが、多くの場合は上記の流れを調整したものです。

この標準的な進め方を守ることで、AI が生成したコードが要件を満たし、人が書いたコードと同じ審査プロセスを通るようにできます。

## Session mode

**session mode** は、agent に与える自律性を制御します。prompt field の下にある dropdown から設定し、いつでも変更できます。

- **Interactive**: ユーザーと agent が協力して作業します。agent は変更を提案し、続行前に入力を待ちます。
- **Plan**: agent が最初に計画を作成します。実行前に計画をレビューして承認します。
- **Autopilot**: agent が自律的に作業し、入力を待たずにコードを書き、test を実行して、タスクが完了するまで反復します。

Plan mode で開始して計画をレビューし、その後 Autopilot で実装します。

## Issue から session を開始する

開始する前に、星評価の PR がマージされ、ローカルの `main` が最新であることを確認します。

1. sidebar の **Sessions** で Tailspin Toys repository folder を選択し、repository 上部の navigation で **Issues** を選びます。既存の **Allow users to filter games by category and publisher** Issue を開きます。template に用意された Issue なので、新しく作成する必要はありません。
2. **New session** を選択し、更新済みの `main` を基にした **new working tree** を選びます。

    ![GitHub Copilot app の Issue view で、New session ボタンを矢印で示した画面](../../../_images/app-new-session-from-issue.png)

3. Issue が session に添付されていることを確認し、mode selector から **Plan** を選びます。

> [!NOTE]
> Node.js または npm が見つからない場合は、agent に `node --version` と `npm --version` を実行するよう依頼します。通常の terminal では成功するのに session 内で失敗する場合は、app の PATH または version manager の設定を確認し、app を完全に終了して再起動します。失敗した操作と check を再試行してください。agent が npm を見つけられないという理由だけで npm を再インストールしないでください。

## フィルター機能を計画する

計画を立てることで、Copilot がコードを書く前にアプローチを確認できます。Issue から開始したため、Copilot は機能リクエストをすでにコンテキストとして把握しています。次の prompt を送ります。

```plaintext
Build this feature.
```

Copilot の質問に回答し、計画を Issue の受け入れ条件と照らし合わせます。カテゴリと publisher による絞り込み、アクセシブルな control、データアクセスの変更、test が含まれていることを確認します。カテゴリの組み合わせ方や一致するゲームがない場合の動作など、曖昧な点について話し合います。

計画には、既存の project tool を使用した lint、unit test、E2E test、型チェックを含めます。フィルター機能の実装と test に範囲を絞ります。PR は品質 workflow の完了後に作成します。計画の変更は承認前に依頼し、後で検証するために Issue の URL と合意した説明を控えておきます。

## Autopilot を明示的に承認する

計画に納得したら、**Approve and implement this plan**、または使用中の version で同等の option を選択します。承認しただけで mode が切り替わるとは限らないため、現在の mode を確認してください。mode indicator に **Autopilot** と表示されていることを確認します。

Copilot が実装を開始します。計画に沿って処理を進め、コードを生成して test を実行しながら反復します。

> [!NOTE]
> 承認するとすぐに実装が始まる場合があるため、先に計画をレビューしてください。依存関係の不足や port の競合が報告された場合は、check を完了と判断する前にセットアップの問題を解決します。自分が起動した server だけを停止してください。

## 実装をレビューして検証する

生成されたコードも、ほかのコードと同様にマージ前にレビューします。コードを確認し、サイトを実行して問題がないことを確認しましょう。

1. **Changes** を開き、フィルター機能の実装と test を確認します。
2. 複数カテゴリと publisher の組み合わせも含め、結果を Issue と承認した追加条件に照らし合わせます。変更が既存の repository instruction に従っていることも確認します。
3. lint、unit test、E2E test、型チェックの出力を確認します。省略された check は成功ではありません。
4. 実装を承認する前に失敗を解消し、影響する check を再実行します。Playwright の E2E 設定は preview を build して配信し、ローカル server を再利用することがあります。以前のレッスンではなく、この worktree の server をテストしていることを確認します。

## 新機能を確認する

コードに問題がないように見えても、実際に動くか確認しましょう。前と同じようにアプリを起動し、browser canvas でサイトを開きます。

1. 次の prompt を使い、アプリを起動して browser canvas で開くよう Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app 内に browser window が開きます。
3. category を選択し、結果が一致することを確認します。filter を解除し、publisher を選択して結果を確認します。
4. category と publisher の filter を組み合わせ、結果を Issue と承認済みの計画に照らし合わせます。複数カテゴリがサポートされている場合は、合意した組み合わせの動作も確認します。
5. 該当するゲームがない組み合わせを試し、空の状態を確認します。filter を解除または reset し、一覧全体に戻ることを確認します。
6. 確認が終わったら、次の prompt でこの session の開発 server を停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 次のレッスンに向けて session を保持する

フィルター機能の PR は、まだ作成またはマージしないでください。レッスン 4 から 8 まで、この session、worktree、branch を使い続けます。次は custom instruction をフィルター機能に適用し、続いて skill と QA の改善を追加してから、レッスン 8 でまとめた PR を作成してマージします。開発 server を停止した後は session をそのままにし、次のレッスンで同じ session に戻ってください。

## まとめと次のステップ

さまざまな agent mode を使って機能を構築し、レビューしました。このレッスンでは、次のことを行いました。

- GitHub Issue から新しい agent session を開始しました。
- **Plan** mode で要件を定義しました。
- **Autopilot** mode を使って新機能を実装しました。
- コードをレビューしました。
- browser canvas で機能を手動検証しました。

次は[custom instruction を使って][next-lesson]、コードが文書化されたプラクティスに従うようにします。

## リソース

- [GitHub Copilot app で agent session を使う][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
