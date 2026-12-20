---
title: "レッスン 2 - 星評価の追加で小さな成果を得る"
description: "GitHub Copilot app で最初の agent session を開始し、ゲームカードに小さな変更を加えて、最初の pull request としてマージします。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

workspace を確認して quick chat を試しました。次は **agent session** を開始し、プロジェクトに最初の変更を加えます。変更は小さくしましょう。ゲームのデータにはすでに星評価がありますが、ホームページのゲームカードには表示されていません。agent に表示を依頼し、変更をレビューして、最初の pull request としてマージします。

このレッスンでは、次のことを行います。

- agent session を開始し、その構成を学びます。
- 小さく対象を絞った変更を agent に依頼します。
- workspace の diff view で変更をレビューします。
- アプリをローカルで実行し、browser で変更を確認します。
- 最初の pull request を作成してマージします。

## シナリオ

Tailspin Toys の各ゲームには星評価があり、ゲーム詳細ページにはすでに表示されています。しかし、ホームページのゲームカードにはタイトル、category、publisher、説明しか表示されていません。ウォームアップとして、各カードに既存の評価を表示するよう agent に依頼します。小さく独立した、最初の session にぴったりの変更です。

## Session の構造

**session** とは、専用の分離された workspace で実行される agent との会話です。各 session には**専用の git worktree と branch**が割り当てられます。そのため、一方で機能を追加し、もう一方で bug を修正するなど、変更を競合させずに複数の session を同時に実行できます。sidebar では repository ごとに session がまとめられています。session を選ぶと切り替えられます。

session 内には、agent との**会話**、file を調べて編集する agent の**tool 操作**、diff とともに表示される**変更ファイル一覧**があります。

## Session を開始して変更を依頼する

新しい session を開始し、プロジェクトを確認して機能の実装に取りかかりましょう。[アプリのセットアップ][prior-lesson]で、GitHub repository から project を追加しました。その repository 用の新しい session を作成し、変更を依頼します。

1. GitHub Copilot app に戻ります。アプリを閉じている場合は開きます。
2. sidebar 上部の **+** を選択して session を開始します。
3. repository として `tailspin-toys` を選択します。
4. **new working tree** と **Interactive** mode を選択して、次の prompt で変更を依頼します。

    ```plaintext
    Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
    ```

5. <kbd>Enter</kbd> を押して、Copilot に prompt を送ります。

Copilot app は、まずプロジェクトの分離されたコピーである新しい worktree を作成します。次に project を調べ、機能追加に必要な file を見つけてコードを作成します。これで Copilot app を使って機能を追加できました。

## 差分をレビューする

AI が生成した変更は、どれほど小さくてもマージ前にレビューします。Copilot app 内で変更を確認しましょう。

1. アプリの右上にある **Toggle review panel** を選択します。開いた panel で **Changes** を選び、変更ファイルとその diff を確認します。

    ![Create PR ボタンの右側にある Toggle review panel ボタンを矢印で示した GitHub Copilot app の上部ツールバー](../../../_images/app-2-review-panel.png)

2. ゲーム詳細の表示に使われる中心的な file `GameCard.astro` にコードが追加されたことを確認します。評価があれば表示し、`starRating` が `null` の場合は "No rating yet" にする、次のような小さなブロックです。

   ```astro
   {game.starRating !== null ? (
       <span class="text-xs font-medium px-2.5 py-0.5 rounded bg-amber-900/60 text-amber-300" data-testid="game-rating">
           ★ {game.starRating} / 5
       </span>
   ) : (
       <span class="text-xs font-medium text-slate-500" data-testid="game-rating-empty">
           No rating yet
       </span>
   )}
   ```

> [!NOTE]
> ほかの生成 AI tool と同様に、Copilot の動作は確率的です。実際のコードは上記と異なる場合がありますが、内容は比較的似ています。

## 変更を確認する

browser を開く前に、agent が実行した自動チェックの結果をレビューします。数値の `starRating` と、`null` の場合の代替表示が test されていることを確認します。前提条件が不足していたり、check が省略されていたりする場合は成功ではありません。インストールの要求は内容を確認してから承認します。

コードを読むだけでなく、Copilot に Web サイトを起動させ、更新された UI を確認しましょう。アプリを起動し、browser canvas で開くよう依頼します。

> [!TIP]
> canvas は Copilot app 内で使えるインタラクティブな widget です。後のレッスンではカスタム canvas を確認して作成しますが、ここでは組み込みの browser canvas を使います。

1. 次の prompt を使い、アプリを起動して browser canvas で開くよう Copilot に依頼します。

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. しばらくするとアプリが起動し、Copilot app 内に browser window が開きます。
3. 評価済みのゲームカードに5点満点の値が表示されることを確認します。
4. 確認が終わったら、次の prompt でこの session の開発サーバーを停止するよう Copilot に依頼します。

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## 最初の pull request を作成してマージする

機能を作成できました。次は、新しいコードを codebase にマージするための pull request (PR) を作成します。

1. 右上隅にある **Create PR** を選択します。
2. 求められた場合は **Sign in with your browser** を選択し、画面の案内に従って認証します。
3. Copilot から PR 作成前に関連する Issue が必要だと説明された場合は、その手順に従うよう確認します。
4. Copilot が PR を作成します。
5. chat のすぐ上にある **PR** bubble を選択し、review pane で PR を開きます。ここで必要に応じてレビューできます。
6. 準備ができたら **Ready to merge** を選択します。
7. 新しい dialog で **Merge pull request** を選択して PR をマージします。

## まとめと次のステップ

GitHub Copilot app で最初の変更をリリースしました。具体的には、次のことを行いました。

- agent session を開始し、session の構成を学びました。
- 小さく対象を絞った変更をゲームカードに加えるよう agent に依頼しました。
- workspace の diff view で変更をレビューしました。
- アプリをローカルで実行し、browser で星評価を確認しました。
- PR 1 を作成し、check をレビューして、明示的にマージしました。

次は[フィルター機能の Issue から開始し、Plan mode と Autopilot mode を使って][next-lesson]、より大きな機能を構築します。

## リソース

- [GitHub Copilot app で agent session を使う][agent-sessions]
- [GitHub Copilot app について][about-copilot-app]
- [GitHub Copilot app で Issue と pull request を管理する][managing-issues-prs]

[prior-lesson]: ../1-install-copilot-app/#github-copilot-app-をインストールして構成する
[next-lesson]: ../3-agent-modes/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
