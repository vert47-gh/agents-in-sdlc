---
title: "レッスン 4 - custom instruction で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを進める必要があるなら、そのガイダンスを Copilot が利用できるようにします。[instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリング機能を実装したので、Copilot が参照した instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file がエージェントにどう渡されるかを確認します。
- コーディング標準が守られるよう、instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームと同じように、Tailspin Toys にも開発プラクティスに関するガイドラインと要件があります。たとえば、次のようなものです。

- コメントはコードの言い換えではなく、意図や自明でない判断を説明する必要があります。
- `db/` と `src/lib/` の export された関数では、`db` 引数を注入できる場合はその点も含め、目的、パラメーター、戻り値を TSDoc/JSDoc で説明します。
- 再利用可能な Astro component では `Props` の契約を文書化し、関連コードが変わったらコメントも最新の状態にします。
- 既存の書式設定と lint のガイダンスを維持します。

instruction file を使うと、Copilot がこれらのプラクティスに沿ってタスクを実行できるよう、必要な情報を提供できます。

## Instruction file

Custom instruction を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件を理解させられます。関連性の高い提案やコード スニペットを得るために、コーディング規約、ライブラリ、追加したいコメントの種類などを指定できます。リポジトリ全体に適用する instruction も、特定のファイル種別に適用するタスク単位の instruction も作成できます。

Instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、このリポジトリに対する**すべての**リクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスク向けのガイドラインを提供します。

> [!NOTE]
> そのほかの instruction 形式や対応状況は、環境によって異なります。形式に依存する前に、[custom instruction のサポート状況][custom-instructions-support]を確認してください。

## このプロジェクトの custom instruction file を確認する

starter project には instruction file が含まれています。変更を加える前に、現在の内容を確認しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどの instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドは、instruction を適用するファイルを決める glob を設定します。
6. `.github/instructions/drizzle.instructions.md` を開き、ほかの instruction file や既存のプロジェクト ファイルへのリンクを確認します。instruction を再利用可能な小さなファイルに分け、Copilot が参考にできる例を示せます。

## チームのガイダンスに合わせて instruction file を更新する

既存の instruction はよい出発点ですが、追加の標準が必要です。`copilot-instructions.md` を編集し、新しく生成される TypeScript に TSDoc コメントを追加するよう Copilot に伝えます。

1. `.github/copilot-instructions.md` で **Code formatting guidance** セクションを探します。35 行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instruction を読み込みます。instruction を保存したら、フィルタリングの会話を終了して再開します。これにより、機能のコンテキストを保ったまま、新しいガイダンスを読み込めます。

1. フィルタリングの会話をまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートから `game-filters-cli` ブランチをチェックアウトした状態で、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   選択を求められた場合はフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction file からコンテキストを読み込む方法を確認し、新しい標準を機能に適用しました。次のことを行いました。

- リポジトリの instruction とパス単位の instruction file がエージェントにどう渡されるかを確認しました。
- コーディング標準が守られるよう、instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、再利用可能な quality-checks skill を[カスタマイズして実行し][next-lesson]、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI の custom instruction を追加する][instruction-files]
- [custom instruction のサポート状況][custom-instructions-support]
- [custom instruction 作成のベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
