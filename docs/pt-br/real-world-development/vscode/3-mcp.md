---
title: "Exercício 3 - Testar seu recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você criou o recurso de filtragem com o modo de agente. Antes de abrir um pull request, confirme que ele funciona no navegador. Configure o **servidor MCP do Playwright** para que o Copilot controle um navegador real e teste o recurso; depois, publique o branch e abra o PR.

Neste exercício, você vai:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam as ferramentas do Copilot.
- adicionar o servidor MCP do Playwright ao espaço de trabalho.
- pedir ao Copilot para testar manualmente o recurso em um navegador.
- publicar o branch e abrir um pull request.

## O que é o Model Context Protocol (MCP)?

O MCP permite que o agente se comunique com ferramentas e serviços externos. Assim, ele pode acessar informações atualizadas por meio de recursos e executar ações com ferramentas.

![Diagrama da estrutura interna do modo de agente e de como ele interage com contexto, LLM e ferramentas, incluindo ferramentas fornecidas por servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

Um servidor MCP faz a ponte entre o agente e ferramentas e serviços externos, como APIs e pacotes locais. Alguns servidores populares:

- **[Servidor MCP do GitHub](https://github.com/github/github-mcp-server)**: oferece APIs para gerenciar repositórios, issues e pull requests.
- **[Servidor MCP do Playwright](https://github.com/microsoft/playwright-mcp)**: permite automatizar um navegador com o Playwright.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP](https://github.com/mcp) para facilitar a descoberta e as contribuições.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Revise o código-fonte, confirme quem publicou o servidor e considere as implicações de segurança. Use somente servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou operações confidenciais.

## Revisar a configuração MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste espaço de trabalho.

1. Abra `.vscode/mcp.json` no Codespace.
2. O servidor `github` já deve estar configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

O template inclui essa entrada; por isso, o Copilot pôde ler o backlog de issues no exercício anterior. O VS Code se conecta ao servidor MCP remoto do GitHub por HTTP e solicita autenticação na primeira utilização.

## Adicionar o servidor MCP do Playwright

O [servidor MCP do Playwright][playwright-mcp-server] fornece um navegador que o Copilot pode controlar.

1. No `.vscode/mcp.json`, adicione uma entrada `playwright` ao lado de `github`:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Salve o arquivo.

O servidor `playwright` é local: o VS Code inicia `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem janela visível, necessária no Codespace, que não tem uma área de trabalho gráfica.

> [!NOTE]
> O projeto Tailspin Toys já usa Playwright em testes de ponta a ponta, portanto o navegador geralmente já está instalado. Se o Copilot informar que ele está ausente, peça para executar `npx playwright install chromium`.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP sob demanda e solicita confirmação de confiança na primeira utilização.

1. No `.vscode/mcp.json`, selecione **Start**, exibido acima da entrada `playwright`, para iniciar o servidor e confirmar a configuração.
2. Se o VS Code perguntar se você confia no servidor, revise a configuração e confirme a confiança.

Iniciá-lo manualmente é opcional; se você ignorar a etapa, o VS Code o iniciará quando o Copilot precisar das ferramentas.

## Testar o recurso de filtragem

O servidor MCP do Playwright permite que o Copilot abra uma página, navegue, aplique filtros e relate os resultados. Ele usa a árvore de acessibilidade da página, não capturas de tela, e trabalha com elementos estruturados e identificados.

Com o servidor conectado e o aplicativo em execução, peça ao Copilot para testar a filtragem:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot abrirá um navegador pelo servidor MCP do Playwright, seguirá as etapas e apresentará as observações. Compare o relatório com os critérios de aceitação da issue e peça correções se necessário.

> [!NOTE]
> O aplicativo precisa estar em execução em `http://localhost:4321`. Se o servidor de desenvolvimento estiver parado, inicie-o antes. Na primeira utilização, talvez seja necessário instalar o navegador com `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar o branch e criar um pull request

Depois de confirmar que o recurso funciona, publique o branch `filtering-vscode`.

1. Abra **Source Control** no Codespace e revise as alterações do Copilot.
2. Selecione o ícone **+** para preparar as alterações.
3. Use o botão **Sparkle** para gerar uma mensagem de commit.

   ![Captura de tela do painel Source Control mostrando alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar o branch ao repositório.

## Criar o pull request

Peça ao Copilot para encontrar a issue relevante e associá-la ao PR.

1. No Copilot Chat, selecione **New Chat** e confirme que **Agent** está selecionado.
2. Envie este prompt:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

3. Se solicitado, selecione **Continue** para permitir que o Copilot reúna informações e execute ações. Na primeira utilização de uma ferramenta do GitHub, talvez seja necessário autenticar.
4. Revise o PR criado pelo Copilot, mas **não o mescle ainda**.

## Resumo e próximos passos

Você aprendeu o que é o MCP, adicionou o servidor do Playwright, usou-o para testar manualmente a filtragem e publicou o branch em um pull request.

Você usou um servidor MCP para testar um recurso. Em seguida, [crie um agente personalizado][next-lesson] para agilizar tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todo mundo está falando sobre isso?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
