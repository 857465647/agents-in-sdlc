---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

在 agent mode 下，GitHub Copilot 会自主探索代码库、提出更改、编辑文件并运行命令。由于这些工作会在你的计算机上实时进行，VS Code 中的 Copilot Chat 会持续显示每次工具调用和文件编辑。你可以在编辑器中查看每项差异、接受或拒绝单项更改，并通过后续提示引导对话，调整或扩展工作，而无需离开编辑器。

本练习将：

- 实时监控无障碍访问智能体的工作。
- 审查并接受提议的文件编辑。
- 在会话进行中引导智能体，除了高对比度模式外，还添加浅色模式切换功能。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍访问自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了新要求：也为觉得默认主题太暗的用户添加浅色模式切换功能。你无需从头开始新对话，而是可以引导当前会话扩展工作范围。

## 监控 Copilot 的进度

Copilot Chat 视图会显示智能体执行的每一步，包括探索的文件、运行的命令和提出的编辑。每项文件编辑都会以内嵌差异形式显示，并提供 **Keep** / **Undo** 控件。

1. 返回练习 4 中使用的 Copilot Chat 视图。
2. 智能体工作期间，在聊天中滚动查看每次工具调用。你会看到文件读取、文件编辑，以及它请求运行的终端命令。
3. 智能体提出文件编辑时，差异会以内嵌形式显示：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 也可以打开聊天顶部的 **Files changed** 指示器，查看智能体在此会话中修改的全部文件。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式的实现。最后会看到一条总结更改内容的消息。

## 引导智能体添加浅色模式

现在高对比度模式已实现，可以继续在同一对话中添加浅色模式切换功能。由于继续使用同一聊天会话，智能体会保留前面工作的上下文，包括修改过的组件、使用的样式方式和设置的本地存储模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会继续先前的工作，探索已完成的更改并提出浅色模式的补充方案。
3. 和高对比度模式一样，逐项审查新编辑，并使用 **Keep** 或 **Undo**。
4. 如果智能体的实现方向不符合预期（例如试图以你不喜欢的方式重构切换 UI），可以使用聊天输入框旁的 **Stop** 按钮停止它，再发送说明更清晰的后续提示。

> [!TIP]
> 引导正在进行的会话比从头开始更快。可以使用后续提示要求调整（“简化 CSS，改用 CSS 变量而不是重复选择器”）、纠正方向（“不要再添加第三个切换控件，将浅色模式整合到现有设置面板中”）或扩展范围（“为两个切换控件添加键盘快捷键”）。

## 审查工作文件集

提交工作前，快速检查智能体修改的所有内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查所有已更改文件。你应该会看到 Astro 组件、样式和相关测试的更新。
3. 打开几个已更改的文件并查看差异。确认其中体现了自定义智能体要求的无障碍模式，包括 ARIA 属性、键盘导航、语义化 HTML，以及通过本地存储持久化设置。
4. 确认无误后，在 Source Control 面板中暂存并提交更改。下一课会发布这些更改。

## 总结和后续步骤

你已使用 Copilot Chat agent mode 监控并引导正在进行的会话：逐项审查文件编辑、接受或拒绝更改，并发送后续提示扩展工作，同时保留现有上下文。

本练习中，你了解了以下内容：

- 实时监控智能体的工作。
- 接受或拒绝单项文件编辑。
- 使用后续提示引导正在进行的会话。

在[下一课][next-lesson]中，你将通过拉取请求发布无障碍功能，并审查本实验中本地自定义智能体生成的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用 agent mode][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
