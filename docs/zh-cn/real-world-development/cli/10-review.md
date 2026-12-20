---
title: "第 10 课 - 总结和后续步骤"
description: "回顾 Copilot CLI 工作流程、两个 pull request、可复用的自定义项和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在 Tailspin Toys 的完整工作流程中使用 GitHub Copilot CLI。你：

- 准备了 Codespace、安装 Copilot CLI、探索项目并找到预置的筛选 issue；
- 添加了星级评分，在转发浏览器中检查结果，并手动合并第一个 pull request（PR）；
- 从筛选 issue 开始，在 Plan 模式下确定方案，在 Autopilot 模式下实现，并在 Interactive 模式下审查；
- 使用自定义说明指导智能体，然后自定义现有 `quality-checks` 技能，并用它运行单元测试、lint 和类型检查；
- 添加 Playwright Model Context Protocol（MCP）服务器，并用它在真实浏览器中探索筛选功能；
- 创建并选择质量保障（QA）自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据；
- 审查完整的筛选更改，并授权 Agent Merge 合并筛选 PR；
- 探索了用于管理上下文、模型、共享会话和可选云端委派的斜杠命令。

## 发布的内容

本工作坊有两个 PR 阶段，每个阶段都基于更新后的 `main` 使用单独分支：

1. **星级评分：** 在游戏卡片上显示现有的 `starRating` 和明确的未评分状态。
2. **筛选和质量工作流程：** 实现筛选、更新说明并将其应用到功能、定制 `quality-checks` 报告、创建 QA 配置文件并包含相关测试。

从规划筛选功能到创建 PR，你始终使用同一个对话和分支。为了简化本工作坊，我们把这些工作合并到一个 PR 中。

## 不同类型的验证

你通过多种方式检查代码：自动化测试、亲自查看浏览器，以及通过 MCP 让 Copilot 在浏览器中探索功能。`quality-checks` 技能运行单元测试、lint 和类型检查，并按新格式报告结果。QA 智能体在 PR 之前汇总这些结果，并审查需求和测试覆盖率。

添加的测试应弥补实际缺口；QA 运行后确认无需添加测试也可能是正确结果。授权合并前，应审查代码和证据；代码发生变化后，记得更新相关证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作。在本工作坊中，你更新了说明、自定义技能、创建 QA 配置文件并配置 MCP 服务器。可以在不同对话中复用这些自定义项，并根据团队需求调整。说明定义标准，技能描述可重复任务，自定义智能体定义专家角色，MCP 服务器连接外部工具。应审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用 **Plan** 在编码前规划方案，使用 **Interactive** 参与专注的更改过程，使用 **Autopilot** 处理范围明确的任务。常规编辑可选速度较快的模型，复杂工作则可选能力更强的模型。

上下文仍与基础设施同样重要。清晰说明要构建*什么*、*为什么*构建以及*如何*实现，会显著影响输出。

## 进一步探索

你已完成核心工作流程。还可以了解一些 CLI 功能：

- 使用 `/review` 请求代码审查智能体分析更改；
- 使用 `/rubber-duck` 讨论问题并获得另一种观点；
- 使用 `/fleet` 并行协调相互独立的子任务；
- 使用 `/worktree` 隔离单独任务；
- 使用 `/delegate` 将任务发送给 Copilot cloud agent。

## 后续步骤

提升工具使用能力的最佳方法就是持续使用它！可以用它编写生产代码、兴趣项目，或者多年来一直想构建却还没开始的小应用。与团队分享经验，也向团队成员学习。别忘了继续阅读文档。

如果想从终端继续扩展 Tailspin Toys，可以选学 [Foundry Backer Concierge 系列][foundry]。若要比较其他工作环境，可以探索 [VS Code 工作坊][vscode]、[GitHub Copilot 应用工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理 pull request][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
