---
title: "练习 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

许多组织都面临技术债务问题，例如未解决的安全问题、需要更新的旧代码，或因缺少实施时间而长期搁置的功能请求。GitHub Copilot cloud agent 可以自主执行更新代码、添加功能等任务。智能体完成工作后，会创建一个草稿 PR，供开发者审查。这样可以把繁琐的任务交给智能体，加快开发流程，让开发者专注于更重要的工作。

本练习将探索 Copilot cloud agent 的以下方面：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

## 场景

Tailspin Toys 有一些需要处理的技术债务。最初受雇开发网站的承包商没有留下完善的文档——实际上，项目完全缺少文档。团队希望先为应用中所有导出的函数添加 TSDoc 文档注释。

此外，设计团队已准备好改进游戏发现体验。他们希望在每款游戏的详情页中显示相关游戏，也就是同类别的其他游戏，方便用户继续浏览。他们暂时不需要完善的实现，只想先获得可用于用户体验验收测试的内容。目前这项工作会造成阻塞，但优先级更高的议题还需要先处理。

这两项工作都可能因为其他任务而被搁置，非常适合交给 Copilot cloud agent。云端智能体可以异步处理这些任务，让开发者继续完成其他工作，稍后再回来审查 Copilot 的结果。

## 认识 GitHub Copilot cloud agent

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以像人类开发者一样在后台执行任务。你可以通过多种方式安排工作，例如[将 GitHub 议题分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)。分配后，Copilot 会创建草稿拉取请求以跟踪进度，设置环境并开始处理任务。任务进行期间或完成后，你都可以查看 Copilot 会话。建议方案准备好供你审查时，Copilot 会在拉取请求中提及你。

## 明确界定任务范围的重要性

GitHub Copilot 并没有什么魔法——使用它并不能跳过思考过程。即使看似简单的操作，深入分析后也可能很复杂，因此[为 Copilot cloud agent 明确任务范围][cloud-agent-best-practices]很重要。应将它视为 AI 结对程序员：分阶段开展工作，在实践中学习、试验并不断调整。引入生成式 AI 并不会改变软件开发的基本原则。

## 本存储库中的自定义说明

前面的练习介绍了自定义说明及其如何引导 Copilot。如果已经完成自定义说明练习，就会看到 `.github/copilot-instructions.md` 的实际效果；如果还没有完成，现在可以快速查看。在将工作分配给 Copilot cloud agent 前，只读浏览存储库中的说明文件，稍后便能留意它们产生的影响。

在 GitHub Web UI 中打开存储库的以下文件；如果已有 Codespace，也可以在其中打开：

- `.github/copilot-instructions.md`：查看 **Code standards** 部分，尤其是 TypeScript 约定和 TSDoc 文档注释要求。
- `.github/instructions/unit-tests.instructions.md`：注意 `applyTo` frontmatter 如何将说明限定到 `**/*.test.ts` 文件。

下一部分中，将 **Code lacks documentation** 议题分配给云端智能体。查看它生成的拉取请求时，留意 TSDoc 文档注释、TypeScript 约定和文件注释头；这些要求都来自上述说明文件。稍后的练习还会在审查 PR 时再次介绍这一点。

## 为 Copilot cloud agent 设置开发环境

无论由谁编写代码，通常都需要特定环境和一些设置脚本，确保环境正常。这同样适用于 Copilot，它也会像软件工程师 (SWE) 一样执行任务。

Copilot cloud agent 使用 [GitHub Actions][github-actions] 环境完成工作。可以在 `.github/workflows/copilot-setup-steps.yml` 中创建并配置[专用设置工作流][setup-workflow]，在它开始工作前运行。这样可以为它提供所需的开发工具和依赖项。本实验已提前配置该工作流，以便顺利完成练习并提供学习机会。工作流会为单个 Astro 应用安装 Node.js、项目依赖项、端到端测试所需的浏览器，以及已迁移并填充数据的 SQLite 数据库：

```yaml
name: "Copilot Setup Steps"

# 用于在存储库的“Actions”选项卡中测试设置步骤
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 将权限设置为步骤所需的最低权限。Copilot 会获得独立令牌来执行自己的操作。
    permissions:
      # 如果设置步骤需要克隆存储库（例如安装依赖项），则需要 `contents: read` 权限。如果设置步骤不克隆存储库，工作流完成后 Copilot 会自动克隆。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # 前端/应用设置 - Node.js（整个应用现为 Astro + Drizzle/libSQL）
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

      # 迁移并填充本地 SQLite 数据库，为构建和测试准备数据。
      - name: Set up the database
        run: npm run db:setup
```

