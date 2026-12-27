---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos exercícios anteriores, você atribuiu ao agente de nuvem três tarefas diferentes para melhorar a experiência e adicionar recursos. Embora o agente trabalhe de forma assíncrona e autônoma, ainda é importante acompanhar as tarefas.

Você pode gerenciar tarefas do agente de nuvem pela [página de agentes][agents-page] no GitHub.com. Esse painel reúne tarefas com pull requests abertos, permite inspecionar as operações e orientar sessões em andamento.

Nesta lição, você vai:

- explorar a página de agentes para acompanhar tarefas do agente de nuvem.
- orientar uma sessão em andamento para solicitar uma funcionalidade adicional.

## Cenário

Depois de atribuir ao agente o modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o trabalho já altera o estilo do site e adiciona opções de tema, você vai orientar o agente para que implemente os dois modos.

## Revisar as tarefas do agente de nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe as tarefas no painel principal e no painel esquerdo, incluindo documentação, APIs e o modo de alto contraste.
3. Selecione uma tarefa em andamento e revise as operações feitas pelo Copilot, como obter o código, preparar o ambiente, configurar servidores MCP e concluir tarefas.

> [!NOTE]
> As etapas exibidas variam conforme o andamento do trabalho e a abordagem adotada.

4. Observe também o painel do pull request à direita, com o PR e os arquivos alterados.

## Orientar o agente de nuvem

Vamos pedir ao Copilot que inclua a opção de modo claro enquanto implementa o modo de alto contraste.

1. Selecione a sessão relacionada ao modo de alto contraste. O título exato varia.

    ![Sessão de acessibilidade no painel de controle](../../../_images/ex6-accessibility-session.png)

2. Aguarde alguns minutos até a configuração ser concluída e o trabalho começar.
3. Na caixa **Steer active session while Copilot is working**, envie:

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Captura de tela da tarefa do agente de nuvem na página de agentes, com a caixa para orientar uma sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd>.
5. Observe como o Copilot confirma o novo pedido e o inclui no trabalho.

## Deixar o Copilot trabalhar

O Copilot incorporará o pedido atualizado depois de terminar a etapa em andamento. Isso levará alguns minutos; use esse tempo para revisar o que aprendeu.

## Resumo e próximos passos

Você explorou a página de agentes, o painel central para acompanhar e orientar tarefas do agente de nuvem. Você:

- acompanhou as tarefas do agente na página de agentes.
- orientou uma sessão em andamento para adicionar uma funcionalidade.

Em seguida, você vai [iterar sobre os pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
