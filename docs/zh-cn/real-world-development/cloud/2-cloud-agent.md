---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

几乎所有组织都会遇到技术债务，例如尚未解决的安全问题、需要更新的旧代码，或因缺乏时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主完成更新代码、添加功能等任务。任务完成后，它会创建一个草稿 PR，供开发人员审查。这样可以把繁琐任务交给智能体处理，加快开发进程，让开发人员专注于更重要的工作。

本练习将探索如何使用 Copilot cloud agent：

- 自定义代码生成环境；
- 确保操作安全；
- 编写范围明确的 issue；
- 将 issue 分配给 Copilot。

## 场景

Tailspin Toys 有一些技术债务需要处理。最初创建网站的承包团队没有留下完善的文档，事实上项目几乎完全缺少文档。首先，他们希望为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队希望改进游戏发现体验：在每款游戏的详情页显示同类别的其他游戏，方便用户继续浏览。当前不需要完整打磨，只要实现可供验收测试的 UX 即可。此功能目前会阻塞工作，但优先级低于其他 issue。

这两项任务都可能被搁置，很适合分配给 Copilot cloud agent。它可以异步处理任务，开发人员则可以继续做其他事情，之后再回来审查工作结果。

## 介绍 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像开发人员一样在后台执行任务。可以通过多种方式启动任务，例如[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿 pull request 跟踪进度、设置工作环境并开始处理任务。你可以在会话进行中或完成后查看详情。解决方案准备好供审查时，Copilot 会在 pull request 中提及你。

## 明确任务范围的重要性

GitHub Copilot 并非魔法——它无法替你跳过思考。即使看似简单的操作，深入分析后也可能很复杂，因此应谨慎为 Copilot cloud agent 设定任务范围，并参考 [cloud agent 最佳实践][cloud-agent-best-practices]。将它视为 AI 结对编程伙伴：分阶段工作、学习、试验并不断调整。加入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明及其对 Copilot 的指导作用。如果已完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的效果；如果还没完成，现在可以快速查看。分配任务前，先只读查看存储库中的说明文件，之后就能留意它们带来的影响。

在 GitHub Web UI 中打开以下文件，也可以在已启动的 codespace 中查看：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：留意 `applyTo` frontmatter，它将说明限定到 `**/*.test.ts` 文件。

下一节将 `Code lacks documentation` issue 分配给 cloud agent 时，请留意 pull request 中的 TSDoc 文档注释、TypeScript 约定和文件注释头。这些内容来自上述说明文件，稍后审查 PR 时还会再次提及。

## 为 Copilot cloud agent 设置开发环境

开发通常需要特定环境并运行一些设置脚本，以确保一切就绪。将任务分配给 Copilot 时也一样，它会像软件工程师一样工作。

Cloud agent 使用 [GitHub Actions][github-actions] 执行任务。可以通过 `.github/workflows/copilot-setup-steps.yml` 中配置的[专用设置工作流][setup-workflow]来自定义环境，让它能使用所需的开发工具和依赖项。此工作坊已预先配置好相关内容，包括 Node.js、项目依赖项、端到端测试所需的浏览器，以及单一 Astro 应用所需的迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 允许你从存储库的 "Actions" 选项卡测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 为这些步骤设置所需的最低权限。Copilot 会获得自己的令牌来执行操作。
    permissions:
      # 如果要在设置步骤中克隆存储库（例如安装依赖项），需要 `contents: read` 权限。如果未在设置步骤中克隆存储库，步骤完成后 Copilot 会自动为你克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现在使用 Astro + Drizzle/libSQL）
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

它看起来与其他 GitHub 工作流相同，但有几点值得注意：

- 其中只有一个名为 `copilot-setup-steps` 的作业。Copilot 开始处理 pull request 前，GitHub Actions 会运行此作业。
- `workflow_dispatch` 触发器允许你在存储库的 **Actions** 选项卡中手动运行工作流。这样可以先验证工作流，而不必等待 Copilot 启动它。

## 添加文档

虽然人人都知道文档很重要，但多数项目的信息要么已过时，要么完全缺失。这类技术债务经常得不到处理，会降低效率，也让维护代码库或引入新开发人员变得更困难。Copilot 擅长生成文档，因此很适合把这项工作分配给 Copilot cloud agent。它会在后台生成文档，后续练习再审查结果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

    ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开刚创建的 pull request，标题可能类似于 `[WIP]: Code lacks documentation`。如果列表中尚未显示新 PR，稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的方法。

13. 查看待办事项和 Copilot 准备完成的任务。
14. 向下滚动 pull request 时间线，查看 Copilot 已开始处理 issue 的更新。
15. 选择 **View session** 按钮。

    ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新窗口才能看到更新后的状态。

16. 浏览实时会话，观察 Copilot 如何探索代码、了解现状、暂停思考并决定计划，然后创建代码。

这通常需要几分钟。Copilot cloud agent 的主要目标之一是异步执行任务，让我们有时间处理其他工作。现在就利用这一点：再分配一个任务给 cloud agent，同时开始编写应用功能。

## 为游戏详情页添加相关游戏部分

GitHub Copilot cloud agent 的一大优势是可以拆分工作：你专注于一组任务，而它处理另一组。即使设计团队要求的相关游戏部分不会花太久，也可以把时间留给其他工作。现在将任务分配给 Copilot cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue** 打开新 issue 对话框。
4. 选择 **Blank issue**。
5. 将 **Title** 设置为 `Show related games on the game details page`。
6. 将 **Description** 设置为：

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. 选择 **Create** 创建 issue。
8. 在右侧选择 **Assign to Copilot** 打开分配对话框。

    ![将 issue 分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，你会在 issue 的首条评论旁看到一组 👀，表示 Copilot 已开始处理！

![Copilot 使用眼睛表情符号表示正在处理 issue](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在处理第二项请求。它的工作方式类似软件工程师，因此无需一直监控，等任务完成后再审查即可。现在继续了解自定义智能体。

## 总结和后续步骤

本课介绍了 [GitHub Copilot cloud agent][copilot-agents]。可以将 issue 分配给 cloud agent，让它异步处理技术债务、新功能，或代码框架迁移等任务。

本课介绍了以下概念：

- 自定义代码生成环境；
- 确保操作安全；
- 明确界定 issue 的范围；
- 将 issue 分配给 Copilot。

Cloud agent 正在后台工作，现在可以转而创建和使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并会使用之前模块中介绍的自定义说明。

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
