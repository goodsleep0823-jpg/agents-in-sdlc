---
title: "课程 5 - 自定义并使用 quality-checks 技能"
description: "探索现有的 quality-checks 技能，自定义其报告格式，并用它验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码不只是编写代码。我们已经手动验证代码能否运行，也使用指令文件确保代码符合标准。那么测试、Lint 检查和其他持续集成（CI）环节该如何处理？

这类任务最适合使用**智能体技能**！技能可以帮助 Copilot 了解如何正确执行这些操作。

本课将学习如何：

- 探索现有的 `quality-checks` 技能。
- 自定义技能结果的格式。
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks` 技能执行单元测试、Lint 检查和类型检查。团队希望改进报告，让结果更易阅读。

## 指令、脚本和资源

智能体技能将可重复使用的任务指令、可执行脚本和辅助资源打包在一起，由智能体按需加载。技能的核心是一个以技能名称命名的文件夹，其中包含 Markdown 文件 `SKILL.md`。该 Markdown 文件包含定义技能名称和描述的 frontmatter、技能概览，以及关于何时调用技能的指导。文件夹中还可以包含供技能使用的脚本和其他资源子目录。

> [!NOTE]
> 技能不一定需要其他文件或目录。Tailspin Toys 的 `quality-checks` 技能只包含 `SKILL.md`，因为它使用项目已有的命令。

技能可以放在项目的 `.github/skills` 文件夹中，成为团队共享和重复使用的存储库资源；也可以放在用户技能文件夹 `~/.copilot/skills` 中。

## 探索技能

我们来看看 Tailspin Toys 团队为运行单元测试、Lint 检查和类型检查创建的技能 `quality-checks`。

1. 返回 Codespace。在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读文件顶部的 `name` 和 `description`。description 可以帮助 Copilot 判断何时调用此技能。
3. 阅读指令，了解它们如何引导 Copilot 执行测试和 Lint 检查。
4. 留意技能中尚未包含 **Results output formatting**（结果输出格式）章节。

## 修改前先运行技能

技能可以通过 Copilot CLI 直接调用，也可以使用自然语言调用。现在让 Copilot 运行该技能中的三项检查。

1. 返回筛选功能对话，并确认处于 Interactive 模式。
2. 使用以下提示：

   ```plaintext
   运行 quality-checks 技能，执行单元测试、Lint 检查和类型检查。
   ```

3. 留意最后生成的报告。

## 自定义报告

我们希望报告能说明运行了什么、是否成功，以及工具实际报告了哪些结果。现在更新技能，让它生成这样的报告。

1. 返回 `.github/skills/quality-checks/SKILL.md`。
2. 在文件末尾添加以下章节：

   ```markdown
   ## Results output formatting

   完成后，报告运行的每条命令，并注明通过、失败或受阻。仅在工具报告了测试数量、耗时、错误、警告和其他指标时，才在报告中包含这些信息。对于失败或阻塞的检查，指出下一步操作；绝不要将跳过或未完成的检查描述为已通过。
   ```

3. 文件会自动保存。

## 运行更新后的技能

更改完成后，来看看效果！Copilot CLI 可以重新加载已编辑的技能，无需重启对话。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 使用与之前完全相同的提示：

   ```plaintext
   运行 quality-checks 技能，执行单元测试、Lint 检查和类型检查。
   ```

3. 留意最后生成的报告，并与第一次的报告比较。

## 总结和下一步

你自定义并使用了现有智能体技能。本课中，你：

- 探索了用于单元测试、Lint 检查和类型检查的 `quality-checks` 技能。
- 自定义了技能结果的格式。
- 重新加载并运行了技能。

这项更改将与筛选功能一起包含在功能 PR 中。接下来，你将通过 [Playwright MCP 服务器][next-lesson]让 Copilot 直接与网站交互。

## 更多技能示例

以下社区示例仅供参考，不属于本练习的任务：

- [Agent Skills 规范][skill-spec]
- [贡献工作流：`make-repo-contribution`][contribution-example]
- [需求文档：`prd`][prd-example]
- [图表和打包的导出脚本：`drawio`][drawio-example]
- [浏览器测试：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing
