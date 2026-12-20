---
title: "第 9 课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话和可选云端委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

和其他优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令。这些命令可以访问高级功能、幕后信息和其他配置选项。你已经使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr` 等命令，现在再探索几个实用命令。

本课将：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文；
- 使用 `/model` 浏览可用模型；
- 了解 `/share` 如何导出或共享会话；
- 探索用于并行工作、工作树以及委派任务给 cloud agent 的可选命令。

## 场景

核心 CLI 工作流程已经完成。现在了解其他能力，包括管理上下文、切换模型、共享会话，以及选择是否将工作委派给 [Copilot cloud agent][about-cloud-agent]。

## 探索 Copilot CLI 上下文

处理规模较大或较复杂的任务时，可能会接近模型的最大上下文窗口。Copilot CLI 会在需要时自动压缩对话，也可以使用斜杠命令自行查看或压缩上下文。

1. 返回 Codespace，并在尚未启动 Copilot CLI 时，从存储库根目录启动它。
2. 输入：

   ```plaintext
   /context
   ```

3. 查看模型、当前 token 用量，以及上下文在系统说明、工具、消息和剩余空间之间的分配情况。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context` 并比较结果。如果对话本来就很短，变化可能不明显。

> [!NOTE]
> Copilot CLI 会在上下文窗口接近容量上限时自动压缩内容。想自行决定压缩时机时可以使用 `/compact`。如果要切换到无关任务并开始全新对话，可以使用 `/clear` 或 `/new`。

## 选择模型

不同模型各有优势，开发人员也可能有不同偏好。Copilot CLI 可以列出模型并允许你选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及其用量信息。
3. 保留当前模型、选择其他模型，或按 <kbd>Esc</kbd> 关闭列表。

## 共享会话

与团队协作并分享经验，可以帮助大家更好地使用 AI 工具。`/share` 命令可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接，或发布为 GitHub gist。

1. 输入 `/help`，查看当前安装版本中 `/share` 的选项。
2. 如果要共享本次会话，选择合适的目标，例如使用 `/share file` 导出本地 Markdown 文件。
3. 将导出内容发送给他人或发布之前，先检查文件。会话导出内容可能包含提示、回复和项目详情。

发布链接或 gist 是可选操作。不要发布团队并未打算共享的存储库内容或对话内容。

## 可选：扩展或委派工作

核心工作坊内容已完成。Copilot CLI 还为较大型任务提供了以下命令：

- `/fleet` 可以将相互独立的子任务分配给多个子智能体并行执行；
- `/worktree` 可以为单独任务创建隔离的 Git 工作树；
- `/delegate` 可以将任务发送给 Copilot cloud agent，由它异步工作并可能创建 pull request。

这些命令可能会创建其他工作树或远程工作，因此是可选内容。试用前先创建一个范围明确的新任务，并通过正常工作流程审查结果。若要深入了解异步智能体工作方式，可以继续学习 [cloud agent 工作坊][cloud-workshop]。

## 总结和后续步骤

Copilot CLI 斜杠命令可以用于配置 CLI、共享会话和查看幕后工作。本课中你：

- 使用 `/context` 和 `/compact` 了解 Copilot 如何管理对话上下文；
- 使用 `/model` 浏览可用模型；
- 了解 `/share` 如何导出或共享会话；
- 探索了用于并行工作、工作树和 cloud agent 委派的可选命令。

Copilot CLI 还有更多斜杠命令等待探索！接下来[回顾所学内容][next-lesson]，并了解后续学习方式。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 中的上下文管理][context-management]
- [关于 Copilot cloud agent][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
