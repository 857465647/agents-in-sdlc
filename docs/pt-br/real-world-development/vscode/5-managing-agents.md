---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

No modo de agente, o GitHub Copilot trabalha de forma autônoma: explora a base de código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho ocorre em tempo real no seu computador, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição. Você pode revisar diffs, aceitar ou rejeitar alterações e orientar a conversa sem sair do editor.

Neste exercício, você vai:

- acompanhar em tempo real o trabalho do agente de acessibilidade.
- revisar e aceitar as edições propostas.
- orientar o agente durante a sessão para adicionar um modo claro além do alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Durante o trabalho, a equipe de design solicitou também um modo claro para pessoas que consideram o tema padrão escuro demais. Em vez de iniciar outra conversa, você ampliará o trabalho na sessão existente.

## Acompanhar o progresso do Copilot

A exibição do Copilot Chat mostra cada etapa do agente: arquivos explorados, comandos executados e edições propostas. Cada edição aparece com um diff e os controles **Keep** e **Undo**.

1. Volte à exibição do Copilot Chat do Exercício 4.
2. Acompanhe as chamadas de ferramentas, leituras de arquivos, edições e comandos de terminal.
3. Para cada edição, selecione **Keep** para aceitá-la ou **Undo** para revertê-la.
4. Abra o indicador **Files changed** na parte superior do chat para ver todos os arquivos modificados.

> [!NOTE]
> Se uma chamada de ferramenta solicitar permissão, por exemplo, para executar um comando de terminal, o agente pausará e mostrará **Allow**. Aprove somente comandos que você considere seguros.

5. Aguarde o agente concluir o modo de alto contraste. Ele apresentará uma mensagem final resumindo as alterações.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, amplie a conversa para adicionar um modo claro. A sessão mantém o contexto do trabalho anterior, incluindo os componentes, o estilo e o padrão de armazenamento local.

1. No campo de entrada do Copilot Chat, envie este prompt:

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. O agente examinará as alterações existentes e proporá as adições do modo claro.
3. Revise cada edição e use **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, interrompa-o com o botão **Stop** e envie uma instrução de esclarecimento.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que começar de novo. Use prompts de acompanhamento para pedir ajustes, corrigir a abordagem ou ampliar o escopo.

## Revisar o conjunto de alterações

Antes de fazer commit do trabalho, revise tudo o que o agente alterou.

1. Abra **Source Control** no VS Code.
2. Revise a lista de arquivos alterados, incluindo componentes Astro, estilos e testes relacionados.
3. Abra alguns arquivos e examine os diffs. Confirme o uso de atributos ARIA, navegação por teclado, HTML semântico e armazenamento em `local storage`.
4. Quando estiver satisfeito, prepare e confirme as alterações no painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo de agente do Copilot Chat para acompanhar e orientar uma sessão em andamento, revisando edições e enviando prompts de acompanhamento sem perder o contexto.

Você explorou:

- acompanhar o trabalho de um agente em tempo real.
- aceitar e rejeitar edições individuais.
- orientar uma sessão com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como pull request e revisará as alterações produzidas pelo agente local.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
