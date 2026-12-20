---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "检查或配置 Copilot CLI 中的 Playwright MCP，并在浏览器中探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

正如前面提到的，编写代码不仅仅是写代码。我们还需要处理数据和外部服务，并允许 Copilot 使用额外的自动化工具。MCP 服务器可以让 Copilot CLI 使用内置功能之外的更多工具和服务。

本课将：

- 了解 Model Context Protocol（MCP）及 Copilot CLI 如何使用它；
- 如果尚不可用，则添加 Playwright MCP 服务器；
- 请智能体操作浏览器并探索筛选功能。

## 场景

单元测试和端到端测试固然重要，但要验证 UI 更新，还需要实际与 UI 交互。希望 Copilot 能像用户一样使用正在开发的网站，进一步自动验证更改，并提高对功能符合预期的信心。

## 什么是 Model Context Protocol（MCP）？

[Model Context Protocol（MCP）][mcp-blog-post]让 AI 智能体能够与外部工具和服务通信。使用 MCP 后，AI 智能体可以实时访问最新信息，并代表你执行操作。

这些工具和资源通过 MCP 服务器访问。MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁，每个 MCP 服务器都提供一组智能体可以访问的工具和资源。

常见的 MCP 服务器包括：

- **[GitHub MCP Server][github-mcp]**：提供管理 GitHub 存储库、issue 和 pull request 的 API。
- **[Playwright MCP Server][playwright-mcp-server]**：使用 Playwright 提供浏览器自动化能力。

还有许多其他 MCP 服务器。GitHub 提供 [MCP 注册表][mcp-registry]，帮助发现并贡献生态系统资源。

> [!CAUTION]
> 应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前应审查源代码、验证发布者并考虑安全影响。

## 添加 Playwright MCP 服务器

如果 Copilot CLI 尚未配置 Playwright MCP 服务器，请添加它，让 Copilot 可以像用户一样与网站交互。

> [!NOTE]
> 如果 Copilot CLI 中已经配置了 Playwright MCP，请跳过这些设置步骤，直接继续下一节。

1. 返回 Codespace。
2. 在 Copilot CLI 中输入以下命令，打开添加 MCP 服务器的对话框：

   ```plaintext
   /mcp add
   ```

3. 输入服务器名称 `playwright`，然后按 <kbd>Tab</kbd>。
4. 按 <kbd>Enter</kbd> 确认服务器类型为 **STDIO**，然后按 <kbd>Tab</kbd>。
5. 在 **Command** 对话框中输入：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存新的 MCP 服务器。
7. 按 <kbd>Esc</kbd> 关闭 MCP 对话框。

## 请 Copilot 使用 Playwright 探索功能

之前你已手动确认功能按预期运行。现在使用 Copilot 中可用的 Playwright MCP 服务器完成同样的测试。

1. 使用以下提示，请 Copilot 使用 Playwright MCP 验证功能：

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常无需明确指定 MCP 服务器，Copilot 会自行判断。不过，明确指出应使用哪个服务器有助于保持结果一致，也可以节省一些 token。

2. 观察 Copilot 在浏览器中执行的各项步骤，确认功能是否正常。
3. 阅读报告并确认结果符合预期。

Copilot 会启动服务器，通过 Playwright 与网站交互，完成后停止服务器并提供报告。

## 总结和后续步骤

恭喜！你已使用 Playwright MCP 服务器，让 Copilot CLI 在真实浏览器中探索功能。本课中你：

- 了解了 Model Context Protocol（MCP）及 Copilot CLI 如何使用它；
- 在尚未配置时添加了 Playwright MCP 服务器；
- 请智能体操作浏览器并探索筛选功能。

接下来[创建 QA 自定义智能体][next-lesson]，将技能与浏览器工具结合起来，打造专用角色。

## 资源

- [MCP 是什么，为什么大家都在讨论？][mcp-blog-post]
- [Microsoft Playwright MCP 服务器][playwright-mcp-server]
- [向 Copilot CLI 添加 MCP 服务器][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/configure-copilot-cli/add-mcp-servers
