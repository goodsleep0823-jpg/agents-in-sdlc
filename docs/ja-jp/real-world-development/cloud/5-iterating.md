---
title: "演習 5 - GitHub Copilot の作業を反復して改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善や機能追加に関する複数の作業で GitHub Copilot を使いました。コードへのドキュメント追加、デザインチーム向けの関連ゲーム機能、ハイコントラストとライトモードを含むアクセシビリティ機能を依頼しました。コードの変更を確認し、必要なら Copilot にフィードバックを送って改善します。

### シナリオ

生成 AI を導入しても、ソフトウェア設計や DevOps の基本は変わりません。生成コードをレビューし、通常の DevOps プロセスに沿って作業します。チームメンバーがレビューできるようにする前に、Copilot が作成したドキュメント、関連ゲーム機能、アクセシビリティ機能を確認しましょう。

## GitHub Copilot cloud agent のセキュリティ

Copilot cloud agent は非同期かつ無人で作業するため、安全性を保つ仕組みが用意されています。

- Copilot はリポジトリへの読み取りアクセスを持ち、書き込みは作業に使用するブランチに限定されます。
- Cloud agent は GitHub Actions 内に一時的な独立環境を作成して実行されます。
- GitHub Actions ワークフローを実行するには、人間の承認が必要です。
- 既定では [外部リソースへのアクセス][agent-firewall]（MCP サーバーを含む）が制限されています。

## 生成されたドキュメントをレビューする

最初に、Copilot cloud agent がコードにドキュメントを追加した PR を、GitHub.com の通常の PR インターフェイスで確認します。

> [!NOTE]
> PR に GitHub Copilot がファイアウォールでブロックされたという警告が表示される場合があります。既定では Copilot の外部リソース（外部 MCP サーバーへのアクセスなど）が制限されているためで、これは想定された動作です。必要であれば、[Copilot cloud agent のファイアウォールを構成または無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択し、**Add missing documentation** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が付いています。完了するまで待ちます。数分かかることがあるので、休憩したり、これまでに学んだことを振り返ったりしてください。

3. **Files changed** タブを選び、変更を確認します。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

4. 追加された TSDoc doc comment やその他のドキュメントを確認します。具体的な変更内容は状況によって異なります。演習 2 で確認したカスタム指示に由来する TSDoc doc comment、TypeScript の規約、コメントヘッダーに注目してください。
5. 問題がなければ **Conversation** タブに戻り、下にスクロールします。
6. ワークフローの承認待ちを示す通知がある場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

7. PR の checks セクションにワークフローがキューに入ったことを確認します。単一の Astro アプリのプロジェクトチェックが成功するまで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

Copilot との PR 作業は一方通行ではありません。チームメンバーと同じように、PR やコード行のコメントで Copilot に言及できます。コメントを受け取ると、Copilot は対応するセッションを開始します。結果は確定的でないため、必ずしも同じプロンプトを使う必要はありません。次のような変更を依頼できます。

- 各コードファイルの先頭に、役割を説明するコメントヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc doc comment を追加する。
- Astro アプリの構造を説明する README を作成する。

1. 上記の案やほかのドキュメント改善案を使って、**@copilot** を指定したコメントを追加します。
2. **View Session** を選択し、Copilot が変更する様子を確認します。Copilot は更新用の新しいセッションを開始します。
3. **Back to pull request** を選択すると PR に戻れます。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot の作業が完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択し、更新をレビューします。必要に応じて、満足するまで改善を依頼します。問題がなければ PR をドラフトからレビュー可能な状態にし、`main` にマージできます。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する issue を解決するため、Copilot が作成した PR を確認します。

1. github.com のリポジトリに戻り、**Pull Requests** を選択します。
2. **Show related games on the game details page** などのタイトルの PR を開きます。
3. **Files changed** タブでコードを確認します。
4. 問題がなければ **Conversation** タブに戻り、下にスクロールします。ワークフローの承認待ちが表示されている場合は **Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

5. PR の checks セクションでワークフローの状態を確認します。単一の Astro アプリのチェックがすべて成功するまで、数分かかる場合があります。
6. **任意**: Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Copilot が作成したブランチ名（例: **copilot/fix-8**）に置き換えて、次のコマンドを実行します。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

必要に応じて Copilot cloud agent に追加の変更を依頼できます。たとえば表示する関連ゲームの数を調整する、指示の更新前に割り当てた作業にコメントヘッダーや TSDoc doc comment を追加する、といった変更です。**Conversation** タブにコメントを追加すると、Copilot が対応するセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティカスタムエージェントが実装した機能を確認します。この PR には、演習 3 で依頼したハイコントラストモードと、演習 4 で追加を依頼したライトモードが含まれます。

1. github.com のリポジトリに戻り、**Pull Requests** を選択します。
2. **Add high contrast mode to website** などのタイトルの PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、PR に **[WIP]** が付いています。作業が完了するまで待ちます。

3. **Files changed** タブで生成コードを確認します。特に、モード切り替え UI、ユーザー設定を保存する local storage、ハイコントラストとライトモードの CSS、ARIA ラベルやキーボード操作、モードを切り替える JavaScript/TypeScript に注目します。
4. **Conversation** タブに戻り、下にスクロールします。ワークフローの承認待ちが表示されている場合は、**Approve and run workflows** を選択します。

   ![ワークフローを承認して実行する](../../../_images/shared-approve-workflows.png)

5. PR の checks セクションでワークフローの状態を確認します。必要に応じて数分待ちます。
6. **任意**: Codespace で Copilot が作成したブランチに切り替えて、アクセシビリティ機能を手動でテストします。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   アプリを起動し、ハイコントラストとライトモードの切り替えが動作し、ページを再読み込みしても設定が保持されることを確認します。

アクセシビリティカスタムエージェントが、Copilot の実装をアクセシビリティのベストプラクティスに沿って導いたことがわかります。改善点があれば、ほかの PR と同様にコメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 委任を続ける

Cloud agent に実際のバックログ項目を任せ、自分は別の作業に集中できます。次の例を参考に、issue を登録して Copilot に割り当ててみてください。

- ゲーム詳細ページに支援者向けの関心フォームを作る。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。このレッスンでは、次のことを行いました。

- リポジトリに含まれるカスタム指示を確認し、cloud agent の出力への影響を確認しました。
- Copilot cloud agent に issue を割り当て、非同期の環境セットアップ、計画、実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成して使い、ハイコントラストとライトモードを追加しました。
- Copilot agents ページから、進行中のアクセシビリティセッションを監視して指示しました。
- Copilot cloud agent の PR をレビューして反復し、**@copilot** に更新を依頼して、ワークフローを承認しました。

## 振り返りと次のステップ

Cloud agent ハーネスを完了しました。ほかのハーネスでは、ここで学んだことを別の環境で試せます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE 内の Copilot Chat agent mode と MCP 統合を確認します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan、Autopilot、agent skills、QA カスタムエージェント、Playwright MCP、Agent Merge、任意の `/delegate` を使い、ターミナルからレビュー済みの変更を2つ届けます。

自分のリポジトリでは、次の案を試してください。

- リファクタリングやテストカバレッジの issue を cloud agent に割り当てます。
- 別の分野向けのカスタムエージェントを作成します。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定します。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot agents について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを構成する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
