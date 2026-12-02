---
title: "レッスン 5 - 品質チェックの skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、絞り込み機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、必要な作業はあります。これまで、コードを手動で検証し、指示ファイルを使って規約に従わせました。テストや lint、継続的インテグレーション（CI）に含まれるほかの作業はどうでしょうか。

このようなタスクには、**agent skill** が適しています。skill は、こうした処理を正しく実行する方法を Copilot が理解するのに役立ちます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果の形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys は、単体テスト、lint、型チェックに `quality-checks` skill を使っています。チームは、結果を読みやすくするため、レポートを改善したいと考えています。

## 指示、スクリプト、リソース

Agent skill は、再利用できるタスクの指示、実行可能なスクリプト、補助リソースをまとめたものです。基本的には、skill 名のフォルダーと、その中の `SKILL.md` で構成されます。Markdown ファイルには、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すタイミングの指針が含まれます。skill のフォルダーには、呼び出されたときに agent が使うスクリプトやその他のリソースを入れることもできます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを使うため、`SKILL.md` だけで構成されています。

skill は、チームで共有して再利用できるリポジトリ資産としてプロジェクトの `.github/skills` に配置するか、ユーザーの skill フォルダー `~/.copilot/skills` に配置できます。

## skill を確認する

Tailspin Toys チームが単体テスト、lint、型チェックの実行用に作成した `quality-checks` skill を確認しましょう。

1. Codespace に戻り、Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。説明をもとに Copilot が skill を呼び出すタイミングを判断することに注目してください。
3. 指示を読み、テストと lint の手順をどのように案内しているか確認します。
4. skill にはまだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

skill は自然言語で依頼するか、Copilot CLI から直接呼び出せます。skill に3つのチェックを実行してもらいましょう。

1. Interactive モードで絞り込み機能の会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   単体テスト、lint、型チェックのために quality-checks skill を実行してください。
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

どの処理を実行し、成功したか、ツールが実際に何を報告したかがわかる、より良いレポートにしましょう。skill を更新して、その形式で報告するようにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. 次のセクションをファイルの末尾に追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更した skill を試します。Copilot CLI は、会話を再起動せずに編集済みの skill を再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前回とまったく同じプロンプトを使います。

   ```plaintext
   単体テスト、lint、型チェックのために quality-checks skill を実行してください。
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして実行しました。このレッスンでは、次のことを行いました。

- 単体テスト、lint、型チェックを実行する `quality-checks` skill を確認しました。
- 結果の形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更は、機能 PR で絞り込み機能と一緒にレビューされます。次は、[Playwright MCP サーバー][next-lesson]を使って Copilot がサイトを直接操作できるようにします。

## その他の skill の例

以下のコミュニティの例は参考資料です。追加の作業は必要ありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とバンドルされたエクスポートスクリプト: `drawio`][drawio-example]
- [ブラウザーテスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
