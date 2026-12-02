---
title: "课程 2 - 添加星级评分：快速改进"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审查结果，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

安装 Copilot CLI 并尝试过一次对话后，接下来要为项目做第一个改动。我们先从小处着手：游戏数据中已经有星级评分，但主页的游戏卡片尚未显示它。你将要求智能体显示评分、审查改动，并将其作为第一个拉取请求合并。

本课将学习如何：

- 在功能分支中启动一个专注的 Copilot 对话。
- 请求智能体对项目进行小幅改动。
- 使用 `/diff` 审查变更。
- 运行应用，并在转发的浏览器中确认变更。
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都可以有星级评分，游戏详情页已经显示评分。但主页上的游戏卡片只显示标题、类别、发行商和描述。作为热身练习，你将让智能体在每张卡片上显示已有评分。这是一个小而独立的改动，非常适合首次使用 Copilot CLI。

## 对话的组成

**对话**是你使用 Copilot CLI 处理任务的地方。与 Copilot app 不同，普通 CLI 对话使用终端当前检出的存储库和 Git 分支，而不会创建专用 worktree。保存的对话可以让你稍后返回之前的讨论，而文件和分支仍然是磁盘上的普通 Git 状态。

对话中有三类内容：你和智能体之间的提示与回答、智能体探索和编辑文件时的工具活动，以及可通过 `/diff` 检查的变更。

## 开始对话并请求改动

我们先启动一个新对话，开始实现功能。

1. 返回 Codespace。
2. 如果终端尚未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 如果 Copilot 尚未启动，请运行以下命令：

   ```bash
   copilot --yolo
   ```

4. 输入斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保开始一个新会话。
5. 使用以下提示请求改动：

   ```plaintext
   在列表页的每张游戏卡片上显示游戏的星级评分（满分 5 星）。如果评分为 null，则显示“No rating yet”。保持卡片布局不变，添加测试，并运行相关检查。
   ```

Copilot 会探索项目，找到显示游戏详情的文件，并编写所需代码。现在你已经通过 Copilot CLI 添加了一个新功能！

## 审查差异

所有 AI 生成的变更都应在合并前审查，即使是小改动也不例外。现在在 Copilot CLI 中查看刚才的变更。

1. 输入 `/diff` 并检查所有变更文件。
2. 确认游戏卡片在评分存在时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖这两种状态。
4. 查看 Copilot 运行的检查结果，并要求它修复任何失败项。
5. 完成审查后，按 <kbd>Esc</kbd> 退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 是概率性的，而不是确定性的，因此你得到的代码可能与示例不同。请审查行为，不要期待某种特定实现。

## 检查变更

当然，我们不能只读代码就假定它可用。接下来让 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的用户界面（UI）。

1. 请求 Copilot 启动应用：

   ```plaintext
   启动应用，让我在浏览器中检查星级评分的改动。告诉我 URL，并让服务器继续运行。
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片显示了满分 5 星的评分。
4. 返回 Copilot，并要求它停止启动的服务器：

   ```plaintext
   停止你启动的开发服务器。
   ```

## 创建并合并第一个拉取请求

功能已完成！接下来创建拉取请求（PR），将新代码合并到项目中。

1. 请求默认智能体提交变更：

   ```plaintext
   请为已审查的星级评分变更创建提交，并使用合适的提交消息。
   ```

2. 输入 `/pr create`。Copilot CLI 会在创建 PR 时推送现有提交，并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Copilot CLI 显示的 URL，以打开 PR。
4. 审查变更文件和检查结果。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，输入 `/exit` 退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和下一步

恭喜！你使用 GitHub Copilot CLI 完成了第一个改动！具体来说，你：

- 在功能分支中启动了专注的 Copilot 对话。
- 指示智能体修改游戏卡片。
- 使用 `/diff` 审查了变更。
- 运行应用，并在转发的浏览器中确认星级评分。
- 创建并合并了第一个拉取请求。

接下来，你将[从筛选功能 issue 开始，并使用 Plan 和 Autopilot 模式][next-lesson]构建更大的功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
