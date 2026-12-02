---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを使えるようにします。コンテキストを共有する方法はいくつかあります。コード生成の指針を伝える主な方法が[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスで対象を限定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- 現在の指示のもとでフィルター機能の最初のデータ部分（発行元ヘルパー）を生成します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認します。
- 指示の更新とフィルター機能の一部を `main` にコミットし、次の演習で更新後のガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した標準から外れる場合があります。Copilot の動作は確定的ではありません。この演習の目的は、指示の更新後に動作がどう変わるかを確認することであり、出力を一字一句同じにすることではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスのガイドラインがあります。

- データレイヤーには必ず単体テストを用意します。
- UI はダークモードで、現代的な印象にします。
- コードのドキュメントとして TSDoc の doc comment を追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿って作業できるようにします。

### カスタム指示

カスタム指示は、Copilot がコーディングスタイルや要件を理解するためのコンテキストを提供します。規約、ライブラリ、コメントの書き方などを指定でき、リポジトリ全体にも、特定の種類のファイルにも適用できます。

指示ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストで Copilot に送られるファイルです。技術スタック、開発中の内容、ベストプラクティス、全体的なガイダンスなど、多くのリクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別に指示を適用します。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成などのタスクに利用できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格の指示ファイルにも対応しています。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルを作成する方法を網羅することは、この演習の範囲外です。サンプルプロジェクトでは、一般的な方法を紹介しています。

- `copilot-instructions.md` には、開発中の内容、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関係する情報を記載します。
- `*.instructions.md` ファイルには、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定タスク向けの指示を記載します。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

指示ファイルの作成に唯一の正解はありません。AI の使い方と同様に、試しながらプロジェクトに合う方法を見つけます。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意してください。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。画面によって操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。このワークショップでは、必要な場合に説明します。
>
> テンプレートや出発点を探すには、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルをエディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も確認してください。これらは Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示ファイルがあります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、リポジトリのルートからの glob を設定していることを確認します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトの単体テストに関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の指示ファイル（`unit-tests.instructions.md` など）や既存ファイルへのリンクを確認します。大きな指示を再利用できる小さなファイルに分け、例を参照させることができます。そこにあるパスはリポジトリのルートではなく、指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はまだありません。次の手順で TSDoc doc comment とファイルコメントヘッダーの規則を追加します。

## 変更用ブランチを作成する

ベストプラクティスに従って、変更用ブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の手順を始める前に、Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム指示の効果を確認するため、まず現在の指示を使ってプロンプトを送信します。後で指示を更新し、同じプロンプトを再送信して違いを見ます。

1. Copilot が必要なコンテキストだけを使えるよう、前の演習で開いたエディタータブを閉じます。
2. ヘルパーの配置場所として `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェントドロップダウンから **Agent** を選び、Copilot がファイルを編集できるようにします。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新し、すべてのパブリッシャーについて名前と ID の一覧を返すデータアクセスヘルパーを追加してください。ファイルに変更を適用してください。
   ```

5. Copilot がプロジェクトを調べ、ヘルパーファイルとテストなどにコードを適用します。
6. 提案されたヘルパーが、データレイヤーの規約を定めた `.github/instructions/drizzle.instructions.md` に従い、最初の引数に `db` クライアントを受け取る型付き関数であることを確認します。
7. 生成されたコードには、TSDoc doc comment とファイルコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot の動作は確率的なため、指示がなくても doc comment が追加される場合があります。その場合も問題ありません。指示を更新した後の一貫性の向上が、この演習の目的です。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供します。コードの提案を改善するために、リポジトリのコーディング標準を追加します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。現在の標準に、コード内ドキュメントの規則がまだないことを確認します。
3. 既存の標準の直下に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルは、リポジトリレベル（`.github/copilot-instructions.md`）で全体的なガイダンスを提供するか、言語やファイル種別、タスク別の `*.instructions.md` として作成できます。ここで追加した doc comment の規則のような、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をリセットします。
2. `src/lib/publishers.ts` を選択し、Copilot の対象ファイルにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   src/lib/publishers.ts を作成または更新し、すべてのパブリッシャーについて名前と ID の一覧を返すデータアクセスヘルパーを追加してください。ファイルに変更を適用してください。
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Tailspin Toys クラウドファンディングプラットフォーム用のパブリッシャーデータアクセスヘルパーです。
    * データベースからパブリッシャー情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * すべてのパブリッシャーの ID と名前の一覧を返します。
    *
    * @param db - Drizzle データベースクライアント。
    * @returns パブリッシャーオブジェクトの配列に解決する Promise。
    */
   ```

Copilot に新しいプロジェクト標準を適用し、次の演習で使うコードに反映させました。

## 指示と変更をコミットしてブランチをプッシュする

指示ファイルも、ほかの資産と同じようにソース管理します。指示の更新とヘルパーコードをリポジトリにコミットしてプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
2. `git status` を実行し、指示とヘルパーの変更があることを確認します。
3. 指示の更新とヘルパーの土台として Copilot が変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなど追加の変更があれば、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準に関する issue を結び付けた pull request を作成します。GitHub ツールはすでにプロジェクトに接続されているので、Copilot に issue を探し、PR を作成して、マージを依頼します。

> [!NOTE]
> Copilot に GitHub 上の操作を依頼するのは、これが最初です。テンプレートには GitHub ツールがあらかじめ設定されています。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められることがあります。案内に従って許可してください。後の演習では、この接続の仕組み（Model Context Protocol）を学びます。

1. Codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押して Copilot Chat ビューを開き、エージェントピッカーで **Agent** が選択されていることを確認します。
3. 次のプロンプトで、指示ファイルの更新に関する issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。

   ```plaintext
   指示ファイルの更新に関連する issue を探してください。現在のブランチから新しい PR を作成し、その issue を解決することと、今後の絞り込み作業に向けた publishers helper の土台も追加したことを説明してください。
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub 操作の許可を求められたら、コマンドを確認して適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR のマージと `main` への切り替えを依頼します。

   ```plaintext
   PR を main にマージしてください。その後、ローカルで main に戻り、最新のコードを pull してください。
   ```

7. GitHub 操作やシェルコマンドの許可を求められた場合は、内容を確認して適切な場合に **Allow** を選択します。

GitHub Copilot の支援で PR を作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの指示ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の指示を使ってコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。
- 同じプロンプトを再送信し、生成コードが新しい標準に従うことを確認しました。
- 指示の更新とヘルパーの土台を `main` にコミットし、次の演習で利用できるようにしました。

次は、Copilot がコードベース全体に機能を追加する[agent mode][next-lesson]で、指示を活用します。

## リソース

- [GitHub Copilot のカスタマイズに関する指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルやその他のリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
