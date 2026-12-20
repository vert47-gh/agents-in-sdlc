---
title: "演習 5: GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

## 作業をレビューする

このハーネスでは、ユーザー エクスペリエンスの改善や機能追加を目的に、GitHub Copilot といくつかのタスクに取り組みました。コードにドキュメントを追加し、デザイン チームが改善を検討できる関連ゲーム機能を実装し、高コントラストとライト モードの切り替えを含むアクセシビリティ機能を作成するよう依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックを伝えて改善しましょう。

### シナリオ

何度も説明したように、生成 AI を導入しても、ソフトウェア設計と DevOps の基本は変わりません。生成されたコードをレビューし、通常の DevOps プロセスに沿って進めます。まず、チーム内でレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能について GitHub Copilot が提案した内容を確認します。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期に、監督者なしでタスクを実行するため、安全性を保つためのセキュリティ上の制約があります。

- Copilot は repository への読み取りアクセスのみを持ち、書き込みできるのはコード用のブランチ**のみ**です。
- cloud agent は GitHub Actions 内で動作し、作業用の一時的な独立環境を作成します。
- GitHub Actions workflow の実行には、人間による承認が必要です。
- [既定では外部リソースへのアクセスを制限しています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP server も対象です。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が最初に作成した PR、つまりコードにドキュメントを追加するプル リクエスト (PR) を確認します。GitHub.com の標準的な PR 画面を使います。

> [!NOTE]
> PR に、GitHub Copilot が firewall にブロックされたという警告が表示される場合があります。Copilot は外部 MCP server への呼び出しなど、外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要であれば、[Copilot cloud agent の firewall を設定または無効化][agent-firewall]できます。

1. github.com で repository を開きます。
2. **Pull Requests** を選択して PR の一覧を表示します。
3. **Add missing documentation**、または同様のタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot が作業中の場合、PR のタイトルに **[WIP]** が付いています。その場合は Copilot の作業が完了するまで待ちます。数分かかることもあるため、休憩したり、これまでに学んだ内容を振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選び、変更をレビューします。

    ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しい TSDoc doc comment やその他のドキュメントを含む、更新されたコードを確認します。具体的な変更内容は状況によって異なります。

    変更を確認しながら、TSDoc doc comment、TypeScript 規約、file comment header を探します。これらは演習 2 の最初に確認した custom instruction file によるものです。

6. 更新をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の実行承認を待っていることを示す表示を確認します。
8. 承認待ちの workflow があれば **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションに workflow が登録されます。問題がなければ、単一の Astro app の project check が成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プル リクエストで Copilot と作業するのは、一方通行ではありません。チーム メンバーに依頼するのと同じように、PR やコード内のコメントで Copilot にメンションできます。Copilot はコメントを確認し、対応するための新しい session を開始します。結果は非決定的なため、必ずこう依頼すべきという文面はありません。次のような変更を依頼できます。

- 各コード file の先頭に、file の役割を簡潔に説明する comment header を追加する。
- TypeScript と Astro file に TSDoc doc comment を追加する。
- Astro app の構造を説明する README を作成する。

1. コードベースに追加したいドキュメントについて、上記の例などを参考にして変更を依頼するコメントを追加し、通常のユーザーと同じように **@copilot** をメンションします。
2. **View Session** を選択し、Copilot が作業する様子を確認します。Copilot は変更用の新しい session を開始します。
3. **Back to pull request** を選択すると PR に戻れます。

    ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、PR に新しい commit が追加されています。
5. **Files changed** タブを選択して、変更をレビューします。

納得できるまで反復してかまいません。作業が完了したら、PR を draft から ready に変更し、main branch にマージできます。

![PR を ready に変更する](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対し、Copilot が作成した PR を確認しましょう。

1. GitHub.com で repository に戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page**、または同様のタイトルが付いた PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. workflow の実行承認を待っていることを示す表示を確認します。
7. 承認待ちの workflow があれば **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. PR の checks セクションに workflow が登録されます。問題がなければ、単一の Astro app の project check が成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこの branch に切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します (`<branch-name>` は Copilot が作成した branch 名に置き換えます。例: **copilot/fix-8**)。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot が関連ゲーム機能を作成しました。前と同じように、Copilot cloud agent に追加の変更を依頼できます。たとえば、表示する関連ゲームの数を調整したり、comment header と TSDoc doc comment を追加したりできます (この作業は custom instruction を更新する**前**に割り当てたことを思い出してください)。**Conversation** タブにコメントを追加すると、Copilot が確認して新しい session を開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ custom agent が実装した機能をレビューします。この PR には演習 3 で依頼した高コントラスト モードと、演習 4 の mission control で追加を依頼したライト モードの両方が含まれているはずです。

1. GitHub.com で repository を開きます。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website**、または同様のタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、PR のタイトルに **[WIP]** が付いています。作業が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認するときは、特に次の点に注目してください。
   - mode を切り替える toggle UI component
   - 利用者の設定を保存する local storage の使い方
   - 高コントラスト モードとライト モードに対応する CSS または styling の変更
   - アクセシビリティ属性 (ARIA label、keyboard navigation など)
   - mode 切り替えを管理する JavaScript/TypeScript code

6. 更新をレビューして問題がなければ **Conversation** タブに戻り、下にスクロールします。
7. workflow の実行承認を待っていることを示す表示を確認します。
8. 承認待ちの workflow があれば **Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. PR の checks セクションに workflow が登録されます。問題がなければ、単一の Astro app の project check が成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこの branch に切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、Copilot が作成した branch 名を `<branch-name>` に入れて、次のコマンドを実行します。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    次にアプリケーションを起動し、browser で高コントラストとライト モードの切り替えを試します。ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティ custom agent が、アクセシビリティのベスト プラクティスに従って Copilot の実装を導いたことが分かります。アクセシビリティ上の懸念や改善点があれば、以前の PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

cloud agent は、実際のバックログ項目を割り当てて別の作業に集中するときに役立ちます。習慣として身に付けるために、repository にさらにいくつか Issue を登録し、Copilot に割り当ててみてください。たとえば、次のような作業があります。

- ゲーム詳細ページに backer の関心フォームを作成する
- ゲーム一覧ページにページネーションを実装する
- データアクセス helper に入力検証とエラー処理を追加する

## まとめ

Cloud agent ハーネスを完了しました。各レッスンで次のことを行いました。

- 後で cloud agent の出力を確認できるよう、この repository に含まれる custom instruction file を確認しました。
- Issue を Copilot cloud agent に割り当て、環境の準備、計画、非同期の実行を確認しました。
- アクセシビリティ用の custom agent を作成して使い、高コントラストとライト モードの toggle を追加しました。
- Copilot agents page を mission control として使い、進行中のアクセシビリティ session を監視して調整しました。
- cloud agent のプル リクエストをレビューして反復し、`@copilot` に変更を依頼し、workflow の実行を承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。さらに学びたい場合は、ほかのハーネスで今回の内容を発展させられます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat agent mode と MCP integration を使います。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot mode、agent skill、QA custom agent、Playwright MCP、Agent Merge、cloud agent へ戻る任意の `/delegate` を使い、ターミナルからレビュー済みの変更を 2 つリリースします。

自分の repository でも、次のアイデアを試してみてください。

- リファクタリングや test coverage の Issue を cloud agent に割り当てる
- 別の分野の custom agent を作成する
- 異なる stack 用に `copilot-setup-steps.yml` を設定する

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent の setup workflow に関するベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent の firewall を設定する][agent-firewall]

---

| [← 前のレッスン: Agent の管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
