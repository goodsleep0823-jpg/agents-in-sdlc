---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

几乎所有组织都面临技术债务问题。这可能是尚未解决的安全问题、需要更新的旧代码，或因缺少时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码和添加功能等任务。完成后，它会创建一个草稿 PR，供开发者审查。这样可以将繁琐任务交给智能体，加快开发流程，让开发者专注于更重要的工作。

你将探索 Copilot cloud agent 的以下功能：

- 自定义代码生成环境。
- 确保以安全的方式执行操作。
- 了解明确界定任务范围的 issue 有多重要。
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初受雇开发网站的承包商没有留下合适的文档，事实上，你会发现目前完全没有相关文档。团队希望首先为应用程序中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改善游戏发现体验。他们希望在每款游戏的详情页上显示相关游戏，也就是相同类别的其他游戏。暂时不需要完善的实现，只需要能用于用户体验验收测试的版本。这项任务目前会阻塞后续工作，但其他 issue 的优先级更高。

这些都是可能很快被降低优先级的任务，也很适合交给 Copilot cloud agent。它可以异步处理任务，让开发者先处理其他工作，之后再回来审查 Copilot 的成果并确认一切符合预期。

## 介绍 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像人类开发者一样在后台执行任务。就像与人类开发者合作一样，你可以通过多种方式启动工作，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配任务后，Copilot 会创建草稿拉取请求以跟踪进度、设置工作环境并开始处理任务。你可以在 Copilot 工作期间或完成后查看会话。解决方案准备好供审查时，它会在拉取请求中提及你！

## 明确界定指令范围的重要性

GitHub Copilot 并非魔法——它无法代替思考。即使看似简单的操作，深入分析后也会发现复杂性，因此请[谨慎确定 Copilot cloud agent 任务的范围][cloud-agent-best-practices]。将它视为 AI 结对程序员：分阶段工作、学习、尝试并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义指令

前面的练习介绍了自定义指令及其引导 Copilot 的方式。如果你已经完成自定义指令练习，就已经看到 `.github/copilot-instructions.md` 的作用；如果还没完成，现在可以快速查看。将工作分配给 Copilot cloud agent 前，先以只读方式检查存储库中已有的指令文件，稍后就能发现它们的影响。

在 GitHub Web UI 中打开以下文件；如果已启动 codespace，也可以在那里查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 章节，尤其留意 TypeScript 规范和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将指令限定在 `**/*.test.ts` 文件中。

下一节将 `Code lacks documentation` issue 分配给 cloud agent 时，请留意生成的拉取请求中是否包含 TSDoc 文档注释、TypeScript 规范和文件注释头。这些内容来自上述指令文件。稍后审查 PR 时，我们会再次提到这些要求。

## 为 Copilot cloud agent 设置开发环境

无论由谁编写代码，通常都需要特定环境并运行一些设置脚本，确保环境就绪。将任务分配给 Copilot 时也是如此，因为它会像软件工程师一样完成工作。

cloud agent 使用 [GitHub Actions][github-actions] 环境执行任务。你可以创建一个特殊的[设置工作流][setup-workflow]，配置在 `.github/workflows/copilot-setup-steps.yml` 中，并在 Copilot 开始工作前运行，以便它获得所需的开发工具和依赖项。为了让实验流程顺利进行并提供学习机会，我们已预先配置好该文件。它会确保 Copilot 使用 Node.js、项目依赖项、端到端测试所需的浏览器二进制文件，以及为单一 Astro 应用准备的 SQLite 数据库（已迁移并填充初始数据）：

```yaml
name: "Copilot Setup Steps"

# 可在存储库的“Actions”选项卡中测试这些设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 仅设置步骤实际需要的最低权限。Copilot 会使用自己的令牌执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果不在设置步骤中克隆，Copilot 会在步骤完成后自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在基于 Astro + Drizzle/libSQL）
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # 迁移并填充本地 SQLite 数据库，以便构建和测试时有可用数据。
      - name: Set up the database
        run: npm run db:setup
```

