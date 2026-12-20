---
title: "演習 1 - Custom instructions (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにします。[instruction file][instruction-files] を使うと、何をしてほしいかだけでなく、どのように進めてほしいかも Copilot に伝えられます。

この演習では、次のことを行います。

- repository の custom instruction とパス単位の instruction file を使い、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` に repository 全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期に動作するため、リアルタイムで影響を並べて示すのは困難です。後の演習で cloud agent が作成したプル リクエストをレビューするときに、instruction file の影響を確認します。

## Instruction file

### シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには必ず unit test が必要です。
- UI はダーク モードにし、現代的な印象にする必要があります。
- コード内のドキュメントは TSDoc の doc comment として記述します。
- 各ファイルの先頭には、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使うと、Copilot がこれらのプラクティスに沿ってタスクを進めるための情報を提供できます。

### Custom instructions

Custom instruction を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件を理解させられます。関連性の高い提案やコード スニペットを得るために、コーディング規約、ライブラリ、追加したいコメントの種類などを指定できます。repository 全体に適用する instruction も、特定のファイル種別に適用するタスク単位の instruction も作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、この repository に対する**すべての**リクエストで Copilot に送られる単一の instruction file です。Copilot に送る多くの chat や CLI リクエストに関係する、プロジェクト レベルの情報を含めます。技術スタック、開発中のものの概要、ベスト プラクティス、その他の共通ガイダンスなどが該当します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別向けに作成できます。TypeScript や Astro などの言語、UI component の作成、unit test の追加などに関するガイドラインを記述できます。

> [!NOTE]
> IDE では、instruction file は Copilot Chat でのコード生成にのみ使われ、コード補完や next-edit suggestion には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時に repository レベルの instruction と `applyTo` frontmatter を持つ `*.instructions.md` file の両方を使います。
>
> Copilot は [ほかの標準形式を使った instruction file][custom-instructions-support] もサポートしており、AGENTS.md や CLAUDE.md file も利用できます。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成について詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトの例は、代表的な方法を示しています。要点は次のとおりです。

- `copilot-instructions.md` には、開発中のもの、プロジェクト構造、全体に適用するコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` file は、unit test、Astro component、データ レイヤーなどのファイル種別や、特定のタスク向けの具体的な指示に使います。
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

repository に含まれる instruction file を読みましょう。中核となる `copilot-instructions.md` と、タスク別の `*.instructions.md` file があります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** に関するガイダンスにも注目してください。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` folder を開いて確認します。Astro file、Drizzle データ レイヤー、test などの instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` field は、instruction を適用するファイルを指定する glob です。repository root からの相対パスで、たとえば `**/*.test.ts` に一致する TypeScript test file が対象です。
5. このプロジェクトで unit test を作成するときの指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾まで確認します。`unit-tests.instructions.md` などのほかの instruction file や、プロジェクト内の既存 file へのリンクがあります。大きな instruction を小さく再利用しやすい file に分け、コード生成時に Copilot が参考にできる例を示せます。ここに記載された path は repository root ではなく、instruction file からの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントはまだ必須ではありません。次の手順で、TSDoc doc comment と file comment header のルールを追加します。

## Repository 全体に適用する標準を追加する

ここで行う編集は 1 つです。コード内に TSDoc doc comment と file-level comment header を記述する、プロジェクト共通のルールを追加します。後の演習で cloud agent に Issue を割り当てると、このルールが適用されます。

編集する前に、作業ブランチを作成します。cloud agent は Issue の対象ブランチから instruction を読み込みますが、変更を整理して commit するためにブランチを使います。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。repository のコーディング標準を明記し、コード提案の質を高めましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを探します。27 行目付近にあります。プロジェクトのコーディング標準は記載されていますが、コード内ドキュメントのルールはありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準の直下に、次の Markdown 行を追加し、file comment header と TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、instruction file は repository レベル (`.github/copilot-instructions.md`) に置いて全体的なガイダンスに使うことも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` file として作成することもできます。doc comment ルールのようなプロジェクト全体の標準には、repository レベルの file が適しています。

## Instruction の変更を commit、push、merge する

cloud agent は Issue の対象ブランチにある instruction file を読み込みます。次の演習で Copilot に Issue を割り当てると、Copilot は `main` からブランチを作成します。cloud agent が新しい instruction を使えるように、変更を `main` に反映してください。

1. 変更を stage して commit します。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプル リクエストを作成し、merge します。次の演習で Issue を割り当てるとき、cloud agent はこれらの instruction を読み込みます。

> [!TIP]
> このワークショップでは `main` に直接作業してもかまいません。その場合、ブランチ作成を省略して `main` に直接 commit できます。ここでは、実際のプロジェクトで行う方法に近づけるためにブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` に repository 全体の標準を追加しました。残りのハーネスで cloud agent が生成するプル リクエストを確認すると、この標準が適用されたことが分かります。

次は、最初の Issue を [Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot の custom instruction file][instruction-files]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けの custom instruction をよりよく書く 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
