---
title: "Exercício 1 - Instruções personalizadas (Cloud Agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Exercício anterior: Pré-requisitos][previous-lesson] · [Próximo exercício: Copilot Cloud Agent →][next-lesson]

O contexto é fundamental ao trabalhar com IA generativa. Se uma tarefa precisa ser feita de uma determinada maneira — ou há informações gerais que o Copilot deveria conhecer — você precisa garantir que esse contexto esteja acessível. Os [arquivos de instruções][instruction-files] são a forma de fornecer essa orientação, para que o Copilot entenda não apenas *o que* você quer que ele faça, mas *como* você quer que seja feito.

Neste exercício, você vai:

- explorar como contexto específico do projeto, diretrizes de codificação e padrões de documentação chegam ao Copilot por meio das instruções personalizadas do repositório e dos arquivos de instruções com escopo de caminho.
- adicionar um novo padrão global do repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos ambientes VS Code e CLI, você não executará um prompt de *antes/depois* aqui — o Copilot Cloud Agent funciona de forma assíncrona em issues do GitHub, portanto, o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do seu arquivo de instruções mais adiante neste ambiente, ao revisar os pull requests produzidos pelo Cloud Agent.

## Arquivos de instruções

### Cenário

Como em qualquer boa empresa de desenvolvimento, a Tailspin Toys tem um conjunto de diretrizes e requisitos para as práticas de desenvolvimento. Elas incluem:

- A camada de dados sempre precisa de testes unitários.
- A interface do usuário deve estar em modo escuro e ter um visual moderno.
- A documentação deve ser adicionada ao código na forma de comentários de documentação TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo descrevendo sua finalidade.

Com o uso de arquivos de instruções, você garantirá que o Copilot tenha as informações corretas para executar as tarefas de acordo com as práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele entenda melhor seu estilo de codificação e seus requisitos. Este recurso poderoso pode ajudar a obter sugestões e trechos de código mais relevantes. Você pode especificar convenções de código, bibliotecas e até os tipos de comentários preferidos. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo de instruções enviado ao Copilot em **toda** requisição para o repositório. Ele deve conter informações do projeto relevantes para a maioria das requisições de chat ou CLI enviadas ao Copilot, como stack tecnológica, visão geral do projeto, boas práticas e outras orientações globais.
- Arquivos `.github/instructions/*.instructions.md`, que podem ser criados para tarefas ou tipos de arquivo específicos. Você pode usá-los para fornecer diretrizes sobre linguagens como TypeScript ou Astro ou sobre tarefas como criar um componente de interface ou um novo conjunto de testes unitários.

> [!NOTE]
> Quando você trabalha no IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat — não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o Copilot Cloud Agent usam os arquivos de instruções do repositório e os arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [suporta arquivos de instruções usando outros padrões][custom-instructions-support], incluindo AGENTS.md e CLAUDE.md.

### Boas práticas para gerenciar arquivos de instruções

Uma conversa completa sobre como criar arquivos de instruções está além do escopo deste workshop. Porém, os exemplos fornecidos no projeto mostram uma abordagem representativa. Em linhas gerais:

- Mantenha as instruções em `copilot-instructions.md` focadas em orientações do projeto, como descrição do que está sendo desenvolvido, estrutura do projeto e padrões globais de código.
- Use arquivos `*.instructions.md` para fornecer instruções específicas de tipos de arquivo (testes unitários, componentes Astro, camada de dados) ou tarefas específicas.
- Use linguagem natural. Mantenha as orientações claras e forneça exemplos de como o código deve ou não deve ser.

Não existe uma única maneira específica de criar arquivos de instruções, assim como não existe uma única maneira de usar IA. A experimentação mostrará o que funciona melhor no seu projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, talvez você veja arquivos para vários tipos de tarefas, incluindo [atualizações da interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada interface expõe esse recurso de modo diferente (por exemplo, **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI). A lição da interface em uso indicará isso quando for relevante.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório cheio de arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizadas deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos pelo repositório — há um `copilot-instructions.md` principal e uma coleção de arquivos `*.instructions.md` para várias tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observando a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada **GitHub Actions Workflows**. Essas orientações se aplicam a todas as interações com o Copilot.
3. Abra a pasta `.github/instructions` e navegue pelos arquivos. Observe que há instruções para arquivos Astro, para a camada de dados Drizzle, para testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no topo — ele define um glob relativo à raiz do repositório que determina quais arquivos recebem as instruções. Aqui, qualquer arquivo de teste TypeScript (por exemplo, um que corresponda a `**/*.test.ts`) será incluído.
5. Observe as instruções específicas para criar testes unitários deste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o fim. Observe os links para outros arquivos de instruções (como `unit-tests.instructions.md`) e para arquivos existentes no projeto. Isso permite dividir conjuntos maiores de instruções em partes menores e reutilizáveis e indicar ao Copilot exemplos a seguir. (Os caminhos ali são relativos ao arquivo de instruções, não à raiz do repositório.)

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de codificação do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários de documentação TSDoc e cabeçalhos de comentário no início dos arquivos.

## Adicionar um novo padrão ao repositório

A próxima etapa é a única edição necessária aqui: adicione uma regra global para que a documentação fique no código como comentários de documentação TSDoc e como cabeçalhos de comentário no início dos arquivos. O Cloud Agent usará essa regra ao trabalhar nas issues atribuídas a ele mais adiante neste ambiente.

Antes de editar, configure uma branch para trabalhar nela (o Cloud Agent lerá suas instruções a partir da branch definida como alvo da issue, mas você fará o commit das edições de forma organizada):

1. No terminal do Codespace, crie e mude para uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacamos anteriormente, `.github/copilot-instructions.md` foi criado para fornecer informações do projeto ao Copilot. Vamos garantir que os padrões de codificação do repositório estejam documentados para melhorar as sugestões de código.

1. Abra novamente `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, que deve estar próxima da linha 27. Observe como ela documenta os padrões de codificação — mas ainda não inclui uma regra para documentação no código, motivo pelo qual o auxiliar gerado não tinha comentários de documentação.
3. Adicione as linhas Markdown a seguir logo abaixo dos padrões existentes para instruir o Copilot a adicionar cabeçalhos de comentário no início dos arquivos e comentários de documentação TSDoc:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

> [!TIP]
> Como visto na lição anterior, arquivos de instruções podem ser criados no nível do repositório (`.github/copilot-instructions.md`) para orientação global ou como arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas. O arquivo do repositório é o local adequado para padrões globais, como a regra de comentários de documentação que você acabou de adicionar.

## Confirmar, enviar e mesclar sua atualização de instruções

O Cloud Agent lê os arquivos de instruções da branch definida como alvo da issue. Quando você atribuir uma issue ao Copilot no próximo exercício, o Copilot criará uma branch a partir de `main`, portanto, suas alterações nas instruções precisam chegar a `main` para que o agente as reconheça.

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e faça o merge. Depois disso, o Cloud Agent lerá essas instruções ao trabalhar nas issues atribuídas no próximo exercício.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, pode pular a criação da branch e confirmar diretamente em `main`. A etapa da branch foi incluída para que o workshop reproduza a forma como você lidaria com isso em um projeto real.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções deste projeto e adicionou um novo padrão global a `.github/copilot-instructions.md`. Você verá esse padrão aplicado nos pull requests que o Cloud Agent gerar ao longo do restante deste ambiente.

Em seguida, você [atribuirá sua primeira issue ao Copilot Cloud Agent][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — uma coleção de arquivos de instruções, agentes personalizados e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
