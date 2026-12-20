---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

即使是最简单的应用更新，通常也需要修改多个文件并执行一些操作，例如运行测试。开发人员的工作流程往往包括查找所有相关文件、进行修改、运行测试、调试、发现遗漏的文件并再次修改，诸如此类。

Copilot 智能体模式可以帮助处理这些工作。

Copilot 智能体模式旨在 IDE 中更自主地工作。它的行为类似开发人员：先探索项目结构，进行必要更新，运行测试等任务，并自动修复发现的问题。接下来了解如何使用智能体模式为网站添加新功能。

> [!NOTE]
> 智能体模式和 cloud agent 名称相似，但面向不同的使用体验。智能体模式在 IDE 中执行任务，便于快速反馈和交互。Cloud agent 则像团队成员一样异步工作，通过 issue 和 pull request 与你交互。

本练习将学习：

- Copilot 智能体模式如何探索项目、确定相关文件并协调多处更改；
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能；
- 在将代码合并到项目之前，如何审查 Copilot 生成的变更和测试。

## 场景

随着游戏列表不断增长，希望允许用户按类别和发布者筛选。上一练习已添加 publishers helper，现在将使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

开始更改前，先浏览 Tailspin Toys 网站，了解它当前的功能。

此网站是一个带有开发者主题的棋盘游戏众筹平台，允许用户列出游戏并查看详情。它是一个单独的 Astro 应用，在构建时将页面渲染为静态 HTML。页面通过 frontmatter 使用 Drizzle ORM 直接查询本地 SQLite 数据库，没有单独的后端 API 或客户端 UI 框架。可复用的数据访问 helper 位于 `src/lib/`，交互功能由使用标准 DOM API 的小型、限定范围的 Astro `<script>` 实现。

### 启动网站

项目提供了 `npm run dev` 任务，用于启动单一 Astro 开发服务器。可以在 GitHub Codespace 中按以下步骤运行：

1. 返回 codespace。上一练习结束后应已切回 `main`。
2. 按 <kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）在 Codespace 中打开新终端。
3. 创建并切换到用于筛选功能的新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

   Astro 开发服务器启动后，会显示类似下面的 URL：

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> 如果弹出对话框，询问是否打开 `http://localhost:4321` 的浏览器窗口，请选择 **x** 将其关闭。

5. 在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux），然后选择 Astro 服务器地址 `http://localhost:4321`，打开网站。

> [!NOTE]
> 在 codespace 中，从终端选择 localhost URL 会自动跳转到 `https://<your-codespace-name>-4321.app.github.dev/`。这是指向 codespace 的私有隧道，此时 Web 服务器正在 codespace 中运行。

### 浏览网站

网站启动后，可以浏览其功能。主要功能包括：

- **主页**：显示游戏列表，包括标题、图片和说明。
- **游戏详情页**：选择游戏后，会打开包含更多信息的详情页，例如标题、说明、发布者和类别。

## 使用 Copilot 浏览积压工作

> [!TIP]
> **打开 Copilot Chat**
>
> 开始以下练习前，返回 codespace，打开 Copilot Chat 面板并选择 **New Chat**，开始干净的新对话。不同练习所用的模式和模型可能不同，相关步骤会在需要时说明。

网站初始版本可以正常运行，但还需要添加更多功能。先查看积压工作。根据模板设置项目时，系统已自动创建一组 issue，可以请 GitHub Copilot 列出这些事项。

1. 在 Chat 视图的智能体下拉列表中选择 **Agent**。该智能体可以自主规划并跨文件实现变更、运行终端命令和调用工具。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本工作坊作者并非在表示偏好某个模型。编写本工作坊时使用的是 Claude Sonnet 4.5，因此将它写入了说明，希望让你获得较一致的体验。不过，大语言模型具有概率性，收到的建议可能与课程示例不同，这是正常且符合预期的。

> [!NOTE]
> 由于大语言模型具有概率性，Copilot 可能会使用不同的 MCP 命令，但仍应能完成任务。

