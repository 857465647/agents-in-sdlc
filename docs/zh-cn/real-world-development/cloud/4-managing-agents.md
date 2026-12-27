---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你让 Copilot cloud agent 执行了三项旨在改善用户体验和添加功能的任务。云端智能体虽然能够自主异步工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给云端智能体的任务，包括 GitHub.com 上的 [agents 页面][agents-page]。在这个任务控制中心中，可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务。你可以探索已执行的操作，也可以引导正在进行的会话。

本课程将：

- 浏览 agents 页面，监控云端智能体任务。
- 引导正在进行的会话，请求添加功能。

## 场景

将创建高对比度模式的任务分配给智能体后，团队意识到也可以同时添加浅色模式。既然已经在更新网站样式并添加切换功能，就可以顺便实现此功能。你将引导智能体同时添加浅色模式和高对比度模式。

## 查看 Copilot cloud agent 任务

查看分配给 Copilot cloud agent 的所有任务的当前状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。你应该能看到分配给 Copilot 的任务，包括：
   - 更新代码库文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，包括：
   - 从存储库检出代码。
   - 创建 Copilot 工作环境。
   - 设置 MCP 服务器。
   - 执行完成所分配任务的各项步骤。

> [!NOTE]
> 列出的具体步骤会因 Copilot 当前的工作状态和处理方式而异。

4. 还可以查看右侧显示的拉取请求 (PR) 面板，在其中查看 PR 和已更改的文件，以便进一步监控。

## 引导云端智能体

现在你已了解当前任务，可以在 Copilot 处理高对比度模式期间，让它同时添加浅色模式切换功能。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

   ![任务控制中心中的无障碍访问会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始工作。出现与以下内容相似的消息时，说明已经进入此阶段。
3. 在 **Steer active session while Copilot is working** 对话框中，添加以下提示：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents 页面上的云端智能体任务截图，突出显示“Steer active session while Copilot is working”对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 如何确认收到提示并将其加入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！它会在完成收到消息时正在执行的步骤后，将新请求纳入工作流程。

这仍然需要几分钟，正好可以稍作停顿，回顾目前学到和探索的内容。

## 总结和后续步骤

本课程介绍了 Copilot agents 页面，它是监控和引导 GitHub Copilot cloud agent 任务的中心位置。在这个任务控制中心中，可以跟踪所有活动中和已完成的任务、审查正在执行的工作，以及重定向正在进行的任务以调整范围或提供更多指导。

本课程中，你了解了以下内容：

- 使用任务控制中心和 agents 页面监控云端智能体任务。
- 重定向正在进行的会话，请求添加功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