该文件看起来与其他 GitHub 工作流文件类似，但有几个要点值得注意：

- 文件中只有一个名为 `copilot-setup-steps` 的作业。在 Copilot 开始处理拉取请求前，GitHub Actions 会运行此作业。
- 注意 `workflow_dispatch` 触发器。它允许你从存储库的 **Actions** 选项卡手动运行工作流，以便测试工作流是否成功，而不用等待 Copilot 运行。

## 添加文档

人人都知道文档的重要性，但大多数项目的文档要么过时，要么完全缺失。这类技术债务经常得不到处理，降低工作效率，也增加维护代码库或帮助新开发者加入团队的难度。Copilot 擅长创建文档，因此很适合将此议题分配给 Copilot cloud agent。它会在后台生成所需文档；稍后的练习中，你会回来审查结果。

1. 在新的浏览器选项卡中打开 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新建议题对话框。
4. 选择 **Blank issue**，创建空白议题。
5. 将 **Title** 设置为 `Code lacks documentation`。
6. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。
10. 选择 **Pull Requests** 选项卡。
11. 打开新生成的拉取请求 (PR)，标题类似 `[WIP]: Code lacks documentation`。如果列表中没有出现新 PR，请稍等片刻并刷新浏览器。
12. 几分钟后，Copilot 应会创建待办事项列表。

> [!NOTE]
> Copilot 的待办事项列表可能需要几分钟才会出现在 PR 中。Copilot 正在创建环境（运行前面介绍的工作流）、分析项目并确定解决问题的最佳方式。

13. 查看列表及其准备完成的任务。
14. 在拉取请求的时间线中向下滚动，应该能看到 Copilot 已开始处理议题的更新。
15. 选择 **View session** 按钮。

   ![Copilot 会话视图](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 可能需要刷新页面才能看到更新后的状态指示器。

16. 查看实时会话，了解 Copilot 如何解决问题，包括探索代码并了解现状、暂停思考并制定合适方案，以及编写代码。

这可能需要几分钟。Copilot cloud agent 的一个主要目标是异步执行任务，让我们专注于其他工作。接下来就利用这一功能，再分配一个任务给 Copilot cloud agent，然后转而为应用编写功能代码。

## 为游戏详情页添加相关游戏部分

如前所述，GitHub Copilot cloud agent 的一项重要优势是可以拆分工作：你可以专注于一组任务，同时让它处理另一组任务。为设计团队添加相关游戏部分可能不需要很长时间，但这段时间仍可以用来处理其他工作。现在将此任务分配给 Copilot cloud agent。

1. 返回 github.com 上的存储库。
2. 选择 **Issues** 选项卡。
3. 选择 **New issue**，打开新建议题对话框。
4. 选择 **Blank issue**，使用空白模板。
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

7. 选择 **Create** 创建议题。
8. 在右侧选择 **Assign to Copilot**，打开分配对话框。

   ![将议题分配给 Copilot](../../../_images/shared-assign-copilot.png)

9. 选择 **Assign**。

稍后，议题的第一条评论下方会出现一组 👀，表示 Copilot 已开始处理任务！

![Copilot 使用眼睛表情符号表示正在处理议题](../../../_images/ex4-issue-eyes-emoji.png)

Copilot 正在认真处理第二项请求！Copilot cloud agent 的工作方式类似软件工程师，因此无需持续监控；任务完成后再审查即可。现在可以开始了解如何创建和使用自定义智能体。

## 总结和后续步骤

本课程介绍了 [GitHub Copilot cloud agent][copilot-agents]。使用云端智能体时，可以将议题分配给 Copilot，让它异步处理。你可以让 Copilot 处理技术债务、创建新功能，或协助将代码迁移到其他框架。

本课程中，你了解了以下内容：

- 自定义代码生成环境。
- 确保安全地执行操作。
- 了解清晰界定议题范围的重要性。
- 将议题分配给 Copilot。

Copilot cloud agent 正在后台处理任务，现在可以转而创建并使用自定义智能体。[Copilot cloud agent 也可以使用 MCP 服务器][cloud-agent-mcp]，并且可以使用前面模块介绍的自定义说明。

## 资源

- [关于 Copilot cloud agent][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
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
