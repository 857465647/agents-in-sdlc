---
title: "练习 10 - 回顾与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用的自定义功能和更多资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已使用 GitHub Copilot CLI 完成 Tailspin Toys 的连续开发工作流。你：

- 准备了 Codespace、安装了 Copilot CLI、探索了项目并找到预置的筛选议题。
- 添加星级评分，在转发的浏览器中审查结果，并手动合并第一个拉取请求 (PR)。
- 从筛选议题开始，在计划模式中确定方案，使用自动驾驶模式实现，并在交互模式中审查。
- 使用自定义说明引导智能体，自定义现有的 `quality-checks` 技能，并通过它运行单元测试、lint 和类型检查。
- 添加 Playwright Model Context Protocol (MCP) 服务器，并在真实浏览器中体验筛选功能。
- 创建并选择质量保证 (QA) 自定义智能体，以评估需求、覆盖率、技能结果和浏览器证据。
- 审查完整的筛选更改，并授权 Agent Merge 合并筛选 PR。
- 探索用于管理上下文、模型、共享以及可选云端委派的斜杠命令。

## 交付内容

本工作坊包含两个 PR 里程碑，分别基于更新后的 `main` 创建分支：

1. **星级评分：** 在游戏卡片上显示现有 `starRating`，并明确标记未评分状态。
2. **筛选和质量工作流：** 实现筛选、更新说明并将其应用于功能、自定义 `quality-checks` 报告、创建 QA 配置文件，并添加相关测试。

从规划筛选功能到创建 PR 的过程中，你一直使用同一对话和分支。我们将相关工作放在一个 PR 中，以简化工作坊流程。

## 不同类型的验证

你通过自动化测试、自行检查浏览器，以及让 Copilot 通过 MCP 探索浏览器等方式检查代码。`quality-checks` 技能运行了单元测试、lint 和类型检查，并按新的格式报告结果。QA 智能体在创建 PR 前综合检查了这些结果、需求和测试覆盖率。

添加的测试应解决真实缺口；QA 运行后不需要新增测试也可能是正确结果。授权合并前，请审查代码和证据。更改后，应重新收集受影响的证据。

## 最佳实践

提供给 Copilot 的上下文和工具会影响它的工作方式。在本工作坊中，你更新了说明、自定义了技能、创建了 QA 配置文件，并配置了 MCP 服务器。可以在不同对话中重复使用这些自定义内容，并根据团队需求进行调整。说明用于制定标准，技能用于描述可重复任务，自定义智能体用于定义专门角色，而 MCP 服务器用于连接外部工具。请审查实际更改和工具结果，而不只是智能体的总结。

根据任务选择合适的**模式和模型**。使用**计划模式**先确定方案，使用**交互模式**跟进聚焦的更改，并对范围明确的任务使用**自动驾驶模式**。日常编辑可选择速度较快的模型，复杂工作则可选择能力更强的模型。

上下文仍与基础设施同样重要。清晰说明要构建*什么*、*为什么*要构建，以及*如何*构建，会显著影响结果。

## 更多探索

你已完成核心工作流。还可以了解一些 CLI 功能：

- 使用 `/review` 让代码审查智能体分析更改。
- 使用 `/rubber-duck` 讨论问题并获得不同视角。
- 使用 `/fleet` 并行协调相互独立的子任务。
- 使用 `/worktree` 隔离单独的任务。
- 使用 `/delegate` 将任务发送给 Copilot cloud agent。

## 后续步骤

提升任何工具使用能力的最佳方式就是持续实践！可以用它编写生产代码、兴趣项目代码，或实现一个构思已久却一直没动手的小应用。与团队分享经验，也向团队成员学习。还可以继续探索相关文档。

如果想从终端扩展 Tailspin Toys，请继续学习可选的 [Foundry Backer Concierge 系列课程][foundry]。如需比较其他环境，也可以浏览 [VS Code 工作坊][vscode]、[GitHub Copilot app 工作坊][app]或 [Copilot cloud agent 工作坊][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
