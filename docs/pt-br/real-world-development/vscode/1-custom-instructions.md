---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Os [arquivos de instruções][instruction-files] fornecem orientações sobre o código que você quer e como ele deve ser estruturado.

Neste exercício, você vai:

- explorar como instruções personalizadas do repositório e arquivos associados a caminhos fornecem contexto e padrões ao Copilot.
- gerar a primeira parte dos dados da filtragem (um auxiliar de editoras) com as instruções atuais.
- adicionar um padrão geral a `.github/copilot-instructions.md`.
- repetir o prompt e observar a mudança no código gerado.
- confirmar as instruções e essa parte da filtragem em `main` para usá-las no próximo exercício.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões definidos. O Copilot é não determinístico. O objetivo é observar a tendência após atualizar as instruções, não obter uma saída idêntica caractere por caractere.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes de desenvolvimento: testes de unidade para a camada de dados, interface em tema escuro, comentários TSDoc e um bloco no início de cada arquivo que explica sua finalidade.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências ao Copilot. Você pode especificar convenções de código, bibliotecas e comentários, com orientações para todo o repositório ou para tipos de arquivo e tarefas específicas.

Há dois tipos de arquivo:

- `.github/copilot-instructions.md`, enviado em todas as solicitações no repositório e usado para contexto geral do projeto.
- `.github/instructions/*.instructions.md`, que oferece diretrizes para linguagens, tipos de arquivo ou tarefas específicas, como componentes de interface e testes de unidade.

> [!NOTE]
> No IDE, as instruções afetam a geração de código do Copilot Chat, não as conclusões de código nem as sugestões de próxima edição.
>
> Copilot Chat, Copilot CLI e agente de nuvem usam os arquivos do repositório e os `*.instructions.md` com frontmatter `applyTo`.
>
> O Copilot também [oferece suporte a outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

Mantenha o arquivo geral focado em contexto e padrões de todo o projeto; use arquivos `*.instructions.md` para tipos de arquivo ou tarefas. Escreva em linguagem natural, de forma clara e com exemplos. Não há um formato único: experimente para encontrar o que funciona.

> [!TIP]
> Explore as instruções do projeto para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode ajudar a gerá-las, por exemplo, com **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. Para modelos, consulte o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar as instruções personalizadas do projeto

1. Abra `.github/copilot-instructions.md` e observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
2. Explore `.github/instructions` para conhecer as orientações de Astro, Drizzle, testes e outros tópicos.
3. Abra `.github/instructions/unit-tests.instructions.md` e veja como `applyTo` define o glob de arquivos aos quais as instruções se aplicam, por exemplo `**/*.test.ts`.
4. Leia as orientações de testes de unidade.
5. Abra `.github/instructions/drizzle.instructions.md` e observe os links para instruções e exemplos. Os caminhos são relativos ao arquivo de instruções.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Você adicionará essa orientação a seguir.

## Criar um branch para as alterações

1. Volte ao Codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e mude para um novo branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel do Copilot Chat no Codespace e selecione **New Chat**. O modo e o modelo variam por exercício; cada etapa indica o que selecionar.

Envie o prompt com o arquivo de instruções atual. Depois de atualizá-lo, você enviará o mesmo prompt novamente para comparar os resultados.

1. Feche as guias abertas no editor para limitar o contexto.
2. Abra `src/lib/publishers.ts`.
3. Na lista de agentes da exibição Chat, selecione **Agent**.

   ![Captura de tela do seletor de agente na exibição Chat.](../../../_images/shared-chat-mode-selector.png)

4. Envie este prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e poderá alterar o auxiliar e seus testes.
6. Observe que a função usa tipagem e um cliente `db`, conforme as instruções da camada de dados em `.github/instructions/drizzle.instructions.md`.
7. Observe se faltam comentários TSDoc e um cabeçalho de arquivo.

> [!CAUTION]
> Por ser probabilístico, o Copilot pode adicionar comentários mesmo sem essa orientação. O objetivo é observar a melhora de consistência após a atualização.

## Adicionar um padrão ao repositório

1. Reabra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**.
3. Adicione estas linhas depois dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> O arquivo `.github/copilot-instructions.md` é adequado para padrões de todo o projeto. Use `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Repetir o prompt e observar a alteração

1. No Copilot Chat, selecione **New Chat**.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt usado anteriormente.
4. Observe que o arquivo proposto agora começa com um bloco de comentários semelhante a:

   ```typescript
   /**
    * Auxiliares de acesso a dados de editoras da plataforma Tailspin Toys.
    * Fornece funções para recuperar informações de editoras do banco de dados.
    */
   ```

5. Observe que a função proposta agora inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Retorna uma lista de todas as editoras com seus identificadores e nomes.
    *
    * @param db - Cliente de banco de dados Drizzle.
    * @returns Uma promessa resolvida como uma matriz de objetos de editoras.
    */
   ```

O Copilot agora segue o novo padrão em código que será usado no próximo exercício.

## Confirmar as instruções e enviar o branch

1. Abra uma nova janela de terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
2. No terminal, confirme que as instruções e as alterações do auxiliar estão presentes:

   ```bash
   git status
   ```

3. Prepare e confirme a atualização das instruções e todos os arquivos alterados pelo Copilot para criar o auxiliar:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras alterações de apoio (por exemplo, testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie o branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar um pull request

Com o branch enviado, abra um pull request associado à issue de documentação do backlog. O Copilot pode localizar a issue, criar o PR e mesclá-lo usando as ferramentas do GitHub já conectadas ao projeto.

> [!NOTE]
> Este é o primeiro exercício em que o Copilot executará ações no GitHub. O template do projeto já configura as ferramentas, então não há nada a instalar. Na primeira utilização, o VS Code talvez solicite que você entre no GitHub; siga as instruções para autenticar.

1. Abra o Copilot Chat no Codespace.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir a exibição Copilot Chat. Na lista de agentes, confirme que **Agent** está selecionado.
3. Peça ao Copilot para localizar a issue sobre as instruções e criar, a partir do branch atual, um PR que descreva tanto a atualização das instruções quanto o auxiliar de editoras:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. O Copilot localizará a issue e criará o PR. Quando solicitado a permitir ações no GitHub, revise o comando e selecione **Allow** conforme apropriado.
5. Depois da criação do PR, peça ao Copilot que faça a mesclagem e atualize seu branch local:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Quando solicitado a permitir ações do GitHub e comandos de shell, revise a solicitação e selecione **Allow** conforme apropriado.

Você criou e mesclou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Você observou o que o Copilot produz com as instruções existentes, adicionou um padrão geral a `.github/copilot-instructions.md`, repetiu o mesmo prompt e viu o código incorporar o novo padrão. Em seguida, confirmou as instruções atualizadas e a base do auxiliar de editoras em `main` para que o próximo exercício possa usá-las.

Agora, use [o modo de agente][next-lesson] para criar uma funcionalidade em várias partes do projeto.

## Recursos

- [Instruções personalizadas para o GitHub Copilot][instruction-files]
- [Práticas recomendadas para instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever instruções melhores][copilot-instructions-five-tips]
- [Instruções pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot — instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
