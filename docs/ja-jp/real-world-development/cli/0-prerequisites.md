---
title: "レッスン 0 - 前提条件"
description: "Tailspin Toys の自分用コピーを作成し、Copilot CLI ワークショップ用の GitHub Codespace を準備します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI のレッスンを始める前に、必要なものを準備します。Tailspin Toys repository の自分用コピーを作成し、[Codespace][codespaces] を起動します。次のレッスンで、統合 terminal から Copilot CLI をインストールして実行します。

このレッスンでは、次のことを行います。

- template から Tailspin Toys project の自分用コピーを作成します。
- Codespace を作成し、project の準備ができていることを確認します。

## Lab 用 repository をセットアップする

Tailspin Toys project の自分用コピーを使います。[template repository][tailspin-template] から作成してください。新しい repository には lab に必要なすべての file が含まれます。

1. 新しい browser window で [Tailspin Toys template][tailspin-template] に移動します。
2. **Use this template** を選択し、次に **Create a new repository** を選んで自分用の copy を作成します。
3. GitHub または Microsoft が主催するイベントでワークショップに参加している場合は、メンターの案内に従ってください。それ以外の場合は、GitHub Copilot を利用できる organization に新しい repository を作成します。
4. 作成した repository の path (`organization-or-user-name/repository-name`) を控えてください。ワークショップ中に使います。

> [!NOTE]
> template から repository を作成すると、GitHub Issue の backlog が自動的に作成されます。ワークショップではこの Issue に取り組みます。自分で Issue を作成する必要はありません。

ワークショップ用 template の新しい copy を使ってください。repository instruction、アプリケーション code、test、`quality-checks` skill、ワークショップで利用する backlog が含まれています。古い copy を使う場合は、必要な file が揃っていることを進行役に確認してください。

## Codespace を作成する

次に、Codespace を使ってワークショップを進めます。

[GitHub Codespaces][codespaces] は、browser からコードを書き、実行し、debug できる cloud-based の開発環境です。複数のプログラミング言語、extension、tool に対応する高機能な editor を使えます。

1. 作成した repository に移動します。
2. **Code** を選択します。
3. **Codespaces** tab を選択し、**Create codespace on main** を選びます。
4. Codespace のセットアップが完了するまで待ちます。template が project の依存関係、Playwright Chromium、ローカル database をインストールします。
5. **Do you trust the authors of the files in this folder?** と尋ねられた場合は、**Trust Folder & Continue** を選択します。
6. repository root の terminal を開き、アプリケーションを起動します。

   ```bash
   npm run dev
   ```

7. Codespaces で port `4321` が利用可能になったら **Open in Browser** を選択し、Tailspin Toys site が読み込まれることを確認します。
8. terminal に戻り、<kbd>Ctrl</kbd>+<kbd>C</kbd> を押して開発 server を停止します。

## まとめと次のステップ

セットアップが完了しました。このレッスンでは、次のことを行いました。

- template から Tailspin Toys project の自分用コピーを作成しました。
- Codespace を作成し、project の準備ができていることを確認しました。

次は Codespace に [GitHub Copilot CLI をインストール][next-lesson]し、GitHub account で認証します。

## リソース

- [GitHub Codespaces の概要][codespaces]
- [template から repository を作成する][template-repository]
- [Codespaces を使い始める][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-install-copilot-cli/
[codespaces]: https://github.com/features/codespaces
