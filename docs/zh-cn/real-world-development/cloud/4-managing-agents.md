---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两节练习中，你让 Copilot cloud agent 承担了三项改进用户体验和添加功能的任务。Cloud agent 虽然可以异步自主工作，但监控任务仍然很重要。

GitHub 提供多种工具来管理分配给 cloud agent 的任务，包括 [GitHub.com 上的智能体页面][agents-page]。在这个任务控制中心，可以查看所有带有未关闭 pull request（PR）的智能体任务，了解已执行的操作，还可以引导正在进行的会话。

本课将：

- 浏览智能体页面，监控 cloud agent 任务；
- 引导正在进行的会话，为其追加功能要求。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也可以顺便添加浅色模式。由于已经在更新网站样式并加入切换功能，因此增加浅色模式很合理。现在需要引导智能体，同时实现浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的任务当前状态：

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表应包含已分配给 Copilot 的任务，例如：
   - 更新代码文档；
   - 生成修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的工作，例如：
   - 从存储库检出代码；
   - 为 Copilot 创建环境；
   - 设置 MCP 服务器；
   - 执行完成分配任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会根据 Copilot 当前的工作状态和处理方式而有所不同。

4. 还要查看右侧显示的 pull request 面板，可以借此监控 PR 和变更文件。

## 引导 cloud agent

现在已经了解当前任务，可以要求 Copilot 在实现高对比度模式时也加入浅色模式。

1. 选择实现高对比度模式的会话。会话标题取决于 Copilot 使用的名称和当前工作状态。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到设置完成并开始执行任务。届时会看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的云端智能体任务，突出显示 Steer active session while copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。发送消息时，它正在进行的步骤完成后，就会把新要求纳入工作流程。

这通常需要几分钟。可以利用这段时间回顾到目前为止学到的内容。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，它是监控和引导 GitHub Copilot cloud agent 任务的中心位置。在这里可以跟踪所有进行中和已完成的任务、审查工作，也可以重定向进行中的任务以调整范围或补充指导。

本课介绍了以下概念：

- 使用任务控制中心和智能体页面监控 cloud agent 任务；
- 重定向正在进行的会话以请求添加功能。

Copilot 正在完成无障碍功能。接下来[迭代改进 Copilot 创建的 pull request][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
