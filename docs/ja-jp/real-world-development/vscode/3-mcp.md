---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: Agent mode][previous-lesson] · [次のレッスン: カスタムエージェント →][next-lesson]

agent mode で絞り込み機能を作成しました。プルリクエストを開く前に、ブラウザーで実際に動作することを確認します。アプリを手動で操作する代わりに、**Playwright MCP サーバー**を接続し、Copilot に実際のブラウザーで機能を試してもらいます。その後、ブランチを公開して PR を作成します。

この演習では、次のことを行います。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学びます。
- Playwright MCP サーバーを workspace に追加します。
- ブラウザーで絞り込み機能を手動テストするよう Copilot に依頼します。
- ブランチを公開し、絞り込み作業の PR を開きます。

## Model Context Protocol (MCP) とは

agent mode は、エディターの外部にアクセスできるとさらに便利になります。Model Context Protocol (MCP) は、Copilot が外部ツールやサービスと通信するための標準的な方法です。

![agent mode の内部構造と、コンテキスト、LLM、MCP サーバーや VS Code 拡張機能が提供するツールとのやりとりを示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) を使うと、AI エージェントは外部ツールやサービスと通信できます。リソースを使って最新情報にアクセスしたり、ツールを使ってユーザーに代わって操作したりできます。

ツールやリソースは、AI エージェントと外部サービス（既存の API や npm パッケージなどのローカルツール）の間をつなぐ MCP サーバーを介して利用します。各 MCP サーバーは、それぞれ独自のツールとリソースを提供します。

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: GitHub リポジトリを管理する API を提供します。リポジトリの作成や更新、issue とプルリクエストの管理などができます。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: Playwright によるブラウザー自動化を提供します。Web ページの移動、フォームの入力、ボタンの選択などができます。

