---
title: "演習 2 - Copilot agent mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリの簡単な更新でも、通常は複数のファイルを変更し、テストを実行する必要があります。開発者は必要なファイルを探し、変更を行い、テストを実行して、デバッグし、更新し忘れたファイルを見つけて修正する、という作業を繰り返します。

ここで役立つのが Copilot Agent Mode です。

Copilot Agent Mode は、IDE 内でより自律的に作業するよう設計されています。開発者と同様に、プロジェクト構成を調査し、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途です。Agent mode は IDE 内で動作し、すばやいフィードバックとやりとりを可能にします。Cloud agent はチームメンバーのように非同期で動作し、issue やプルリクエストを通じてやりとりします。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、複数ファイルを連携して変更する方法。
- GitHub Copilot Agent Mode が UI とデータレイヤーにまたがる機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習では発行元ヘルパーを追加しました。次は Copilot Agent Mode を使って、残りのデータレイヤー、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、現在の Web サイトの機能を確認します。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディングプラットフォームです。ゲームを一覧表示し、その詳細を表示できます。単一の Astro アプリで、ページはビルド時に静的 HTML としてレンダリングされます。ページは frontmatter 内で Drizzle ORM を使ってローカル SQLite データベースを直接参照します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセスヘルパーは `src/lib/` に置き、インタラクティブな機能は標準 DOM API を使う小さな Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを起動する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace から実行します。

1. Codespace に戻ります。前の演習から `main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 絞り込み機能用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドで Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くよう促すダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd>（Mac）または <kbd>Ctrl</kbd>（Windows/Linux）を押しながら Astro サーバーの `http://localhost:4321` を選択し、Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。Codespace で Web サーバーをホストするためのプライベートトンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主なページは次のとおりです。

- **ホームページ**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に、Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加します。テンプレートからプロジェクトを設定したときに、issue のバックログが自動的に作成されています。GitHub Copilot に一覧を表示してもらいましょう。

1. Chat ビューのエージェントドロップダウンから **Agent** を選択します。Agent は自律的に計画を立て、複数のファイルを変更し、ターミナルコマンドを実行してツールを使います。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデル一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> ワークショップの作成者が特定モデルを推奨しているわけではありません。ワークショップでは Claude Sonnet 4.5 を使用したため、手順に含めています。提案の一貫性を高めることが目的ですが、LLM は確率的に動作するため、結果が異なるのは通常のことです。

> [!NOTE]
> 確率的な動作により、Copilot が異なる MCP コマンドを使う場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトを Copilot に送信して、issue のバックログを確認します。

   ```plaintext
   GitHub リポジトリのバックログを表示してください。ユーザーに最も役立つ項目を優先して整理してください。
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーにとって有益だと考える順に issue を優先してくれたことに注目してください。

## 指示ファイルを確認する

コードの生成を始める前に、Copilot にコンテキストを与える指示ファイルを確認します。[ユーザーインターフェイス（UI）][ui-instructions]の指示ファイルには、Web サイトへの機能追加方法が記載されています。

1. Codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全体的なガイダンスを確認します。アーキテクチャの概要、コンポーネント設計、テスト容易性、アクセシビリティの原則、各ファイル種別（Astro、Tailwind CSS、Drizzle）の指示へのリンクが含まれています。

> [!TIP]
> 指示ファイルから、他の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所からの相対パスです。大きな指示を小さく再利用しやすい単位に分け、例を参照させることができます。

## 絞り込み機能を実装する

絞り込みを完成するには、少なくとも次の3種類の更新が必要です。

- データレイヤー（`src/lib/`）の絞り込みロジックを追加または調整します。
- 絞り込みの動作をテストするテストを追加または更新します。
- ゲーム一覧ページに絞り込み UI を追加します。

また、コードベースにマージする前に、テストを実行して成功させる必要があります。Copilot Agent Mode にこれらの作業を依頼します。

1. 現在の会話を続けるか、**New Chat** を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui** の順に選択して、指示ファイルを追加します。

   ![UI 指示ファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. 次のプロンプトで、バックログの関連 issue に基づく機能実装を依頼します。

   ```plaintext
   バックログの関連する GitHub issue の要件に基づいて、発行元とカテゴリで絞り込めるようにサイトを更新してください。前の演習で追加した publishers helper を維持して必要に応じて調整しながら、残りのデータレイヤー、UI、テストを完成してください。完了前にすべてのテストが成功することを確認してください。サーバーはすでに起動しているため、起動する必要はありません。
   ```

6. Copilot がプロジェクトを調査し、必要なファイルを見つけて、データレイヤー、UI、テストを変更し、テストを実行する様子を確認します。

   ![Copilot がプロジェクトを調査しているスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストなどを実行します。タスクの複雑さやコードベースによって数分かかることがあります。作業中、エディターに **Keep** と **Undo** が表示される場合があります。すべての変更に対する選択肢が作業後に表示されるため、途中で選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に停止したりテストが失敗したりすることがあります。Copilot は、エラーがないと判断するまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode のチャットセッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や他の AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新機能を試します。
11. 動作を確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

GitHub Copilot Agent Mode を使って Tailspin Toys に新機能を追加しました。この演習では、次のことを学びました。

- GitHub Copilot Agent Mode が UI とデータレイヤーにまたがる機能を実装できること。
- Copilot Agent Mode がプロジェクトを調査し、関連ファイルを特定して、変更を調整できること。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューすること。

次は、[Playwright MCP サーバーで機能をテスト][next-lesson]し、pull request を作成します。

### 追加の演習: ページネーションを実装する

ゲームの一覧が増えるとページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを実装するよう依頼します。次の点を検討してください。

- 指示ファイルなど、既存のベストプラクティスに従います。
- ページサイズをユーザーが選択できるようにするか、固定にするかを決めます。
- 希望どおりの実装に必要なガイダンスをプロンプトに含めます。
- Copilot に追加のコンテキストや変更を依頼しながら反復します。これは通常の作業の流れです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの違いと使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
