---
title: "演習 1 - Custom instructions (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。主な方法の 1 つが [instruction file][instruction-files] です。コード生成の指針を Copilot に伝えます。

この演習では、次のことを行います。

- repository の custom instruction とパス単位の instruction file を使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- *現在の* instruction を使って、フィルタリング機能の最初のデータ部分 (publishers helper) を生成します。
- `.github/copilot-instructions.md` に repository 全体に適用する標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認します。
- instruction の更新とフィルタリングの最初の部分を `main` に commit し、次の演習で Copilot が更新済みのガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot は非決定的に動作します。この演習の目的は、instruction を更新した後の動作の*傾向*を確認することであり、出力を 1 文字ずつ一致させることではありません。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには必ず unit test が必要です。
- UI はダーク モードにし、現代的な印象にする必要があります。
- コード内のドキュメントは TSDoc の doc comment として記述します。
- 各ファイルの先頭には、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使うと、Copilot がこれらのプラクティスに沿ってタスクを実行するための情報を提供できます。

### Custom instructions

Custom instruction を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件を理解させられます。関連性の高い提案やコード スニペットを得るために、コーディング規約、ライブラリ、追加したいコメントの種類などを指定できます。repository 全体に適用する instruction も、特定のファイル種別に適用するタスク単位の instruction も作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、この repository に対する**すべての**リクエストで Copilot に送られる単一の instruction file です。技術スタック、開発中のものの概要、ベスト プラクティス、その他の共通ガイダンスなど、ほとんどの chat や CLI リクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component の作成、unit test の追加などに関するガイドラインを記述できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository レベルの instruction と、`applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は [ほかの標準形式を使った instruction file][custom-instructions-support] もサポートしており、AGENTS.md や CLAUDE.md file も利用できます。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的な方法を示しています。要点は次のとおりです。

- `copilot-instructions.md` には、開発中のもの、プロジェクト構造、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` file は、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスク向けの指示に使います。
- 自然な言葉で、分かりやすく書きます。コードのよい例と、避けるべき例を示します。

instruction file の作り方に唯一の正解がないのと同じように、AI の使い方にも唯一の正解はありません。試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した instruction file のセットを用意しましょう。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの file があります。
>
> Copilot に instruction file を生成してもらうこともできます。surface ごとに方法は異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。詳しくは、利用中の surface のレッスンで必要に応じて説明します。
>
> template や出発点を探していますか。[awesome-copilot][awesome-copilot] repository には、instruction file、custom agent、その他のリソースが集まっています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトの custom instruction file を確認する

repository に含まれる instruction file を読みましょう。中核となる `copilot-instructions.md` と、タスク別の `*.instructions.md` file があります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` folder を開いて確認します。Astro file、Drizzle データ レイヤー、test などの instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` field は、instruction を適用するファイルを指定する glob です。repository root からの相対パスで、たとえば `**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトで unit test を作成するときの指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで確認します。`unit-tests.instructions.md` などのほかの instruction file や、プロジェクト内の既存 file へのリンクがあります。大きな instruction を小さく再利用しやすい file に分け、コード生成時に Copilot が参考にできる例を示せます。ここに記載された path は repository root ではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment と file comment header のルールを追加します。

## 変更用の branch を作成する

ここではベスト プラクティスに従い、変更用の branch を作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しい branch を作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## Instruction を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat panel を開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なるため、必要な箇所で説明します。

Custom instruction の影響を確認するため、まず現在の instruction file を使ってプロンプトを送ります。その後、instruction を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いた editor tab をすべて閉じ、Copilot に必要なコンテキストだけが渡るようにします。
2. `src/lib/publishers.ts` を開き、helper の作成場所を Copilot に示します。
3. Chat view の agent dropdown で **Agent** を選択し、Copilot が file を変更できるようにします。

   ![Chat view の agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送ります。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。helper file とその test など、複数の file が変更される場合があります。
6. 提案された helper が型付き関数として作成され、最初の引数に `db` client を受け取り、型付き publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案コードに TSDoc doc comment と file-level comment header が**含まれていない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくても doc comment を追加する場合があります。その場合も問題ありません。重要なのは、instruction を更新した後に動作の一貫性が高まることです。

## Repository 全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。repository のコーディング標準を記載し、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。既存のコーディング標準にはコード内ドキュメントのルールがありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準の直下に、次の Markdown 行を追加し、file comment header と TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file は repository レベル (`.github/copilot-instructions.md`) に置いて全体的なガイダンスに使うことも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` file として作成することもできます。doc comment ルールのようなプロジェクト全体の標準には、repository レベルの file が適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot が適切な file に注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案された file の先頭に、次のような comment block が追加されたことを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc comment が含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を適用させ、次の演習で利用する実際のコードに反映できました。

## Instruction と変更を commit して branch を push する

instruction file も repository のほかの資産と同様に、source control で管理します。更新した instruction と helper の変更を commit して branch を push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. 次のコマンドを実行し、instruction と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. 次のコマンドで instruction と helper の変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に test などの関連変更が表示されている場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 次のコマンドで branch を repository に push します。

   ```bash
   git push -u origin custom-instructions
   ```

## プル リクエストを作成してマージする

branch を push したら、バックログのドキュメント標準に関する Issue と関連付けてプル リクエストを作成します。手動で行う方法もありますが、GitHub tool がすでに接続されているため、Copilot に依頼できます。Issue を検索し、Issue を解決する PR を作成してからマージするよう指示します。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、この演習が初めてです。project template では GitHub tool が workspace に接続済みのため、追加設定は不要です。Copilot が tool を初めて使うとき、VS Code で GitHub へのサインインを求められる場合があります。画面の案内に従って許可してください。この接続の仕組み (Model Context Protocol) は後の演習で学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat view を開き、agent picker で **Agent** が選択されていることを確認します。
3. instruction file の更新に関する Issue を探し、現在の branch から PR を作成して、instruction の更新と publishers helper の土台の両方を説明するよう Copilot に依頼します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を検索し PR を作成します。
5. Copilot が GitHub 操作の **Allow** を求めたら、command を確認し、適切であれば許可します。
6. PR の作成後、次のプロンプトで PR をマージし、ローカル branch を main に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot が GitHub 操作や shell command の **Allow** を求めたら、内容を確認して適切であれば許可します。

GitHub Copilot の支援でプル リクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の instruction を使ってコード生成 prompt を送り、Copilot の提案を確認しました。
- `.github/copilot-instructions.md` に repository 全体の標準を追加しました。
- 同じ prompt を再実行し、提案コードが新しい標準を取り入れる様子を確認しました。
- instruction の更新と helper の土台を `main` に commit し、次の演習で使えるようにしました。

次は [agent mode][next-lesson] で instruction を適用し、Copilot に codebase 全体の新機能を追加してもらいます。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をよりよく書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用 custom instruction][personal-instructions]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
