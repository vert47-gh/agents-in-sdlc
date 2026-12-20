---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你与 GitHub Copilot 一起完成了多项任务，以改进用户体验并添加功能：为代码添加文档、构建供设计团队迭代的相关游戏功能，以及实现包含高对比度和浅色模式切换的无障碍功能。现在审查代码变更，必要时向 Copilot 提供反馈，进一步改进结果。

### 场景

正如前面多次强调的那样，生成式 AI 不会改变软件设计和 DevOps 的基本原则。始终需要审查生成的代码，并遵循正常的 DevOps 流程。现在先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能提出的变更，然后再为团队启用审查。

## 安全和 GitHub Copilot cloud agent

Copilot cloud agent 会在异步且无人监督的情况下执行任务，因此系统设置了一些安全限制：

- Copilot 只能读取存储库，并且只对用于编写代码的分支具有写入权限。
- Cloud agent 在 GitHub Actions 中运行，使用单独的临时环境。
- 任何 GitHub Actions 工作流都必须由人工批准后才能运行。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，包括 MCP 服务器。

## 审查生成的文档

先查看 GitHub Copilot cloud agent 创建的第一个 pull request（PR），其中为代码添加了文档。通过 GitHub.com 上的标准 PR 界面审查它。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限地访问外部资源，包括外部 MCP 服务器。可以选择[自定义或禁用 Copilot cloud agent 的防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests** 查看 pull request 列表。
3. 打开标题类似 **Add missing documentation** 的 pull request。

> [!NOTE]
> 如果 Copilot 仍在处理任务，pull request 标题会带有 **[WIP]**。此时先等待 Copilot 完成工作，可能需要几分钟。

4. 准备好后，选择 **Files changed** 选项卡并审查变更。

    ![Files changed 选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新生成的代码，包括 TSDoc 文档注释和其他文档。实际变更会有所不同。审查时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头；这些要求来自练习 2 开始时查看的自定义说明文件。
6. 确认变更合理后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会在 pull request 的检查区域中排队。如果一切正常，单一 Astro 应用的项目检查将通过。此过程可能需要几分钟。

## 请求 GitHub Copilot 修改

与 Copilot 协作并非单向过程。你可以像提及团队成员一样，在 pull request 评论或代码行内评论中提及 Copilot。Copilot 会读取评论，并启动新会话处理要求。由于结果具有非确定性，这里无法提供固定提示文本。可以要求 Copilot：

- 在每个代码文件顶部添加简要说明文件用途的注释头；
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释；
- 创建 README，介绍 Astro 应用结构。

1. 添加一条评论，请求修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的建议，也可以提出其他文档方面的要求。
2. 选择 **View Session**，观察 Copilot 启动新会话并执行更新。
3. 选择 **Back to pull request** 返回 pull request。
4. Copilot 完成修改后，pull request 中应出现新的提交。
5. 选择 **Files changed** 选项卡审查变更。

可以继续迭代，直到满意为止。完成后，可以将 PR 从草稿转换为准备审查状态，然后合并。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

返回 Copilot 为“在游戏详情页显示相关游戏” issue 创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Show related games on the game details page** 的 PR。
4. 选择 **Files changed** 选项卡并审查生成的代码。
5. 确认变更合理后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有等待批准的工作流。
7. 如果有，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. 工作流会在 pull request 的检查区域中排队。如果一切正常，单一 Astro 应用的项目检查将通过，可能需要几分钟。
9. **可选：** 可以在 Codespace 中切换到此分支，手动测试相关游戏功能。打开 Codespace 终端，并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已经实现了相关游戏功能。和之前一样，可以通过迭代继续请求更新，例如调整显示的相关游戏数量，或要求添加文件注释头和 TSDoc 文档注释（请记住，分配此任务时还没有更新自定义说明）。在 **Conversation** 选项卡中添加评论即可提出要求，Copilot 会据此启动新会话。

## 审查无障碍功能

最后，审查通过无障碍自定义智能体实现的功能。此 PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 在任务控制中心追加的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 打开标题类似 **Add high contrast mode to website** 的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，pull request 标题会带有 **[WIP]**。此时先等待 Copilot 完成，可能需要几分钟。

4. 选择 **Files changed** 选项卡并审查生成的代码。
5. 审查实现时重点查看：
   - 用于切换模式的 UI 组件；
   - 用于保存用户偏好的本地存储；
   - 高对比度和浅色模式对应的 CSS 或样式变更；
   - 无障碍属性（ARIA 标签、键盘导航等）；
   - 管理模式切换的 JavaScript/TypeScript 代码。
6. 确认变更合理后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流。
8. 如果有，选择 **Approve and run workflows**。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. 工作流会在 pull request 的检查区域中排队。如果一切正常，单一 Astro 应用的项目检查将通过，可能需要几分钟。
10. **可选：** 可以在 Codespace 中切换到此分支，手动测试无障碍功能。打开 Codespace 终端，运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用，在浏览器中测试高对比度和浅色模式切换，并确认页面重新加载后仍会保留所选模式。

请注意，无障碍自定义智能体如何帮助 Copilot 根据无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进点，可以像前面一样在评论中提及 **@copilot** 并请求更新。

## 可选练习——继续委派任务

Cloud agent 最适合处理真实积压工作，让你可以把注意力放在其他事情上。可以创建几个 issue 并分配给 Copilot，以养成这种工作习惯。例如：

- 在游戏详情页创建支持者兴趣表单；
- 为游戏列表页实现分页；
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成 Cloud agent 工作环境的练习。在这些课程中，你：

- **检查了存储库自带的自定义说明文件**，以便之后观察它们对 cloud agent 输出的影响；
- **将 issue 分配给 Copilot cloud agent**，并观察它如何设置环境、制定计划并异步执行任务；
- **创建并使用自定义智能体**实现无障碍功能，添加高对比度和浅色模式切换；
- **使用 Copilot 智能体页面作为任务控制中心**，监控并引导无障碍会话；
- **审查并迭代 Copilot 的 pull request**，通过提及 `@copilot` 请求修改并批准工作流。

## 复习和后续步骤

你已完成 Cloud agent 工作环境。其他工作环境可以补充本次练习的内容：

- 🖥️ **[VS Code 工作环境](../../vscode/)**——在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 工作环境](../../cli/)**——从终端交付两项经过审查的变更，使用 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` cloud agent 桥接。

在自己的存储库中，还可以尝试：

- 将重构或测试覆盖率 issue 分配给 cloud agent；
- 为其他领域创建自定义智能体；
- 为不同技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot cloud agent 设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot cloud agent 防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