3. 向 Copilot 发送以下提示，询问积压工作中的 issue：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，运行列出所有 issue 的命令。
5. 查看生成的 issue 列表。

注意，Copilot 还根据它判断对用户最有用的事项，为列表中的项目确定了优先级。

## 审查说明文件

让智能体生成代码前，先查看将用于向 Copilot 提供上下文的说明文件。本练习将使用[用户界面（UI）说明文件](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md)，其中介绍了如何为网站添加功能。

1. 在 codespace 中打开 `.github/instructions/ui.instructions.md`。
2. 查看添加功能的整体指导，包括：
   - 架构概述；
   - 组件设计、可测试性和无障碍原则；
   - 指向各类文件专用说明的链接，包括 Astro、Tailwind CSS 和 Drizzle。

> [!TIP]
> 说明文件可以引用其他说明文件和项目文件。路径相对于说明文件所在位置，因此可以复用指导、将复杂内容拆分成更易管理的部分，并提供示例和模板。

## 实现筛选功能

要完成筛选功能，至少需要对应用进行三项更改：

- 在数据层（`src/lib/`）添加或完善剩余筛选逻辑；
- 添加或更新筛选行为的测试；
- 更新游戏列表页并添加筛选 UI。

此外，合并前需要运行测试并确保通过。Copilot 智能体模式可以执行这些任务，接下来开始实现功能。

1. 可以继续当前 Copilot 对话，也可以选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions**，然后选择 `ui` 说明文件。

   ![选择 UI 说明文件](../../../_images/ex3-select-instructions-file.png)

3. 确认 Chat 视图智能体下拉列表仍选中 **Agent**。

   ![Chat 视图中的智能体选择器](../../../_images/shared-chat-mode-selector.png)

4. 确认仍选择 **Claude Sonnet 4.5** 模型。
5. 使用以下提示，请 Copilot 根据积压工作中相关 issue 的要求实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. 观察 Copilot 探索项目并查找相关文件。它应会找到数据层 helper、UI 和测试，然后修改文件并运行测试。

   ![Copilot 正在探索项目文件](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会执行多个任务，例如探索项目、修改文件和运行测试。根据任务和代码库的复杂度，这可能需要几分钟。过程中编辑器可能会显示 **Keep** 和 **Undo** 按钮。Copilot 完成后，所有变更都会显示 **Keep** 或 **Undo**，无需在处理中途选择。

7. 按照 Copilot 的提示，选择 **Continue** 运行测试。

   ![Copilot Chat 窗格中的运行测试确认对话框](../../../_images/ex3-agent-mode-run-tests.png)

8. 过程中可能会暂停，甚至出现测试失败，这没有问题。Copilot 会在生成代码和运行测试之间反复迭代，直到任务完成且未发现错误。

   ![完整的 Copilot 智能体模式会话](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 检查生成的代码，查看是否存在问题。

> [!CAUTION]
> 始终需要审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行网站的浏览器，试用新功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习介绍了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加功能。你已了解：

- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能；
- Copilot 智能体模式如何探索项目、确定相关文件并协调多处更改；
- 将变更合并到代码库之前，如何审查 Copilot 生成的更改和测试。

接下来使用 [Playwright MCP 服务器测试功能][next-lesson]并创建 pull request。

### 附加探索练习——实现分页

游戏列表不断增长后，需要支持分页。运用本练习中学到的技能，请 Copilot 为网站添加分页。编写提示时可以考虑：

- 遵循现有最佳实践，包括使用已有说明文件；
- 决定分页方式，例如是否允许用户选择每页大小，还是固定大小；
- 提供实现所需的指导，明确希望 Copilot 如何完成任务；
- 按需与 GitHub Copilot 迭代，提出修改要求并补充上下文。这是与 Copilot 协作的正常方式。

## 资源

- [Copilot 的 ask、edit 和 agent 模式：功能及适用场景][choose-mode]
- [VS Code 中的智能体模式][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
