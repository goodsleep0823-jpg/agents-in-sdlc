---
title: "课程 10 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你通过 GitHub Copilot CLI 完成了 Tailspin Toys 的连续工作流。你：

- 准备了 Codespace，安装 Copilot CLI，探索项目，并找到预先创建的筛选功能 issue。
- 添加星级评分，在转发的浏览器中检查结果，并手动合并了第一个拉取请求（PR）。
- 从筛选功能 issue 开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现功能，并在 Interactive 模式下审查结果。
- 使用自定义指令指导智能体，随后自定义现有的 `quality-checks` 技能，并使用它运行单元测试、Lint 检查和类型检查。
- 添加 Playwright Model Context Protocol（MCP）服务器，并使用它在真实浏览器中探索筛选功能。
- 创建并选择质量保证（QA）自定义智能体，评估需求、覆盖范围、技能结果和浏览器证据。
- 审查了完整的筛选功能变更，并授权 Agent Merge 处理筛选功能 PR。
- 探索了用于管理上下文、模型、共享和可选云端委派的斜杠命令。

## 交付的成果

本研讨会包含两个 PR 里程碑，每个里程碑都从更新后的 `main` 分支创建独立分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating`，并明确显示尚未评分的状态。
2. **筛选和质量工作流：** 实现筛选、更新指令并将其应用到功能中、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR，你一直在同一个对话和分支中工作。为了让研讨会流程更精简，我们把这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自在浏览器中检查，以及通过 MCP 使用 Copilot 探索浏览器。`quality-checks` 技能运行单元测试、Lint 检查和类型检查，并按新格式报告结果。QA 在创建 PR 前汇总这些结果，并审查需求和测试覆盖范围。

新增测试应解决实际缺口；QA 运行不需要添加新测试也可能是正确的。授权合并前，请审查代码和证据；变更后，请重新获取受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本研讨会中，你更新了指令、自定义了技能、创建了 QA 配置文件，并设置了 MCP 服务器。可以在不同对话中重复使用这些自定义项，并根据团队需求调整。指令用于设定标准，技能用于描述可重复执行的任务，自定义智能体用于定义专门角色，MCP 服务器用于连接外部工具。请审查实际变更和工具结果，而不只是智能体的摘要。

根据任务选择合适的**模式和模型**。使用 **Plan** 先考虑方案，再开始实现；使用 **Interactive** 处理需要密切协作的具体改动；使用 **Autopilot** 处理范围明确的任务。常规编辑可选择响应更快的模型，复杂工作则可选择能力更强的模型。

上下文依然与基础设施同等重要。清晰说明要构建的**内容**、**原因**和**方式**，会显著影响输出。

## 更多探索

你已经完成核心工作流。以下是一些值得了解的 CLI 功能：

- `/review`：请求代码审查智能体分析变更。
- `/rubber-duck`：讨论问题并获得另一种观点。
- `/fleet`：并行协调相互独立的子任务。
- `/worktree`：隔离一个独立任务。
- `/delegate`：将任务交给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最佳方法就是持续使用它！可以用它处理生产代码、个人项目，或者多年以前就想做但一直没开始的小应用。与团队分享经验，也向团队成员学习。最后，别忘了继续探索文档。

如果要继续从终端扩展 Tailspin Toys，可以接着学习可选的 [Foundry Backer Concierge 系列][foundry]。若要比较其他环境，可以探索 [VS Code 研讨会][vscode]、[GitHub Copilot app 研讨会][app]或 [Copilot cloud agent 研讨会][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
