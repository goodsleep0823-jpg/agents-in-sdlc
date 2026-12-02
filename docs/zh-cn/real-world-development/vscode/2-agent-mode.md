---
title: "练习 2 - 使用 Copilot 智能体模式添加功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一些操作，例如运行测试。开发者的工作流程往往包括：查找所需文件、进行修改、运行测试、调试、找出遗漏的文件、再做一次修改……工作内容总是没完没了。

Copilot 智能体模式正是为此而设计的。

智能体模式可以在 IDE 中更自主地工作。它的行为类似开发者：先探索现有项目结构，再执行必要更新、运行测试等任务，并自动修复发现的问题。接下来看看如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和 cloud agent 虽然名称相似，但适用于两种不同的体验。智能体模式在 IDE 中执行任务，可以快速反馈并与用户交互。cloud agent 则像团队成员一样异步工作，通过 issue 和拉取请求与你协作。

本练习将学习如何：

- 使用 Copilot 智能体模式探索项目、识别相关文件并协调多文件变更。
- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 合并到代码库之前，审查 Copilot 智能体模式生成的变更和测试。

## 场景

游戏列表不断增长，你希望用户可以按类别和发行商筛选。上一项练习中已添加发行商辅助函数。现在使用 Copilot 智能体模式完成数据层、UI 和测试的剩余工作。

## 运行 Tailspin Toys 网站

修改网站前，先探索 Tailspin Toys 网站，了解它目前的功能。

网站是一个以开发者为主题的桌游众筹平台。它允许用户列出游戏并显示详情。该网站是一个单独的 Astro 应用，会在构建时将页面渲染为静态 HTML。页面通过 Drizzle ORM 在 frontmatter 中直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问辅助函数放在 `src/lib/` 中；交互功能通过标准 DOM API 编写的小型作用域 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，便于启动单一 Astro 开发服务器。按照以下步骤在 GitHub Codespace 中运行：

1. 返回 codespace。上一项练习结束后，你应该已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux），在 Codespace 中打开新终端窗口。
3. 创建并切换到用于开发筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器就绪后，会显示类似下方的 URL 提示：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出提示框，询问是否要为 `http://localhost:4321` 打开浏览器窗口，请选择 **x** 将其关闭。

5. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），并在终端中选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 codespace 中选择终端里的 localhost 链接时，会自动重定向到 `https://<your-codespace-name>-4321.app.github.dev/`。这是一个通往 codespace 的私有隧道，网站服务器现在就在其中运行！

### 探索网站

网站运行后，可以探索它的功能。网站主要包含以下内容：

- **主页**：显示桌游列表，包括标题、图片和描述。
- **游戏详情页**：选择某款游戏后，会打开详情页，显示标题、描述、发行商和类别等详细信息。

## 使用 Copilot 探索积压工作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板，然后选择 **New Chat** 开始干净的新对话。模式和模型选择因练习而异；每个步骤会在需要时说明。

网站的初始实现已经可以正常工作，但我们还希望添加新功能。先查看积压工作。根据模板设置项目时，系统已自动创建一组 issue。现在请 GitHub Copilot 列出这些事项。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。**Agent** 智能体可以自主规划并跨文件实现变更、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会作者并未偏好某个模型。编写本研讨会时使用的是 Claude Sonnet 4.5，因此文档中也列出了这个模型，希望能让代码建议相对一致，带来良好体验。不过，由于大语言模型的结果具有概率性，你收到的建议可能与文档所述不同。这完全正常，也在预期之中。

> [!NOTE]
> 由于大语言模型的结果具有概率性，Copilot 可能会使用不同的 MCP 命令，但应仍能完成任务。

3. 向 Copilot 发送以下提示，询问积压工作中的 issue：

   ```plaintext
   请列出我的 GitHub 存储库中的积压事项，并根据对用户最有用的程度帮助我确定优先级。
   ```

4. 选择 **Continue**，运行命令并列出所有 issue。
5. 查看生成的 issue 列表。

留意 Copilot 还会根据它认为对用户最有用的程度为事项排序。

## 查看指令文件

开始让智能体生成代码之前，先查看用于提供工作上下文的指令文件。我们将使用[用户界面（UI）](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)指令文件，其中介绍了如何为网站添加功能。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看文件提供的总体指导，包括：
   - 架构概览。
   - 组件设计、可测试性和无障碍原则。
   - 指向各类文件专用指令的链接，包括：
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 指令文件可以引用其他指令文件和项目中的文件。路径相对于指令文件所在位置。这样可以重复使用指令、将大型指令集拆分成较小且易于管理的部分，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行以下三项更新：

- 在数据层（`src/lib/`）中添加或完善剩余筛选逻辑。
- 为筛选行为添加或更新测试。
- 更新游戏列表页面，添加筛选 UI。

此外，合并前还需要运行测试并确保全部通过。Copilot 智能体模式可以帮你完成这些任务！现在来添加功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 **ui** 指令文件。

   ![选择 UI 指令文件的示例](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图的智能体下拉列表中仍然选中 **Agent**。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，要求 Copilot 根据积压工作中相关 issue 实现功能：

   ```plaintext
   请根据积压工作中相关 GitHub issue 的要求，更新网站以支持按发行商和类别筛选。上一项练习已创建发行商辅助函数，请保留并视需要完善这项工作，同时完成数据层、UI 和测试的其余工作。完成前确保所有测试通过。服务器已经在运行，无需重新启动。
   ```

6. 观察 Copilot 如何先探索项目并查找与功能有关的文件。你应该会看到它查找数据层辅助函数、UI 和测试，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务复杂度和代码库规模，可能需要几分钟。在此过程中，代码编辑器中可能会出现 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有变更都会显示 **Keep** 或 **Undo** 选项，因此不必在工作进行期间选择它们。

7. 按照 Copilot 的提示，选择 **Continue** 运行测试。

   ![Copilot Chat 面板提示用户确认是否运行测试](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会有暂停，也可能看到测试暂时失败。这没关系！Copilot 会在生成代码和运行测试之间反复迭代，直至任务完成且未发现错误。

   ![Copilot 智能体模式完整的 Chat 会话](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查看是否存在潜在问题。

> [!CAUTION]
> 请记住，审查 Copilot 或其他 AI 工具生成的代码始终非常重要。

10. 返回正在运行网站的浏览器，探索新功能！
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和下一步

恭喜！本练习中，我们使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加了新功能。我们学习了如何：

- 使用 GitHub Copilot 智能体模式跨 UI 和数据层实现新功能。
- 使用 Copilot 智能体模式探索项目、识别相关文件并协调多文件变更。
- 合并到代码库之前，审查 Copilot 智能体模式生成的变更和测试。

接下来，使用 [Playwright MCP 服务器测试功能][next-lesson]，并为其创建拉取请求。

### 额外探索练习 – 实现分页

游戏列表不断增长后，就需要支持分页。使用本练习学到的技能，提示 Copilot 更新网站并实现分页。编写代码时可以考虑：

- 遵循现有最佳实践，包括使用已有指令文件。
- 考虑如何实现分页，例如是否允许用户选择每页大小，还是使用固定值。
- 编写提示时，提供足够指导，让 Copilot 按照预期实现功能。
- 你可能需要与 GitHub Copilot 反复协作，要求调整并补充上下文。这正是使用 Copilot 的正常方式！

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能与适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
