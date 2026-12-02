---
title: "演習 4 - エージェントを監視および管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここ数回の演習では、Copilot cloud agent にユーザー体験の改善や機能追加に関する3つのタスクを依頼しました。cloud agent は非同期で自律的に作業しますが、進行中のタスクを監視することも大切です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。[GitHub.com の agents ページ][agents-page]は、未解決の PR を持つすべてのエージェントタスクを確認するためのコントロールセンターです。実行内容を確認し、進行中のセッションに指示を追加することもできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 進行中のセッションに指示を追加して機能を依頼します。

## シナリオ

ハイコントラストモードの作成をエージェントに割り当てた後、チームはライトモードも追加したいと考えました。すでにサイトのスタイルと切り替え機能を変更中なので、ライトモードも含めるのが合理的です。エージェントに指示を追加し、ハイコントラストと一緒に実装してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。ドキュメントの更新、ゲーム変更用 API の生成、Web サイトへのハイコントラストモード追加などのタスクが表示されます。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。リポジトリのチェックアウト、環境の作成、MCP サーバーのセットアップ、タスクを完了するためのさまざまな手順が含まれる場合があります。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や実行方法によって異なります。

4. 右側に表示される PR ペインで、PR と変更されたファイルを確認します。

## cloud agent に指示を追加する

実行中のタスクを確認したので、ハイコントラストモードの作業中にライトモードも追加するよう Copilot に依頼します。

1. ハイコントラストモードの作業を示すセッションを選択します。タイトルは Copilot が付けた名前や作業状況によって異なります。

   ![Mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まるまで数分待ちます。次のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   ハイコントラストモードに加えて、ライトモードも追加してください。ユーザーが表示モードを選べるように、ライトモード用の切り替えも設けてください。
   ```

   ![Copilot が作業中のセッションに指示を追加するダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを確認し、作業に追加したことを確認します。

## Copilot に作業を任せる

更新したタスクに対して Copilot が作業を続けます。メッセージを送信した時点で進行中だった手順を終えると、新しい依頼をワークフローに組み込みます。

作業には数分かかります。その間、これまでに学習した内容を振り返ることができます。

## まとめと次のステップ

Copilot agents ページを使って、cloud agent のタスクを監視し、指示を追加しました。進行中と完了済みのタスクを追跡し、実行中の作業をレビューして、セッションの内容を調整できます。

この演習では、次のことを行いました。

- agents ページから cloud agent のタスクを監視しました。
- 進行中のセッションに新機能を依頼しました。

次は、Copilot が作成した PR を[反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
