---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建结合 issue 需求、quality-checks 技能和 Playwright MCP 的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks` 技能运行自动检查，并通过 Playwright MCP 在浏览器中查看筛选体验。现在将这些能力整合到自定义智能体中，创建清晰且可复用的 QA 流程。

本课将：

- 了解自定义智能体如何与说明、技能和 MCP 工具协作；
- 创建并检查可复用的质量保障配置文件；
- 选择 QA 智能体，并根据筛选 issue 审查其发现。

## 场景

Tailspin Toys 希望在创建 pull request（PR）前，一致地检查需求、代码质量、自动化检查、测试覆盖率和浏览器行为。自定义智能体可以协调 QA 流程，并生成可复用的报告。

## 什么是自定义智能体？

自定义智能体是通过 Markdown 配置文件定义的 Copilot 专用版本。配置文件说明智能体的用途、指令和可用工具。本工作坊将在 `.github/agents/qa.agent.md` 中定义 QA 角色，并在 Copilot CLI 中选择它。

之前使用的自定义方式各有不同用途：存储库说明描述团队标准；`quality-checks` 技能封装可重复执行的检查；Playwright MCP 提供浏览器工具；QA 配置文件则指导 Copilot 如何使用这些能力评估需求并报告发现。它不会取代这些能力，也不需要开启另一个对话。

## 创建 QA 配置文件

创建功能 PR 前，请 Copilot 创建一个可复用的 QA 配置文件。它将定义 QA 执行的检查及必须遵守的边界。

1. 返回 Codespace，确认筛选功能对话处于 Interactive 模式。
2. 请默认智能体创建新的自定义智能体：

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## 检查配置文件

使用新智能体前，先检查其配置，确认 Copilot 捕获了预期的 QA 流程和边界。这可以避免你只想验证功能时，智能体却修改了实现。

1. 输入 `/diff` 并打开 `.github/agents/qa.agent.md`。
2. 查看 frontmatter。`description` 为必填项；`name` 是可选项，但添加后可以为智能体设置清晰的显示名称。
3. 阅读配置文件说明，确认 QA 会从需求出发、遵循存储库说明、运行 `quality-checks` 技能并使用 Playwright MCP。
4. 确认 QA 会提供支持性证据，在修改实现代码前先征求同意，并且不会提交更改或创建 pull request。
5. 如果生成的配置文件缺少任何职责或边界，请在继续前要求默认智能体修订。

## 根据 issue 运行 QA

Copilot CLI 会在对话启动时载入项目智能体。创建配置文件后，恢复同一个筛选功能对话并选择 QA，这样它就能使用已有的 issue 和规划决策。

1. 使用以下提示启用智能体：

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 由于刚刚创建了智能体，它可能不会显示在可用智能体列表中，但仍然可以使用上面的命令激活。

2. 使用以下提示，请 QA 智能体审查功能：

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA 智能体将开始工作。
4. 完成后阅读它提供的报告。

## 总结和后续步骤

你已为工作流程添加可复用的专家角色，并审查其工作。本课中你：

- 了解了自定义智能体如何与说明、技能和 MCP 工具协作；
- 创建并检查了可复用的质量保障配置文件；
- 选择 QA 智能体，并根据筛选 issue 审查了它的发现。

现在，功能实现、技能更新、QA 配置文件、测试和验证报告都已准备好供审查。下一步将[汇总这些内容并创建功能 PR，再使用 Agent Merge][next-lesson]。

## 资源

- [为 Copilot CLI 创建自定义智能体][create-agents]
- [自定义智能体配置][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
