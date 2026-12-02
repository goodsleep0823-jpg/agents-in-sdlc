---
title: "演習 3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilot の[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフローの特定タスクや分野に合わせて、専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` にある Markdown ファイルでエージェントを定義し、対象を絞った指示、ベストプラクティス、コーディングパターン、専門分野の知識を与えます。たとえば [WCAG][wcag] 準拠を確認するアクセシビリティエージェント、安全なコーディングを実践するセキュリティエージェント、一貫したテストパターンを適用するテストエージェントなどです。

カスタムエージェントは、プロジェクト内の `.github/agents` またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、`name` と `description` を含む YAML frontmatter と、エージェントの動作、専門知識、指示を記載する Markdown プロンプトが必要です。

### カスタムエージェントと agent skills の比較

カスタムエージェントと [agent skills][agent-skills-concept] には重なる部分があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。わかりやすく区別するなら、**カスタムエージェントは作業者、skill はツール**です。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一部として skill や他のエージェントを調整できます。このラボのアクセシビリティエージェントは、アクセシビリティガイドラインに沿ってサイトをレビューし、更新します。その作業の一環として、pull request ワークフローやテスト実行用の skill を使うこともできます。

> [!NOTE]
> カスタムエージェントの作成に唯一の正解はありません。AI のほかの使い方と同様に、環境やシナリオに合わせてテストと調整を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、次のことを行います。

- 既存のアクセシビリティカスタムエージェントを確認します。
- カスタムエージェントに issue を割り当てます。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべてのユーザーがクラウドファンディングプラットフォームを利用できるようにしたいと考えています。現在のダークテーマは、テキストと背景のコントラストが十分でないため読みづらいという意見が寄せられました。デザインチームは、ユーザーが切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要なため、専用エージェントに機能を実装してもらいます。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用のカスタムエージェントが用意されています。内容を確認し、Copilot をどのように導くか把握します。

1. Codespace に戻り、`.github/agents/accessibility.md` を開きます。
2. `name` と `description` を含む YAML frontmatter を確認します。

> [!CAUTION]
> カスタムエージェントには、`name` と `description` を含む frontmatter が必要です。

3. アクセシブルな Web サイトのコード生成に関する主要な責任、ベストプラクティス、HTML・CSS・JavaScript のコード例、よくある問題を確認します。

## issue を作成して割り当てる

次の手順でアクセシビリティ作業用の issue を作成します。

1. リポジトリに移動し、**Issues** タブを選択します。
2. **New issue**、**Blank issue** の順に選択します。
3. **Title** に `Add high contrast mode to website` と入力します。
4. **Description** に次を入力します。

   ```plaintext
   サイトにハイコントラストモードが必要です。ユーザーが切り替えられるトグルを設け、ブラウザーの local storage に設定を保存してください。
   ```

5. **Create** を選択して issue を作成します。
6. 右側の **Assign to Copilot** を選択し、利用可能なカスタムエージェントの一覧から **Accessibility agent** を選びます。

   ![カスタムエージェントの割り当て画面で Accessibility agent を選択する様子](../../../_images/ex5-select-custom-agent.png)

7. **Assign** を選択します。

Copilot はバックグラウンドで作業を始めます。

## まとめと次のステップ

[カスタムエージェント][custom-agents]は、特定のタスクや分野に特化した GitHub Copilot のアシスタントです。チームの専門知識や標準を再利用できる形でまとめられます。

この演習では、次のことを行いました。

- カスタムエージェントの定義方法を確認しました。
- エージェントにタスクを割り当てました。

Copilot がハイコントラストモードを実装している間に、[エージェントセッションを監視して指示する][next-lesson]方法を確認します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使うための準備][org-custom-agents]
- [Enterprise でカスタムエージェントを使うための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントを監視および管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
