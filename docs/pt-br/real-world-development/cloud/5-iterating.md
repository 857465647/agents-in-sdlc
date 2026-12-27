---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Durante este laboratório, você pediu ao GitHub Copilot para documentar o código, criar uma funcionalidade de jogos relacionados e implementar recursos de acessibilidade com modos de alto contraste e claro. Agora revise as alterações e, se necessário, oriente o Copilot para aprimorá-las.

### Cenário

Os fundamentos de desenvolvimento de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo normal de DevOps. Neste exercício, revise os pull requests de documentação, jogos relacionados e acessibilidade antes de habilitar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem trabalha de forma assíncrona, há restrições para manter a segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de gravação somente ao branch de trabalho.
- O agente de nuvem executa no GitHub Actions, em um ambiente efêmero separado.
- Uma pessoa precisa aprovar fluxos de trabalho do GitHub Actions antes da execução.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revisar a documentação gerada

Comece pelo primeiro pull request (PR) criado pelo agente de nuvem, que adiciona documentação ao código.

> [!NOTE]
> O PR pode indicar que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado: o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Você pode [personalizar ou desabilitar o firewall][agent-firewall].

1. Volte ao repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o PR com um título como **Add missing documentation**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde a conclusão; isso pode levar alguns minutos.

4. Quando o PR estiver pronto, selecione a guia **Files changed** e revise as alterações.

    ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Examine o código atualizado, incluindo os comentários TSDoc e outras documentações. As alterações exatas podem variar. Procure comentários TSDoc, convenções TypeScript e cabeçalhos de comentários, definidos pelos arquivos de instruções revistos no Exercício 2.
6. Quando terminar a revisão e as alterações parecerem corretas, volte à guia **Conversation** e role a página.
7. Procure um indicador de fluxos aguardando aprovação. Se houver, selecione **Approve and run workflows**.

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. Confirme que os fluxos aparecem na seção de verificações do pull request e que as verificações do projeto passam. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Você pode mencionar **@copilot** em comentários do PR ou em comentários associados a linhas de código. O Copilot lerá os comentários e iniciará outra sessão para tratar deles.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com outra pessoa da equipe. Você pode pedir, por exemplo:
   - cabeçalhos de comentários no início dos arquivos, explicando sua finalidade;
   - comentários TSDoc em arquivos TypeScript e Astro;
   - um README com a estrutura do aplicativo Astro.
2. Selecione **View Session** para acompanhar a nova sessão. Observe que o Copilot inicia uma sessão para fazer as atualizações.
3. Selecione **Back to pull request** para voltar ao PR.
4. Quando o Copilot concluir as alterações, confirme que há um novo commit e revise-o na guia **Files changed**.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e faça a mesclagem.

![Converter o PR em pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revisar a funcionalidade de jogos relacionados

1. Volte ao repositório no GitHub.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Show related games on the game details page**.
4. Selecione **Files changed** e revise o código gerado.
5. Quando a revisão estiver concluída, volte à guia **Conversation** e role a página.
6. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

7. Confirme que as verificações do projeto passam.
8. **Opcional:** teste manualmente no Codespace. No terminal, substitua `<branch-name>` pelo nome do branch criado pelo Copilot, por exemplo `copilot/fix-8`:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

O Copilot criou a funcionalidade de jogos relacionados. Você pode pedir alterações adicionais comentando na guia **Conversation**, por exemplo, ajustar a quantidade de jogos relacionados ou incluir cabeçalhos de comentários e documentação TSDoc. Como o trabalho foi atribuído antes das instruções personalizadas serem atualizadas, talvez esses comentários não apareçam.

## Revisar os recursos de acessibilidade

Por fim, revise o PR do agente personalizado de acessibilidade. Ele deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Volte ao repositório no GitHub.
2. Selecione a guia **Pull Requests**.
3. Selecione o PR com título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o PR terá a indicação **[WIP]**. Aguarde alguns minutos até a conclusão.

4. Selecione a guia **Files changed** e revise a implementação, com atenção a:
   - controles de interface para alternar os modos;
   - persistência das preferências em armazenamento local;
   - alterações de CSS para os modos de alto contraste e claro;
   - atributos de acessibilidade, navegação por teclado e rótulos ARIA;
   - código JavaScript ou TypeScript que controla a troca de modo.
5. Quando terminar a revisão e as alterações parecerem corretas, volte à guia **Conversation** e role a página.
6. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

7. Confirme que as verificações passam.
8. **Opcional:** mude para o branch no Codespace e teste os modos no navegador:

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Inicie o aplicativo e teste os controles de modo de alto contraste e modo claro no navegador. Confirme que funcionam como esperado e que as preferências persistem após recarregar a página.

Se encontrar problemas de acessibilidade, mencione **@copilot** em um comentário para pedir uma atualização.

## Exercício opcional — continuar delegando

Pratique delegar itens reais do backlog ao agente de nuvem. Algumas ideias:

- criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- implementar paginação na página de jogos.
- adicionar validação de entradas e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem. Você:

- inspecionou os arquivos de instruções do repositório e observou seu efeito no trabalho do agente.
- atribuiu issues ao agente e acompanhou a configuração, o planejamento e a execução assíncrona.
- criou e usou um agente personalizado de acessibilidade para implementar modos de alto contraste e claro.
- acompanhou e orientou a sessão na página de agentes.
- revisou e iterou sobre os pull requests, mencionando `@copilot` e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu este percurso. Para explorar outros ambientes:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — conheça o modo de agente do Copilot Chat e a integração com MCP no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue alterações revisadas do terminal com Plan, Autopilot, skills, agentes personalizados, MCP do Playwright, Agent Merge e delegação opcional.

No seu repositório, experimente atribuir uma issue de refatoração ou de cobertura de testes ao agente de nuvem, criar um agente personalizado para outro domínio ou configurar `copilot-setup-steps.yml` para outra pilha.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para o fluxo de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
