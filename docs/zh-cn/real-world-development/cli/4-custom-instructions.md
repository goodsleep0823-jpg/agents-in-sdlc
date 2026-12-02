---
title: "课程 4 - 使用自定义指令指导 Copilot"
description: "探索存储库指令，添加文档标准，并将其应用于筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

处理生成式 AI 任务时，上下文至关重要。如果某项任务必须以特定方式完成，你需要让 Copilot 获得相应指导。[指令文件][instruction-files]不仅描述想要编写的代码，也能说明代码应当如何组织。现在你已经实现了筛选功能，接下来将探索 Copilot 使用的指令、添加一项文档标准，并将其应用于代码。

本课将学习如何：

- 探索存储库指令和路径范围指令文件如何提供给智能体。
- 更新指令文件，确保遵循编码标准。
- 了解指令文件对代码的影响。

## 场景

和其他优秀的开发团队一样，Tailspin Toys 制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如果有可注入的 `db` 参数，也要记录。
- 可复用 Astro 组件应说明其 `Props` 接口；相关代码变更时，注释也应保持更新。
- 应保留现有的格式和 Lint 指南。

借助指令文件，你可以确保 Copilot 掌握正确的信息，使它按照这些实践要求完成任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好，帮助它理解你的编码风格和要求。你可以通过这种强大功能引导 Copilot，生成更符合需求的建议和代码片段。你可以为整个存储库创建指令，也可以为特定文件类型创建指令，为相应任务提供上下文。

指令文件有两种：

- `.github/copilot-instructions.md`：每次针对该存储库的请求都会附带这一个指令文件。内容应是适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指南。

> [!NOTE]
> 其他指令格式及其支持情况因开发环境而异。依赖特定格式前，请参阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的自定义指令文件

入门项目已包含一组指令文件。修改之前，先查看已有内容，稍后再了解其作用。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解其中简要的项目说明和编码指导。此文件适用于该存储库中的每次 Copilot 交互。
4. 打开 `.github/instructions` 文件夹并查看内容。这里有针对 Astro 文件、Drizzle 数据层、测试等内容的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段，它设置了决定适用文件范围的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成较小的可复用文件，并为 Copilot 提供示例。（这些链接路径相对于指令文件所在位置。）

## 更新指令文件，使其符合团队指南

现有文件已经很有帮助，但仍有一处不足。我们将修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 章节，大约位于第 35 行。
2. 将以下内容添加为最后一条项目：

   ```markdown
   - 所有新编写的 TypeScript 代码都应包含用于文档说明的 TSDoc 注释。
   ```

文件会自动保存！

## 使用更新后的指导

Copilot CLI 会在对话开始时加载存储库指令。保存更新后的指令后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的同时加载新指导。

1. 如果筛选功能对话仍处于打开状态，输入 `/exit` 将其关闭。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支中恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认当前检出的是 `game-filters-cli` 分支。
3. 要求 Copilot 根据更新后的指导调整代码：

   ```plaintext
   我们刚刚更新了指令和代码指导。请根据这些指导更新你生成的代码。
   ```

4. 输入 `/diff` 并阅读变更的 TypeScript 文件。留意新添加的 TSDoc 注释，并确认它们准确说明了代码。

## 总结和下一步

你了解了 Copilot CLI 如何从指令文件获取上下文，并将一项新标准应用于功能中。具体来说，你：

- 探索了存储库指令和路径范围指令文件如何提供给智能体。
- 更新了指令文件，确保遵循编码标准。
- 了解了指令文件对代码的影响。

接下来，你将[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 Lint 检查和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源集合][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
