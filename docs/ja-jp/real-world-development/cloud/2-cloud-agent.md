---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩まされていない組織は、ほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能などがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が終わると、人間の開発者がレビューできるドラフト PR を作成します。これにより、面倒な作業を任せ、開発者はより大きな課題に集中できます。

Copilot cloud agent では、次のことを確認します。

- コード生成環境をカスタマイズする。
- 操作を安全に行う。
- 範囲を明確に定めた issue の重要性を理解する。
- issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には解消したい技術的負債があります。最初のサイトを作った担当者は十分なドキュメントを残していません。まず、アプリケーションのエクスポート関数すべてに TSDoc の doc comment を追加します。

さらにデザインチームは、ゲームの発見を改善したいと考えています。各ゲームの詳細ページに、同じカテゴリに属する他のゲームを表示し、利用者が閲覧を続けられるようにします。完成度の高い実装ではなく、UX の受け入れテストに使えるものを求めています。この作業は現在ブロックされていますが、優先度の高い別の issue があります。

このように優先度が下がりやすい作業は、Copilot cloud agent に適しています。非同期で作業させている間に別の作業を進め、後から結果をレビューできます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば [GitHub issue を Copilot に割り当て][assign-issue]ます。割り当てると Copilot は進捗を追跡するドラフト PR を作り、環境をセットアップしてタスクを開始します。作業中または完了後にセッションを確認できます。提案された解決策のレビュー準備ができると、PR で通知されます。

## 範囲を明確にした指示の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。単純に見える操作にも複雑な側面があります。[Copilot cloud agent に依頼するタスクの範囲][cloud-agent-best-practices]を明確に定めてください。AI ペアプログラマーとして、段階を踏み、学び、試し、必要に応じて調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示が Copilot を導く方法を確認しました。まだ `.github/copilot-instructions.md` を見ていない場合は、cloud agent に作業を依頼する前に、リポジトリに用意された指示ファイルを読み取り専用で確認してください。

- `.github/copilot-instructions.md` — **Code standards** を確認し、TypeScript の規約と TSDoc doc comment の要件に注目します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` frontmatter によって、`**/*.test.ts` に一致するファイルに指示が適用されることを確認します。

次のセクションで **Code lacks documentation** issue を cloud agent に割り当てると、TSDoc doc comment、TypeScript の規約、コメントヘッダーに指示ファイルが反映されます。後の演習で PR をレビューするときに確認します。

## Copilot cloud agent の開発環境を準備する

コードの作成では、通常、適切な状態を保つために環境の準備とセットアップスクリプトが必要です。Copilot にタスクを割り当てるときも同様です。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[セットアップワークフロー][setup-workflow]で、必要な開発ツールと依存関係を用意できます。このラボ用にはあらかじめ設定されています。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、E2E テスト用ブラウザー、マイグレーションとシードを適用した SQLite データベースを用意します。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して最低限の権限を設定します。Copilot は操作用の独自トークンを受け取ります。
    permissions:
      # セットアップ手順でリポジトリを clone する場合は contents: read が必要です。clone しない場合は、手順の完了後に Copilot が自動的に clone します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ: Node.js（アプリは Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用にローカル SQLite データベースをマイグレーションしてシードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローに似ていますが、主な点は次のとおりです。

- `copilot-setup-steps` というジョブが1つあります。このジョブは Copilot が PR 作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーにより、リポジトリの **Actions** タブから手動で実行できます。Copilot が作業を開始するのを待たずに、ワークフローをテストできます。

## ドキュメントを追加する issue を作る

多くのプロジェクトで、ドキュメントの情報は古くなるか、最初から不足しています。この種の技術的負債は放置されやすく、開発速度や保守性を損ね、新しい開発者の参加も難しくします。Copilot cloud agent は、バックグラウンドでドキュメントを作成するのに適しています。後の演習で結果を確認します。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択し、**New issue**、**Blank issue** の順に選択します。
3. **Title** に `Code lacks documentation` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   組織では、役立つ場合に関数やメソッドへ TSDoc doc comment を含めることが求められています。しかし、最近の更新はこの標準に従っていません。動作を明確にする既存コードに doc comment を追加してください。
   ```

5. **Create** を選択して issue を作成します。
6. 右側にある **Assign to Copilot** を選択し、割り当てダイアログで **Assign** を選択します。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

7. **Pull Requests** タブを選択し、Copilot が作成した PR（タイトルは `[WIP]: Code lacks documentation` のようなもの）を開きます。表示されない場合は、少し待ってからブラウザーを更新します。
8. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> todo リストが PR に表示されるまで数分かかる場合があります。Copilot は環境を作成し（先ほどのワークフローを実行）、プロジェクトを分析して、作業方法を検討しています。

9. todo リストと実行予定のタスクを確認します。
10. PR のタイムラインを下にスクロールし、Copilot が issue の作業を開始したことを確認します。
11. **View session** を選択します。

   ![Copilot セッションビュー](../../../_images/ex4-view-session.png)

12. セッションをスクロールし、Copilot がコードを調査して計画を考え、コードを作成する様子を確認します。更新された表示が見つからない場合は、ブラウザーを更新します。

この作業には数分かかることがあります。Copilot cloud agent の利点は非同期に作業を任せられることです。別の作業に取り組みながら、もう1つのタスクも割り当ててみましょう。

## ゲーム詳細ページに関連ゲームを追加する

Copilot cloud agent に作業を分けて任せれば、自分は別のタスクに集中できます。デザインチーム向けに関連ゲームを表示する作業を Copilot cloud agent に割り当てます。

1. github.com のリポジトリに戻り、**Issues**、**New issue**、**Blank issue** の順に選択します。
2. **Title** に `Show related games on the game details page` と入力します。
3. **Description** に次を入力します。

   ```markdown
   各ゲームの詳細ページに関連ゲームを表示し、利用者がほかのゲームを見つけられるようにします。デザインチームは UX を確認し、受け入れテストを行いたいと考えています。要件は次のとおりです。

   - 指定したゲームを除き、同じカテゴリに属する他のゲームを返すデータアクセスヘルパーを `src/lib/` に追加する
   - ヘルパーを使う「Related games」セクションをゲーム詳細ページに表示する
   - 関連ゲームがない場合に対応する
   - 新しいヘルパーの単体テストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
   ```

4. **Create** を選択し、issue を作成します。
5. 右側の **Assign to Copilot** を選択し、ダイアログで **Assign** を選びます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

issue の最初のコメントに 👀 が表示されると、Copilot が作業を始めたことを示します。

![issue で作業中であることを示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilot cloud agent が2つ目の依頼に取り組んでいます。SWE と同様に動作するため、完了後にレビューすればよく、常に監視する必要はありません。ここでカスタムエージェントの作成と使用に進みます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] に issue を割り当て、非同期で作業してもらいました。cloud agent は技術的負債の解消、新機能の作成、フレームワーク間のコード移行などに使えます。

この演習では、次のことを行いました。

- コード生成環境をカスタマイズしました。
- 操作を安全に行う方法を確認しました。
- 範囲を明確に定めた issue の重要性を学びました。
- Copilot に issue を割り当てました。

cloud agent がバックグラウンドで作業する間、カスタムエージェントを作成して使います。[Copilot cloud agent は MCP サーバー][cloud-agent-mcp]とカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