ほかにも多くの MCP サーバーがあります。GitHub は、エコシステム内の発見や貢献を促すために [MCP registry](https://github.com/mcp) をホストしています。

> [!CAUTION]
> セキュリティの観点から、MCP サーバーはプロジェクトのほかの依存関係と同様に扱ってください。利用前にソースコードを確認し、公開元を検証して、セキュリティへの影響を検討します。信頼できる MCP サーバーのみを使い、機密リソースや操作へのアクセスを許可するときは注意してください。

## MCP の構成を確認する

`.vscode/mcp.json` ファイルで、この VS Code workspace で利用できる MCP サーバーを設定します。

1. Codespace で `.vscode/mcp.json` を開きます。
2. すでに `github` サーバーが設定されていることを確認します。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

この `github` エントリはプロジェクトのテンプレートに含まれているため、前の演習で Copilot がバックログの issue を読めました。これは [remote GitHub MCP server][remote-github-mcp-server] を使います。ローカルにインストールする必要はなく、VS Code が HTTP で接続し、初回利用時に GitHub で認証します。

## Playwright MCP サーバーを追加する

[Playwright MCP server][playwright-mcp-server] を追加します。Copilot がブラウザーを操作できるようになり、機能をテストできます。

1. `.vscode/mcp.json` で `github` と並べて `playwright` エントリを追加し、次の構成にします。

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. ファイルを保存します。

リモートの `github` サーバーとは異なり、`playwright` はローカルサーバーです。VS Code は `npx @playwright/mcp@latest` を実行して起動します。`--headless` は画面を表示せずにブラウザーを実行するオプションです。デスクトップ環境のない Codespace ではこの設定が必要です。

> [!NOTE]
> Tailspin Toys では E2E テストに Playwright を使っているため、必要なブラウザーはすでにインストールされていることが多いです。Copilot がブラウザーの不足を報告した場合は、`npx playwright install chromium` を実行してから再試行します。

## サーバーを起動して信頼する

VS Code は必要に応じて MCP サーバーを起動します。Copilot が初めてそのツールを必要とするときにサーバーを起動し、信頼するか確認します。

1. `.vscode/mcp.json` の `playwright` エントリの上に表示される **Start** を選択し、設定が正しいことを確認します。
2. VS Code で信頼の確認を求められたら、構成を確認し、サーバーを信頼するよう選択します。

手動で起動する必要はありません。次の手順でツールが必要になったとき、VS Code がサーバーを起動して信頼を求めます。

## 絞り込み機能をテストする

[Playwright MCP server][playwright-mcp-server] は、Copilot が操作できる実際のブラウザーを提供します。エージェントがページを開き、移動し、フィルターを適用して結果を読み取り、観察内容をまとめます。会話を離れずに機能を確認できます。

内部的には、Playwright MCP サーバーはスクリーンショットではなくページの [アクセシビリティツリー][playwright-mcp-server]を使います。エージェントはボタン、リンク、リスト項目など、ラベル付きの構造化要素を使って考えます。これは支援技術と同じ要素を使うため、簡単な機能確認がアクセシビリティの簡易チェックにもなります。

サーバーを接続し、アプリを起動したら、次のプロンプトを Copilot に送信します。

```text
Playwright MCP サーバーを使って、実行中の http://localhost:4321 にブラウザーでアクセスし、新しいゲームの絞り込み機能を確認してください。

1. ゲームページに移動し、表示されているゲームの数を確認します。
2. カテゴリで絞り込み、そのカテゴリのゲームだけが表示されることを確認します。
3. フィルターを解除してから発行元で絞り込み、その発行元のゲームだけが表示されることを確認します。
4. カテゴリと発行元のフィルターを組み合わせ、両方の条件が結果に適用されることを確認します。

各手順で確認したことを報告し、期待どおりに動作しない点があれば指摘してください。
```

Copilot は Playwright MCP サーバーからブラウザーを起動して各手順を実行し、結果を報告します。issue の受け入れ条件に照らして報告を確認してください。問題がある場合は、追加の質問をするか、PR を開く前にコードを修正するよう依頼します。

> [!NOTE]
> このテストには、アプリが `http://localhost:4321` で実行されている必要があります。開発サーバーを停止した場合は、プロンプトを送る前に再起動します。Copilot が初めて Playwright MCP サーバーを使うとき、ブラウザーのダウンロードが必要な場合があります。ブラウザーがないと報告されたら、`npx playwright install chromium` を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを公開してプルリクエストを作成する

機能が動作することを確認したので、チームのレビュー用に PR を開きます。まず `filtering-vscode` ブランチを公開します。

1. Codespace の **Source Control** パネルに移動し、Copilot の変更を確認します。
2. **+** アイコンを選択して変更をステージします。
3. **Sparkle** ボタンでコミットメッセージを生成します。

   ![変更を表示する Source Control パネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish** を選択してブランチをリポジトリにプッシュします。

## プルリクエストを作成する

PR は GitHub.com や GitHub CLI から作成できますが、Copilot に作成を依頼します。関連する issue を探し、PR と関連付けられます。

1. Copilot Chat パネルに移動し、**New Chat** を選択します。
2. GitHub ツールを使えるよう、エージェントドロップダウンで **Agent** が選択されていることを確認します。
3. 次のプロンプトで PR の作成を依頼します。

   ```plaintext
   リポジトリでカテゴリと発行元による絞り込みに関する issue を見つけてください。現在のブランチから新しいプルリクエストを作成し、正しい issue と関連付けてください。
   ```

4. **Continue** を選択して、情報の収集や操作の実行を許可します。GitHub ツールの初回利用時に認証を求められた場合は、画面の案内に従います。
5. Copilot が issue を検索し、適切なものを見つけて PR を作成することを確認します。
6. Copilot が作成したリンクを選択して PR を確認します。まだマージしないでください。

## まとめと次のステップ

この演習では、次のことを行いました。

- Model Context Protocol (MCP) と MCP サーバーが Copilot にツールを追加する方法を学びました。
- Playwright MCP サーバーを workspace に追加しました。
- ブラウザーで機能を手動テストするために使いました。
- ブランチを公開し、絞り込み機能の PR を開きました。

MCP サーバーで機能をテストしましたが、Copilot を拡張する方法はほかにもあります。次は、アクセシビリティレビューなど、対象を絞ったタスクを効率化する[カスタムエージェント][next-lesson]を作成します。

## リソース

- [MCP とは何か、なぜ話題になっているのか][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code の MCP サーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
