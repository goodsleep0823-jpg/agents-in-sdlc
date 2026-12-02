---
title: "课程 7 - 创建并使用 QA 智能体"
description: "创建 QA 自定义智能体，将 issue 需求、quality-checks 技能和 Playwright MCP 整合起来。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已经使用 `quality-checks` 技能运行自动化检查，并使用 Playwright MCP 在浏览器中观察筛选功能。现在将这些能力整合到一个自定义智能体中，并为它定义清晰的 QA 流程。

本课将学习如何：

- 探索自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查可复用的质量保证配置文件。
- 选择 QA 智能体，根据筛选功能 issue 审查其发现。

## 场景

在创建拉取请求（PR）前，Tailspin Toys 希望对需求、代码质量、自动化检查、测试覆盖范围和浏览器行为进行一致的审查。自定义智能体可以协调 QA 流程，并提供可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件描述智能体的目标、指令和可用工具。本研讨会中，你将通过 `.github/agents/qa.agent.md` 定义 QA 角色，并在 Copilot CLI 中选择它。

你使用的自定义项各有不同用途：存储库指令描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件则指导 Copilot 如何利用这些能力评估需求并报告发现。它不会取代其他自定义项，也不需要新建对话。

## 创建 QA 配置文件

创建功能 PR 前，让 Copilot 创建一个可复用的 QA 配置文件。配置文件会定义 QA 要执行的检查以及必须遵守的边界。

1. 返回 Codespace，并确认筛选功能对话处于 Interactive 模式。
2. 要求默认智能体创建新的自定义智能体：

   ```plaintext
   在 .github/agents/qa.agent.md 中创建名为 QA 的自定义智能体。它应根据 issue 和已商定的需求检查功能，遵循存储库指令，运行 quality-checks 技能，使用 Playwright MCP 验证行为，并在测试覆盖不足时添加测试。

   要求它将每项需求标记为通过、失败或受阻，并提供支持证据。修改实现代码前必须征求同意，也不得提交变更或创建拉取请求。

   目前只创建配置文件，供我审查。
   ```

## 检查配置文件

使用新智能体前，先检查其配置文件，确认 Copilot 记录了预期的 QA 工作流和边界。这可以避免智能体遗漏关键职责，或在你只想验证功能时擅自修改功能。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 阅读 frontmatter。`description` 为必填项；`name` 是可选的，但可以作为清晰的显示名称。
3. 阅读配置文件中的指令，确认 QA 会从需求出发、遵循存储库指令、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持证据、修改实现代码前会征求同意，并且不会提交变更或创建拉取请求。
5. 如果生成的配置文件缺少任何职责或边界，请先要求默认智能体修改，再继续。

## 根据 issue 运行 QA

Copilot CLI 会在对话开始时加载项目智能体。创建配置文件后，恢复同一个筛选功能对话，然后选择 QA，让它使用已有的 issue 和规划决策。

1. 输入以下命令启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚创建智能体，它可能不会显示在可用智能体列表中。不过该智能体已存在，可以使用上述命令启用。

2. 使用以下提示要求 QA 智能体审查功能：

   ```plaintext
   根据 issue 和计划中的决定审查筛选功能。它可以准备好创建 PR 了吗？
   ```

3. QA 智能体将开始工作！
4. 完成后，阅读它提供的报告。

## 总结和下一步

你为工作流添加了一个可复用的专用角色，并审查了它的工作。本课中，你：

- 探索了自定义智能体如何与指令、技能和 MCP 工具协作。
- 创建并检查了可复用的质量保证配置文件。
- 选择 QA 智能体，并根据筛选功能 issue 审查了其发现。

现在，功能实现、技能更新、QA 配置文件、测试和验证报告都已准备就绪，可以进行审查。接下来，你将[将这些内容整合到功能 PR 中，并使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
