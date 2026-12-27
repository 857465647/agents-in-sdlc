---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo alterações simples normalmente envolvem vários arquivos e tarefas, como executar testes. O modo de agente do Copilot explora a estrutura do projeto, faz alterações coordenadas, executa testes e corrige problemas detectados. Nesta lição, use-o para adicionar uma funcionalidade ao site.

> [!NOTE]
> O modo de agente e o agente de nuvem oferecem experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback. O agente de nuvem trabalha de forma assíncrona com issues e pull requests.

Nesta lição, você vai aprender como o agente explora o projeto, altera a interface e a camada de dados e executa testes que você deve revisar antes de mesclar.

## Cenário

À medida que a lista de jogos cresce, as pessoas precisam filtrar por categoria e editora. Você já criou um auxiliar de editoras na lição anterior; agora concluirá as alterações da camada de dados e da interface, além dos testes.

## Executar o site Tailspin Toys

O Tailspin Toys é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. O site permite listar jogos e exibir seus detalhes. É um aplicativo Astro único que gera páginas HTML estáticas durante a compilação. As páginas consultam um banco SQLite local com Drizzle ORM; não há uma API de backend separada nem uma estrutura de interface no cliente. Os auxiliares de acesso a dados ficam em `src/lib/`, e a interatividade usa um `<script>` Astro pequeno com APIs DOM padrão.

### Iniciar o site

O comando `npm run dev` inicia o servidor Astro no Codespace.

1. Volte ao Codespace; você deve estar no branch `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie o branch do trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, será exibido um aviso semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se aparecer uma caixa de diálogo perguntando se você quer abrir uma janela do navegador para `http://localhost:4321`, feche-a selecionando **x**.

5. Mantenha <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) pressionada e selecione o endereço do servidor Astro `http://localhost:4321` no terminal para abrir o site.

> [!NOTE]
> Em um Codespace, o endereço localhost é redirecionado para um túnel privado semelhante a `https://<your-codespace-name>-4321.app.github.dev/`.

### Explorar o site

Com o site em execução, explore suas funcionalidades:

- **Página inicial**: mostra jogos de tabuleiro com títulos, imagens e descrições.
- **Página de detalhes do jogo**: ao selecionar um jogo, você verá mais informações, como título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> No Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. Na lista de agentes da exibição Chat, selecione **Agent**.

   ![Captura de tela do seletor de agente na exibição Chat.](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores não estão recomendando um modelo específico. O workshop foi escrito com Claude Sonnet 4.5 para buscar resultados relativamente consistentes, mas as sugestões podem variar porque os modelos de linguagem são probabilísticos.

> [!NOTE]
> Devido à natureza probabilística dos modelos de linguagem, o Copilot pode usar um comando MCP diferente, mas ainda deve conseguir concluir a tarefa.

3. Peça ao Copilot para mostrar o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista e a priorização sugerida.

## Revisar os arquivos de instruções

Antes de pedir a geração do código, leia `.github/instructions/ui.instructions.md`, que explica como adicionar funcionalidades ao site.

1. No Codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe as orientações gerais para adicionar funcionalidades, incluindo:
   - uma visão geral da arquitetura;
   - princípios de design de componentes, testabilidade e acessibilidade;
   - links para instruções específicas de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Os arquivos de instruções podem apontar para outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções, o que permite reutilizar orientações e exemplos.

## Implementar a filtragem

A funcionalidade exige atualizações da lógica de filtragem em `src/lib/`, testes e interface da página de jogos. O modo de agente pode executar esse trabalho.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.

   ![Captura de tela da seleção do arquivo de instruções de interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** e **Claude Sonnet 4.5** estão selecionados.
4. Envie este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

5. Acompanhe o Copilot enquanto explora os arquivos, implementa as alterações e executa os testes.
6. Se solicitado, selecione **Continue** para executar testes. Revise os diffs e investigue qualquer falha.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Durante o trabalho, o Copilot explora o projeto, altera arquivos e executa testes. Os controles **Keep** e **Undo** podem aparecer no editor enquanto ele trabalha. Aguarde a conclusão; então, você poderá aceitar ou rejeitar cada alteração.

7. Quando o Copilot solicitar, selecione **Continue** para executar os testes.

   ![Captura de tela do Copilot Chat pedindo confirmação para executar testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Talvez haja pausas ou falhas durante o processo. O Copilot alterna entre gerar código e executar testes até concluir a tarefa e não detectar erros.

   ![Captura de tela de uma sessão concluída do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Examine o código gerado para identificar possíveis problemas.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outras ferramentas de IA.

10. Volte ao navegador com o site em execução e explore a nova funcionalidade.
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

> [!CAUTION]
> Sempre revise o código gerado pelo Copilot ou por outras ferramentas de IA.

## Resumo e próximos passos

Você usou o modo de agente para implementar uma funcionalidade na interface e na camada de dados e revisou as alterações e os testes antes de mesclar.

### Exercício de exploração extra — Implementar paginação

À medida que a lista de jogos crescer, será necessário adicionar paginação. Use o que aprendeu para pedir ao Copilot que atualize o site:

- siga as práticas existentes, incluindo o uso dos arquivos de instruções.
- decida se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo.
- escreva um prompt que forneça ao Copilot as orientações necessárias.
- itere, peça alterações e forneça contexto adicional. Esse é um fluxo normal ao trabalhar com o Copilot.

Agora, [teste seu recurso com o servidor MCP do Playwright][next-lesson] e abra um pull request.

## Recursos

- [Modos ask, edit e agent do Copilot][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
