---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot cloud agent 处理了三个改善用户体验和添加功能的任务。cloud agent 虽然可以异步自主工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有有未关闭拉取请求（PR）的智能体任务，了解已执行的操作，甚至可以引导正在进行的会话。

本课中，你将：

- 探索智能体页面，监控 cloud agent 任务。
- 引导正在进行的会话，要求添加其他功能。

## 场景

将高对比度模式任务分配给智能体后，团队意识到也可以添加浅色模式。既然正在更新网站样式并添加切换功能，一并实现浅色模式也很合理。你将引导智能体，让它同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

我们来查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
    - 更新代码文档。
    - 为修改游戏生成 API。
    - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作。这些操作可能包括：
    - 检出存储库中的代码。
    - 为 Copilot 创建环境。
    - 设置 MCP 服务器。
    - 执行完成分配任务所需的操作。

> [!NOTE]
> 具体显示的步骤会因 Copilot 当前的工作状态和执行方式而异。

4. 同时留意右侧出现的 PR 面板。你可以在此查看 PR 和已更改的文件，以便进一步监控。

## 引导 cloud agent

现在你已经了解当前正在执行的任务，我们来要求 Copilot 在实现高对比度模式的同时添加浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。确切标题可能因 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。出现类似下方的消息时，就表示已开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中，输入以下提示：

    ```plaintext
    实现高对比度模式的同时，也添加浅色模式。该模式也应有一个开关，让用户选择所需的显示模式。
    ```

    ![智能体页面中的 cloud agent 任务，突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 观察 Copilot 如何确认收到提示并将其加入工作流程。

## 等待 Copilot 完成

与之前一样，Copilot 会开始处理更新后的任务！在收到消息时，它正在执行的步骤完成后，就会把新要求纳入工作流程。

这同样需要几分钟。此时可以暂停一下，回顾目前学到和探索的内容。

## 总结和下一步

本课介绍了 Copilot 智能体页面，这是监控和引导 GitHub Copilot cloud agent 任务的中心枢纽。通过这个任务控制中心，你可以跟踪所有正在进行和已完成的任务、审查执行情况，甚至重定向正在运行的任务以调整范围或补充指导。

你学习了以下内容：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在运行的会话以要求添加其他功能。

Copilot 正在完成无障碍功能。接下来，我们将[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
