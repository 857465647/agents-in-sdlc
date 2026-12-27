---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa exige uma abordagem específica ou há informações de contexto que o Copilot precisa conhecer, disponibilize-as por meio de [arquivos de instruções][instruction-files]. Assim, o Copilot entende não só *o que* fazer, mas também *como* fazer.

Neste exercício, você vai:

- explorar como instruções personalizadas do repositório e arquivos associados a caminhos fornecem contexto, diretrizes de código e padrões de documentação ao agente.
- adicionar um padrão ao arquivo `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos percursos do VS Code e da CLI, aqui não haverá uma comparação de prompts antes e depois. O agente de nuvem trabalha de forma assíncrona com issues do GitHub, portanto o efeito não é fácil de demonstrar em tempo real. Você observará a influência das instruções ao revisar os pull requests que ele produzirá.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes para as práticas de desenvolvimento:

- A camada de dados sempre deve ter testes de unidade.
- A interface deve usar tema escuro e ter aparência moderna.
- O código deve incluir comentários TSDoc.
- Um bloco de comentários no início de cada arquivo deve descrever sua finalidade.

Os arquivos de instruções ajudam o Copilot a seguir essas práticas ao executar tarefas.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências para o Copilot entender seu estilo de código e seus requisitos. Você pode especificar convenções, bibliotecas e tipos de comentários preferidos, com orientações para todo o repositório ou para tipos específicos de arquivo e tarefa.

Há dois tipos de arquivos:

- `.github/copilot-instructions.md`: um único arquivo enviado em todas as solicitações do repositório. Ele deve conter contexto aplicável à maioria das solicitações, como a pilha de tecnologia, uma visão geral do projeto, práticas recomendadas e orientações gerais.
- `.github/instructions/*.instructions.md`: arquivos com diretrizes para linguagens, tipos de arquivo ou tarefas específicas, como componentes de interface e testes de unidade.

> [!NOTE]
> No IDE, os arquivos de instruções afetam a geração de código no Copilot Chat, não as sugestões de conclusão de código ou de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`.
>
> O Copilot também [oferece suporte a outros formatos][custom-instructions-support], como AGENTS.md e CLAUDE.md.

### Práticas recomendadas para gerenciar arquivos de instruções

- Mantenha `copilot-instructions.md` focado em orientações gerais, como a finalidade, a estrutura e os padrões globais do projeto.
- Use arquivos `*.instructions.md` para tipos de arquivo ou tarefas específicas, como testes, componentes Astro ou a camada de dados.
- Escreva em linguagem natural, com instruções claras e exemplos do que fazer e evitar.

Não há uma única maneira correta de escrever instruções. Experimente para descobrir o que funciona para seu projeto.

> [!TIP]
> Projetos com GitHub Copilot devem manter um conjunto útil de arquivos de instruções. Neste projeto, há orientações para [atualizações de interface][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode ajudar a criá-las: use **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI. Para começar com modelos, explore o [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizados do projeto

Leia os arquivos de instruções incluídos no repositório, na interface Web do GitHub ou no Codespace:

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. A orientação aninhada **GitHub Actions Workflows**, em **Code standards**, também se aplica às interações com o Copilot.
3. Explore `.github/instructions`, que contém orientações para Astro, a camada de dados Drizzle, testes e outros tópicos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que define um glob relativo à raiz do repositório para identificar os arquivos abrangidos, como `**/*.test.ts`.
5. Leia as instruções específicas para criar testes de unidade.
6. Abra `.github/instructions/drizzle.instructions.md` e examine os links para outras instruções e arquivos do projeto. Os caminhos são relativos ao arquivo de instruções.

> [!NOTE]
> A seção **Code formatting requirements** documenta os padrões do projeto, mas ainda não exige documentação no código. Você adicionará essa orientação nas próximas etapas.

## Adicionar um padrão ao repositório

O arquivo `.github/copilot-instructions.md` fornece orientações gerais ao Copilot. Vamos adicionar o padrão de comentários de arquivo e TSDoc.

1. No terminal do Codespace, crie um branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md` e localize a seção **Code formatting requirements**.
3. Adicione estas linhas depois dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> Use instruções no nível do repositório para padrões gerais, como a documentação no código, e arquivos `*.instructions.md` para linguagens, tipos de arquivo e tarefas específicas.

## Confirmar, enviar e mesclar a atualização

O agente de nuvem lê instruções do branch de destino da issue. Como na próxima lição ele será baseado em `main`, as instruções precisam estar nesse branch.

1. Prepare e confirme a alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie o branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. No github.com, abra um pull request de `custom-instructions-cloud` para `main` e faça a mesclagem.

> [!TIP]
> Você também pode trabalhar diretamente em `main` e ignorar as etapas do branch. O uso de um branch aproxima o exercício de um fluxo de trabalho real.

## Resumo e próximos passos

Você explorou como o Copilot usa arquivos de instruções e adicionou um padrão ao `.github/copilot-instructions.md`. Você verá esse padrão nos pull requests gerados pelo agente de nuvem nas próximas lições.

Em seguida, você vai [atribuir sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [Cinco dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
