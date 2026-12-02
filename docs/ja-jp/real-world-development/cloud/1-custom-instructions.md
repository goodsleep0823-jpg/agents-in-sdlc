---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilot が知っておくべき背景情報がある場合は、そのコンテキストを使えるようにします。[指示ファイル][instruction-files]を使うと、何を実行するかだけでなく、どのように実行するかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスで対象を限定した指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認します。
- `.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここでは指示更新の前後で同じプロンプトを実行しません。Copilot cloud agent は GitHub issue を非同期で処理するため、影響をリアルタイムで並べて示すのが難しいためです。このハーネスの後半で cloud agent が生成した PR をレビューすると、指示ファイルの影響を確認できます。

## 指示ファイル

### シナリオ

Tailspin Toys には開発プラクティスに関するガイドラインがあります。

- データレイヤーには必ず単体テストを用意します。
- UI はダークモードで、現代的な印象にします。
- コードのドキュメントとして TSDoc の doc comment を追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントを追加します。

指示ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示は、Copilot がコーディングスタイルや要件を理解するためのコンテキストを提供します。規約、ライブラリ、コメントの書き方などを指定でき、リポジトリ全体にも、特定の種類のファイルにも適用できます。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストで Copilot に送られるファイルです。技術スタック、開発中の内容、ベストプラクティス、全体的なガイダンスなどを記載します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別に指示を適用します。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成などのタスクに利用できます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの規格の指示ファイルにも対応しています。

### 指示ファイルを管理するためのベストプラクティス

- `copilot-instructions.md` には、開発中の内容、プロジェクト構成、全体的なコーディング標準など、プロジェクト全体に関係する情報を記載します。
- `*.instructions.md` ファイルには、単体テスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定タスク向けの指示を記載します。
- 自然な言葉で、明確なガイダンスとコードの良い例・悪い例を示します。

指示ファイルの作成に唯一の正解はありません。試しながらプロジェクトに合う方法を見つけます。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な指示ファイルを用意してください。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] などのタスク向けファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。画面によって操作は異なります（たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`）。このワークショップでは必要な場合に説明します。
>
> テンプレートや出発点を探すには、指示ファイル、カスタムエージェントなどを集めた [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリに含まれる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルを GitHub Web UI または Codespace で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針も確認してください。これらは Copilot とのすべてのやりとりに適用されます。
3. `.github/instructions` フォルダーを確認します。Astro、Drizzle データレイヤー、テストなどの指示ファイルがあります。
4. `.github/instructions/unit-tests.instructions.md` を開き、`applyTo` frontmatter が `**/*.test.ts` に一致する TypeScript のテストファイルなどに指示を適用することを確認します。
5. このプロジェクトの単体テストに関する指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、`unit-tests.instructions.md` などの指示ファイルや既存ファイルへのリンクを確認します。指示を小さく再利用しやすい単位に分け、例を参照させることができます。パスは指示ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内ドキュメントの要件はまだありません。次の手順で TSDoc doc comment とファイルコメントヘッダーの規則を追加します。

## 新しいリポジトリ標準を追加する

この演習で編集するのは、cloud agent が後の演習で使うプロジェクト全体の標準です。まずブランチを作成します。cloud agent は issue の対象ブランチから指示を読み込みますが、変更をコミットするためにブランチを使います。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` を開き、コーディング標準を更新します。

1. **Code formatting requirements** セクション（27行目付近）を探します。現在、生成されたヘルパーに doc comment がなかった理由と同様に、コード内のドキュメントの規則がまだないことを確認します。
2. 既存の標準の直下に、次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. `copilot-instructions.md` を保存します。

> [!TIP]
> 指示ファイルは、リポジトリレベル（`.github/copilot-instructions.md`）で全体的なガイダンスを提供するか、言語やファイル種別、タスク別の `*.instructions.md` として作成できます。doc comment の規則のような、プロジェクト全体の標準にはリポジトリレベルのファイルが適しています。

## 指示の更新をコミット、プッシュ、マージする

cloud agent は issue の対象ブランチから指示ファイルを読み込みます。次の演習では issue を `main` を対象として Copilot に割り当てるため、cloud agent が指示を使えるよう、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` への PR を開き、マージします。

> [!TIP]
> ワークショップでは、`main` に直接作業してコミットしても構いません。ブランチを作る手順は、実際のプロジェクトと同じように進めるために用意しています。

## まとめと次のステップ

Copilot がこのプロジェクトの指示ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` に新しいリポジトリ全体の標準を追加しました。このハーネスの後半で、cloud agent が作成する PR に標準が反映されていることを確認します。

次は、[最初の issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに関する指示ファイル][instruction-files]
- [カスタム指示作成のベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルやその他のリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
