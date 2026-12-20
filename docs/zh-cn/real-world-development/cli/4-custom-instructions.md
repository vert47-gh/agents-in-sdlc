---
title: "第 4 课 - 使用自定义说明指导 Copilot"
description: "浏览存储库说明、添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，就应向 Copilot 提供相关指导。[说明文件][instruction-files]不仅能描述希望生成*什么*代码，还能说明代码应如何组织。现在筛选功能已完成，接下来查看 Copilot 使用的说明、添加文档标准并将它应用到代码中。

本课将：

- 了解存储库说明和按路径限定范围的说明文件如何传递给智能体；
- 更新说明文件，确保遵循编码标准；
- 观察说明文件对代码的影响。

## 场景

和优秀的开发团队一样，Tailspin Toys 也有一套开发实践准则和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码；
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明其用途、参数和返回值，并在适用时说明可注入的 `db` 参数；
- 可复用 Astro 组件应说明其 `Props` 接口，并在相关代码变化时同步更新注释；
- 保留现有格式和 lint 指导。

通过使用说明文件，可以确保 Copilot 了解这些实践要求，并据此完成任务。

## 说明文件

自定义说明可为 Copilot 提供上下文和偏好，帮助它理解编码风格和需求。你可以指定编码约定、库，以及希望加入的注释类型。既可以为整个存储库创建说明，也可以针对特定文件类型创建说明，为任务提供上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：每次请求都会发送给 Copilot 的单一说明文件，应包含适用于大多数请求的项目级信息。
- `.github/instructions/*.instructions.md`：为特定语言、文件类型或任务提供指导。

> [!NOTE]
> 其他说明格式及其支持情况可能因环境而异。依赖某种格式前，请查看[自定义说明支持参考][custom-instructions-support]。

## 浏览本项目中的自定义说明文件

入门项目已包含一组说明文件。先查看它们，再进行更改，以便了解效果。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解项目简介及编码指导。这些说明适用于在此存储库中与 Copilot 的所有交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。这里有针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
5. 打开 `.github/instructions/unit-tests.instructions.md`。注意顶部的 `applyTo` 字段，它设置了用于确定适用文件的 glob。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它对其他说明文件和项目现有文件的引用。这种方式可以拆分较大的说明集，使文件更小、更易复用，还能为 Copilot 提供参考示例。

## 更新说明文件以符合团队指导

现有说明已经提供了不错的基础，但仍有缺口。现在修改核心 `copilot-instructions.md`，要求为新生成的 TypeScript 添加 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分（大约在第 35 行）。
2. 在该部分末尾添加以下项目符号：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存。

## 使用更新后的指导

Copilot CLI 会在对话启动时载入存储库说明。保存更新后，退出并恢复筛选功能对话，让 Copilot 在保留功能上下文的情况下读取新说明。

1. 如果筛选对话仍处于打开状态，输入 `/exit` 关闭它。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选功能对话，并确认当前已检出 `game-filters-cli` 分支。
3. 请 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并检查修改过的 TypeScript 文件。查看新生成的 TSDoc 注释，并确认它们准确说明代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何读取说明文件中的上下文，并将一项新标准应用到功能中。具体而言，你：

- 浏览了存储库级说明和按路径限定范围的说明文件；
- 更新了说明文件，要求添加 TSDoc 注释；
- 观察了说明文件对代码的影响。

接下来[自定义并运行可复用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 GitHub Copilot CLI 添加自定义说明][instruction-files]
- [自定义说明支持][custom-instructions-support]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [Awesome Copilot——说明文件及其他资源][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
