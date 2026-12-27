---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] permitem criar assistentes de IA especializados em tarefas ou domínios do fluxo de desenvolvimento. Definidos em arquivos Markdown na pasta `.github/agents` do repositório, eles podem fornecer instruções, práticas recomendadas, padrões de código e conhecimento específico. As equipes podem registrar sua experiência em agentes reutilizáveis, como um agente de acessibilidade que aplica as diretrizes [WCAG][wcag], um agente de segurança ou um agente de testes.

Os arquivos de agentes personalizados ficam em `.github/agents` ou, globalmente, em `~/.copilot/agents`. Cada arquivo contém frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a especialidade e as instruções do agente.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] são definidos principalmente em Markdown e orientam a IA. Uma distinção útil: o **agente personalizado** executa o trabalho; as **skills** são ferramentas.

Agentes personalizados têm sua própria janela de contexto e coordenam skills e até outros agentes. Neste laboratório, o agente de acessibilidade revisa e atualiza o site segundo diretrizes de acessibilidade e pode usar skills para fluxos de pull request ou execução de testes.

> [!NOTE]
> Não há uma única forma correta de criar um agente personalizado. Teste e itere para descobrir o que funciona no seu ambiente.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

Você vai explorar como agentes personalizados são definidos e como atribuir uma tarefa a um agente.

## Cenário

A Tailspin Toys quer tornar sua plataforma de financiamento coletivo acessível a todas as pessoas. Comentários recentes indicam que algumas pessoas têm dificuldade para ler o tema escuro devido ao contraste insuficiente entre o texto e o fundo. A equipe de design pediu um modo de alto contraste que possa ser ativado e desativado. Você usará um agente personalizado para implementar o recurso.

## Revisar o agente personalizado de acessibilidade

Um agente de acessibilidade já foi criado. Volte ao Codespace e revise o arquivo:

1. Abra `.github/agents/accessibility.md`.
2. Observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios para agentes personalizados.

3. Leia as seções seguintes, que apresentam:
   - responsabilidades essenciais ao gerar código para um site acessível;
   - práticas recomendadas de acessibilidade;
   - exemplos de HTML, CSS e JavaScript;
   - erros comuns e armadilhas.

## Criar e atribuir uma issue

O painel de agentes é o local central para trabalhar com agentes: você pode atribuir tarefas, acompanhar sessões e fornecer orientação adicional.

1. Acesse o repositório.
2. Selecione a guia **Issues**.
3. Selecione **New issue** para abrir o diálogo de criação.
4. Selecione **Blank issue**.
5. Defina o título como `Add high contrast mode to website`.
6. Defina a descrição como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecione **Create** para abrir a issue.
8. No lado direito, selecione **Assign to Copilot** para abrir o diálogo de atribuição.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

    ![Captura de tela da atribuição do agente de nuvem, com o agente personalizado e a opção Accessibility destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.
11. O Copilot começará a trabalhar na tarefa em segundo plano.

## Resumo e próximos passos

Você explorou agentes personalizados do GitHub Copilot e atribuiu uma tarefa ao agente de acessibilidade.

O agente trabalhará no modo de alto contraste. Agora, você pode [acompanhar e orientar a sessão][next-lesson] no painel de agentes.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar-se para usar agentes personalizados na organização][org-custom-agents]
- [Preparar-se para usar agentes personalizados na empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
