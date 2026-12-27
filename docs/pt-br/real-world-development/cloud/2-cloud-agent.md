---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Muitas organizações têm dificuldades com dívida técnica: problemas de segurança não resolvidos, código legado que precisa de atualização ou recursos que permanecem no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao terminar, ele abre um pull request de rascunho para revisão humana, permitindo que a equipe delegue tarefas demoradas e se concentre em trabalhos prioritários.

Neste exercício, você vai explorar:

- como personalizar o ambiente de geração de código.
- como garantir que as operações sejam feitas com segurança.
- a importância de issues com escopo claro.
- como atribuir issues ao Copilot.

## Cenário

A Tailspin Toys tem dívida técnica que precisa ser tratada. As pessoas terceirizadas que criaram a primeira versão do site deixaram a documentação em mau estado: ela está completamente ausente. Como primeiro passo, a equipe quer comentários TSDoc em todas as funções exportadas do aplicativo.

A equipe de design também quer melhorar a descoberta de jogos. A página de detalhes deve mostrar outros títulos da mesma categoria para que as pessoas continuem navegando. A equipe ainda não precisa de uma implementação refinada; quer algo que possa usar para testar a experiência de aceitação. Embora isso seja um bloqueio, outras issues têm prioridade maior.

Essas tarefas podem ser adiadas com facilidade e são boas candidatas para o agente de nuvem. Ele trabalha de forma assíncrona enquanto a pessoa desenvolvedora cuida de outras tarefas e, depois, revisa o resultado.

## Conhecer o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot][copilot-agents] executa tarefas em segundo plano, de maneira semelhante a uma pessoa desenvolvedora. Você pode, por exemplo, [atribuir uma issue do GitHub ao Copilot][assign-issue]. Depois da atribuição, o Copilot cria um pull request de rascunho para acompanhar o progresso, configura o ambiente e começa a tarefa. Você pode inspecionar a sessão durante a execução ou depois da conclusão. Quando a solução estiver pronta para revisão, o Copilot mencionará você no pull request.

## A importância de instruções com escopo definido

O GitHub Copilot não elimina a necessidade de pensar. Até tarefas aparentemente simples podem ter complexidades. [Defina o escopo das tarefas com cuidado][cloud-agent-best-practices] e trate o Copilot como uma pessoa parceira de programação baseada em IA: trabalhe por etapas, aprenda, experimente e ajuste. Os fundamentos do desenvolvimento de software continuam os mesmos.

## Instruções personalizadas neste repositório

Antes de atribuir trabalho ao agente de nuvem, examine os arquivos de instruções incluídos no repositório:

- `.github/copilot-instructions.md`: revise **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que associa as instruções a arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, observe no pull request os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentários indicados por essas instruções.

## Configurar o ambiente de desenvolvimento do agente de nuvem

Criar código normalmente exige um ambiente específico e scripts de configuração para garantir que tudo esteja pronto. O mesmo vale quando você atribui uma tarefa ao Copilot, que trabalha de maneira semelhante a uma pessoa engenheira de software.

O agente de nuvem usa [GitHub Actions][github-actions] para configurar o ambiente. Você pode personalizá-lo com um fluxo de trabalho especial, `.github/workflows/copilot-setup-steps.yml`, executado antes do início do trabalho. Isso dá ao agente acesso às ferramentas e dependências necessárias. O arquivo deste laboratório já está configurado para instalar Node.js e dependências, baixar navegadores para testes de ponta a ponta e migrar e preencher o banco SQLite local do aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração pela guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões mínimas necessárias para *suas etapas*. O Copilot receberá um token próprio para as operações dele.
    permissions:
      # Para clonar o repositório durante a configuração, por exemplo, para instalar dependências, você precisará da permissão `contents: read`. Caso contrário, o Copilot fará isso automaticamente após a conclusão das etapas.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      # Configuração do frontend/aplicativo - Node.js (todo o aplicativo agora usa Astro + Drizzle/libSQL)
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
      # Migra e preenche o banco de dados SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

O arquivo segue o formato de outros fluxos do GitHub Actions, mas contém alguns detalhes importantes:

- Há um único job, `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar o pull request.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente na guia **Actions**, para confirmar que funciona sem aguardar uma tarefa do Copilot.

## Adicionar documentação

A documentação costuma ficar desatualizada ou inexistente, criando dívida técnica que reduz a produtividade e dificulta a manutenção. O Copilot pode ajudar a gerar documentação.

1. Em uma nova guia, acesse seu repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir o diálogo de criação.
4. Selecione **Blank issue**.
5. Defina o campo **Title** como `Code lacks documentation`.
6. Defina o campo **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create** para abrir a issue.
8. No lado direito, selecione **Assign to Copilot** para abrir o diálogo de atribuição.

![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.
10. Selecione a guia **Pull Requests**.
11. Abra o novo pull request (PR), com título semelhante a `[WIP]: Code lacks documentation`. Se o PR ainda não aparecer, aguarde um ou dois minutos e atualize a janela.
12. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> A lista pode levar alguns minutos para aparecer no PR enquanto o Copilot configura o ambiente com o fluxo descrito anteriormente, analisa o projeto e escolhe uma abordagem.

13. Revise a lista e as tarefas que o Copilot pretende concluir.
14. Role a linha do tempo do PR e observe a atualização que indica que o Copilot começou a trabalhar na issue.
15. Selecione **View session**.

![Detalhes da atribuição do Copilot](../../../_images/ex4-assign-copilot-details.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

16. Percorra a sessão em andamento e observe como o Copilot explora o código, entende o estado do projeto, pausa para escolher uma abordagem e cria código.

## Atribuir uma seção de jogos relacionados

Esse trabalho pode levar alguns minutos. Uma vantagem importante do agente de nuvem é executar tarefas de forma assíncrona, liberando você para trabalhar em outras coisas. Enquanto ele cuida da documentação, atribua outra tarefa e depois volte a desenvolver o aplicativo.

Uma das vantagens do agente de nuvem é dividir o trabalho: enquanto você cuida de uma tarefa, ele pode trabalhar em outra. Vamos delegar à equipe de design a implementação da seção de jogos relacionados.

1. Volte ao repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir o diálogo de criação.
4. Selecione **Blank issue**.
5. Defina o campo **Title** como `Show related games on the game details page`.
6. Defina o campo **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create** para abrir a issue.
8. No lado direito, selecione **Assign to Copilot**.

![Atribuição do Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, um emoji 👀 no primeiro comentário da issue indicará que o Copilot começou a trabalhar.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O agente de nuvem trabalha de forma semelhante a uma pessoa engenheira de software. Você não precisa acompanhá-lo continuamente; revise o resultado quando ele concluir. Agora, vamos criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Você pode atribuir issues ao Copilot para execução assíncrona e usá-lo para tratar dívida técnica, criar funcionalidades ou ajudar a migrar código entre frameworks.

Você explorou:

- personalizar o ambiente de geração de código.
- garantir que as operações sejam realizadas com segurança.
- a importância de delimitar claramente as issues.
- atribuir issues ao Copilot.

Agora você pode criar e usar agentes personalizados. O [agente de nuvem também pode usar servidores MCP][cloud-agent-mcp].

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