这看起来像其他 GitHub 工作流文件，但有几个关键点：

- 它只包含一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理拉取请求前，GitHub Actions 会运行这个作业。
- 留意 `workflow_dispatch` 触发器。它允许你在存储库的 **Actions** 选项卡中手动运行工作流，这样可以验证工作流是否成功，而不必等待 Copilot 启动。

## 添加文档

每个人都知道文档很重要，但大多数项目的信息要么已过时，要么完全缺失。这类技术债务常常无人处理，进而降低开发效率、增加代码库维护难度，也让新开发者更难加入团队。Copilot 擅长创建文档，因此这是分配给 Copilot cloud agent 的理想任务。它会在后台生成所需文档。之后的练习中，你会回来审查结果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 创建空白 issue。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    我们组织要求在适当情况下为函数和方法添加 TSDoc 文档注释。遗憾的是，近期更新没有遵循此标准。我们需要更新现有代码，在能够说明行为的地方添加文档注释。
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

  ![Copilot issue 分配详情](../../../_images/ex4-assign-copilot-details.png)

10. 选择 **Pull Requests** 选项卡。
11. 打开新创建的拉取请求（PR），其标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中没有出现新的 PR，请稍等片刻并刷新浏览器窗口。
12. 几分钟后，你应该会看到 Copilot 创建的待办事项列表。

> [!NOTE]
> Copilot 可能需要几分钟才会在 PR 中显示待办事项列表。它正在创建环境（运行前面介绍的工作流）、分析项目并确定最佳解决方案。

13. 查看 Copilot 即将执行的任务列表。
14. 向下滚动 PR 时间线，应该会看到 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

  ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态指示器。

16. 浏览实时会话，了解 Copilot 如何解决问题，包括探索代码并了解当前状态、暂停思考并选择合适计划，以及编写代码。

此过程可能需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让我们能专注于其他工作。接下来利用这一点：再分配一个任务给 Copilot cloud agent，然后编写代码，为应用添加功能。

## 在游戏详情页添加相关游戏部分

如前所述，GitHub Copilot cloud agent 的一大优势是可以拆分工作：你专注于一组任务，它则处理另一组。为设计团队添加相关游戏部分可能不会花很长时间，但这段时间仍可用于其他任务。现在将这项工作分配给 Copilot cloud agent！

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新建 issue 对话框。
4. 选择 **Blank issue** 使用空白模板。
5. 将 **Title** 设置为：`Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    我们希望在每款游戏的详情页上显示相关游戏，帮助用户发现更多游戏。设计团队希望探索用户体验并进行验收测试。需求如下：

   - 在 `src/lib/` 中添加数据访问辅助函数，返回与指定游戏属于同一类别的其他游戏，但不包括该游戏本身
   - 在游戏详情页添加“Related games”部分，并使用该辅助函数
   - 处理游戏没有相关游戏的情况
   - 为新辅助函数创建单元测试
   - 创建 PR 前，确保所有测试通过
   ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

  ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后你会在 issue 的第一条评论中看到一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛 emoji 表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理你的第二项请求！Copilot cloud agent 的工作方式类似于软件工程师，因此你不需要一直监控它；等任务完成后再审查即可。接下来，我们来创建并使用自定义智能体。

## 总结和下一步

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。你可以将 issue 分配给 cloud agent，让它异步工作。你可以让 Copilot 处理技术债务、创建新功能，或协助将代码迁移到其他框架。

你探索了以下内容：

- 自定义代码生成环境。
- 确保以安全的方式执行操作。
- 明确界定 issue 任务范围的重要性。
- 将 issue 分配给 Copilot。

Copilot cloud agent 正在后台工作。接下来，我们会创建并使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，还可以使用自定义指令；我们已在之前的模块中介绍了这些内容。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
