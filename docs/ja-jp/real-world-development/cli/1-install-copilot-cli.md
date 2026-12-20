---
title: "レッスン 1 - GitHub Copilot CLI のインストール"
description: "Codespace に Copilot CLI をインストールして認証し、project と主要な command を確認して filter Issue を探します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

[GitHub Copilot CLI][about-copilot-cli] は、terminal で動作するエージェント型コーディングアシスタントです。codebase の調査、コード生成、command の実行、外部 tool との連携をすべて command line から行えます。task を任せたり、変更を依頼したりしながら、作業に集中できます。最初の手順として、tool をインストールしましょう。すでに使い慣れている tool で簡単にインストールできます。

このレッスンでは、次のことを行います。

- npm を使って GitHub Copilot CLI をインストールします。
- GitHub account で認証します。
- workshop repository を信頼し、簡単な会話を試します。
- 組み込みの GitHub MCP server で filter Issue を見つけます。

## シナリオ

チームは、増え続ける backlog に取り組むために AI agent を使い始めています。Copilot CLI は多くの開発者が日常的に使う terminal に agent の機能を追加します。このレッスンでは、インストールと認証を完了し、残りの workshop で使えるようにします。

## Copilot CLI をインストールする

Copilot CLI は [npm][install-cli]、WinGet、Homebrew からインストールできます。GitHub Codespaces には Node.js が事前にインストールされているため、npm を使います。

1. Codespace に戻り、terminal を開きます。
2. Node.js がインストールされ、必要な version を満たしていることを確認します。

   ```bash
   node --version
   ```

   version 24 以上が表示されるはずです。

3. Copilot CLI を global にインストールします。

   ```bash
   npm install -g @github/copilot
   ```

4. インストールを確認します。

   ```bash
   copilot --version
   ```

   version number が表示されるはずです。

## GitHub で認証する

初回起動時に、Copilot CLI は GitHub account での認証を求めます。

1. Copilot CLI を起動します。

   ```bash
   copilot
   ```

2. 認証を求められた場合は、device code の手順に従って認証し、Copilot CLI を承認します。
3. Copilot CLI に次の prompt が表示されます。

   ```plaintext
   Copilot can read files in this folder and, with your permission, edit them or run code and shell commands. It will remember your permissions for the rest of this session.

   Do you trust the files in this folder?
   ```

4. path が Tailspin Toys repository であることを確認し、**Yes, and remember this folder for future sessions** を選択して信頼します。

> [!NOTE]
> Codespace では、GitHub session を通じて認証済みの場合があります。Copilot CLI が認証を求めずに起動した場合は、そのまま進めてください。

## 基本操作を確認する

通常の shell prompt では command が Codespace 内で直接実行されます。Copilot CLI を起動した後は、自然言語で agent に指示し、slash command で会話を操作します。

1. `/model` を入力します。矢印キーで **Auto** を選び、<kbd>Enter</kbd> を押して、もう一度 <kbd>Enter</kbd> を押して確定します。
2. `/help` を入力して、インストール済み version で使える command を確認し、<kbd>Esc</kbd> を押して help 画面を閉じます。
3. 次の質問をし、正常に動くことを確認します。

   ```plaintext
   What are the key files in this project?
   ```

4. 回答を読み、Copilot が回答前に repository を調査することを確認します。
5. `/mcp list` を入力し、組み込みの GitHub MCP server が利用できることを確認します。
6. Copilot に次の prompt を送り、filter Issue を探します。

   ```plaintext
   Using GitHub MCP, find the issue in this repository titled "Allow users to filter games by category and publisher." Give me its URL and a short summary. Don't change anything.
   ```

7. 表示された URL を開き、Issue を読みます。最初の変更を終えた後、この Issue に取り組みます。

> [!TIP]
> 通常の Copilot CLI session は、terminal で現在 checkout されている branch 上で作業します。自動的に worktree を作成するわけではありません。各変更の前に feature branch を作成します。

## Workshop 用の shortcut を使う

Copilot CLI は、許可済みの操作範囲外で tool を使う前に通常は確認を求めます。この workshop では `--yolo` を使って Codespace 内の承認 prompt を省略し、演習に集中します。

> [!CAUTION]
> `--yolo` を使うと、完全な自動権限 (`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`) が有効になります。Codespace や VM などの隔離された環境でのみ使用し、日常の開発で既定値として alias に設定しないでください。詳細は [tool の使用を許可または禁止する][allow-all-warning]を参照してください。

この workshop では `--enable-all-github-mcp-tools` を使うと、後のレッスンで Issue と pull request に使用する GitHub MCP の読み書き tool が有効になります。Codespace はローカル computer へのアクセスを制限しますが、認証された GitHub resource は実際のものです。公開やマージの前に変更をレビューしてください。

1. `/exit` で Copilot CLI を終了します。
2. repository root から次の command で再起動します。

   ```bash
   copilot --yolo --enable-all-github-mcp-tools
   ```

3. project について簡単な質問をして会話が動くことを確認し、`/exit` で終了します。

Copilot は会話を自動的に保存します。後で instruction を変更したり agent を追加したりしたら、`copilot --resume` を使って同じ feature の会話と branch に戻ります。

## まとめと次のステップ

おめでとうございます。このレッスンでは、次のことを行いました。

- npm を使って GitHub Copilot CLI をインストールしました。
- GitHub account で認証しました。
- workshop repository を信頼し、簡単な会話を試しました。
- 組み込みの GitHub MCP server から filter Issue を見つけました。

次は[最初の小さな変更を始め][next-lesson]、Copilot CLI を使ってゲームカードに星評価を表示します。

## リソース

- [GitHub Copilot CLI のインストール][install-cli]
- [GitHub Copilot CLI について][about-copilot-cli]
- [Copilot CLI command reference][cli-reference]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-add-star-rating/
[install-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[allow-all-warning]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli#allowing-and-denying-tool-use
