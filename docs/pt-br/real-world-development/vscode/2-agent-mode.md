---
title: "Exercício 2 - Adicionar novas funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo as atualizações mais simples em um aplicativo normalmente exigem alterações em vários arquivos e operações como executar testes. Como pessoa desenvolvedora, seu fluxo envolve localizar todos os arquivos necessários, fazer alterações, executar os testes, depurar, descobrir qual arquivo ficou faltando, fazer outra atualização... A lista continua.

É nesse ponto que entra o modo agente do Copilot.

O modo agente do Copilot foi criado para agir de maneira mais autônoma no IDE. Ele se comporta de forma semelhante a uma pessoa desenvolvedora: começa explorando a estrutura existente do projeto, realiza as atualizações necessárias, executa tarefas como testes e corrige automaticamente erros encontrados. Vamos explorar como usar o modo agente para introduzir novas funcionalidades no site.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o Cloud Agent foram criados para dois tipos diferentes de experiência. O modo agente executa as tarefas no IDE, permitindo ciclos rápidos de feedback e interação. O Cloud Agent foi desenvolvido como colega de programação, trabalhando de forma assíncrona como um membro da equipe e interagindo por meio de issues e pull requests.

Neste exercício, você aprenderá como:

- o modo agente do Copilot pode explorar o projeto, identificar os arquivos relevantes e aplicar alterações coordenadas.
- o modo agente do GitHub Copilot pode implementar novos recursos na interface e na camada de dados.
- revisar alterações e testes gerados pelo modo agente antes do merge na base de código.

## Cenário

À medida que a lista de jogos cresce, você quer permitir que as pessoas filtrem por categoria e editora. Você já adicionou um auxiliar de editoras no exercício anterior e agora concluirá o restante do trabalho na camada de dados, na interface e nos testes com o modo agente do Copilot.

## Executar o site da Tailspin Toys

Antes de fazer alterações, vamos explorar o site da Tailspin Toys para entender sua funcionalidade atual.

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com temática de desenvolvimento. Ele permite listar jogos e mostrar detalhes sobre eles. O site é um único aplicativo Astro que renderiza suas páginas como HTML estático no momento da compilação. As páginas consultam um banco de dados SQLite local diretamente no frontmatter por meio do Drizzle ORM — não há uma API de backend separada nem framework de interface no lado do cliente. Auxiliares reutilizáveis de acesso a dados ficam em `src/lib/`, e qualquer interatividade é adicionada por meio de um pequeno Astro `<script>` com escopo definido, usando APIs DOM padrão.

### Iniciar o site

Para facilitar a execução do site, uma tarefa `npm run dev` foi fornecida para iniciar o único servidor de desenvolvimento do Astro. Você pode executá-la no GitHub Codespace seguindo estas etapas:

1. Retorne ao Codespace. Você deverá estar de volta em `main` após o exercício anterior.
2. Abra uma nova janela de terminal no Codespace pressionando <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e mude para uma nova branch para este trabalho de filtragem:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Execute o seguinte comando para iniciar o site:

   ```bash
   npm run dev
   ```

   Quando o servidor de desenvolvimento do Astro estiver pronto, você deverá ver um banner indicando a URL, semelhante a:

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> Se uma caixa de diálogo solicitar a abertura de uma janela do navegador para `http://localhost:4321`, feche-a selecionando o **x**.

5. Abra o site mantendo pressionadas as teclas <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux) e selecionando o endereço do servidor Astro `http://localhost:4321` no terminal.

> [!NOTE]
> Ao usar um Codespace, selecionar um link de URL localhost no terminal do Codespace redirecionará automaticamente para `https://<your-codespace-name>-4321.app.github.dev/`. Esse é um túnel privado para o Codespace que agora hospeda o servidor web.

### Explorar o site

Depois que o site estiver em execução, você poderá explorar sua funcionalidade. Os principais recursos incluem:

- **Home Page**: mostra uma lista de jogos de tabuleiro com títulos, imagens e descrições.
- **Game Details Page**: ao selecionar um jogo, você será levado a uma página de detalhes com mais informações, incluindo título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abra o Copilot Chat**
>
> Antes de iniciar os exercícios abaixo, retorne ao Codespace, abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. A seleção de modo e modelo varia por exercício — cada etapa indicará isso quando necessário.

A implementação inicial do site está funcional, mas queremos aprimorá-la com novos recursos. Vamos começar revisando o backlog. Ao configurar o projeto a partir do modelo, um backlog de issues foi criado automaticamente — peça ao GitHub Copilot que mostre esses itens.

1. Selecione **Agent** no menu suspenso de agentes da visualização do Chat. O agente **Agent** planeja e implementa alterações em vários arquivos de forma autônoma, executa comandos de terminal e chama ferramentas.

   ![Captura de tela mostrando o seletor de agentes na visualização do Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos disponíveis.

> [!CAUTION]
> Os autores deste workshop não indicam preferência por um modelo específico. Durante a criação do workshop, usamos o Claude Sonnet 4.5 e, por isso, o incluímos nas instruções. Esperamos que as sugestões de código sejam relativamente consistentes para garantir uma boa experiência. Porém, como os modelos de linguagem grandes são probabilísticos, as sugestões podem diferir do que está indicado neste workshop. Isso é normal e esperado.

> [!NOTE]
> Devido à natureza probabilística dos modelos de linguagem grandes, o Copilot pode usar um comando MCP diferente, mas ainda deverá concluir a tarefa.

3. Pergunte ao Copilot sobre o backlog enviando o seguinte prompt:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando que lista todas as issues.
5. Revise a lista gerada.

Observe que o Copilot também priorizou os itens com base no que considera mais útil para o usuário.

## Revisar os arquivos de instruções

Antes de iniciar o agente para gerar o código, é uma boa oportunidade para revisar o arquivo de instruções que fornecerá contexto ao Copilot. Você aproveitará o arquivo [interface do usuário (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md), que contém contexto sobre como adicionar funcionalidades ao site.

1. No Codespace, acesse `.github/instructions/ui.instructions.md`.
2. Observe a orientação geral sobre como adicionar funcionalidades. Ela inclui:
   - Uma visão geral da arquitetura.
   - Princípios de design de componentes, testabilidade e acessibilidade.
   - Links para arquivos de instruções específicos para vários tipos de arquivo, incluindo:
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> Os arquivos de instruções permitem referenciar outros arquivos de instruções e arquivos do projeto. Os caminhos são relativos à localização do arquivo de instruções. Isso permite reutilização, quebra de instruções complexas em partes menores e fornecimento de exemplos e modelos.

## Implementar a funcionalidade de filtragem

Para concluir a filtragem, serão necessárias pelo menos três atualizações separadas no aplicativo:

- Adicionar ou aprimorar a lógica de filtragem restante na camada de dados (`src/lib/`)
- Adicionar ou atualizar testes para o comportamento da filtragem
- Atualizar a página de listagem dos jogos para introduzir a interface de filtragem

Além disso, os testes precisam ser executados — e aprovados — antes do merge na base de código. O modo agente do Copilot pode realizar essas tarefas! Vamos adicionar a funcionalidade.

1. Você pode continuar na conversa atual com o Copilot ou iniciar uma nova selecionando **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui** como arquivo de instruções.

   ![Captura de tela mostrando como selecionar o arquivo de instruções da interface](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado no menu suspenso de agentes da visualização do Chat.

   ![Captura de tela mostrando o seletor de agentes na visualização do Chat](../../../_images/shared-chat-mode-selector.png)

4. Confirme que **Claude Sonnet 4.5** continua selecionado como modelo.
5. Peça ao Copilot que implemente a funcionalidade com base na issue relacionada no backlog usando o seguinte prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe enquanto o Copilot começa explorando o projeto e localizando os arquivos associados à funcionalidade desejada. Você verá que ele encontra tanto os auxiliares da camada de dados quanto a interface e os testes. Em seguida, começa a modificar os arquivos e executar os testes.

   ![Captura de tela mostrando o Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Você observará que o Copilot executará várias tarefas, como explorar o projeto, modificar arquivos e executar testes. Isso pode levar alguns minutos, dependendo da complexidade da tarefa e da base de código. Durante o processo, talvez apareçam os botões **Keep** e **Undo** no editor de código. Quando o Copilot terminar, você terá uma opção **Keep** ou **Undo** para todas as alterações, portanto, não precisa selecioná-las enquanto o trabalho estiver em andamento.

7. Conforme solicitado pelo Copilot, selecione **Continue** para executar os testes.

   ![Captura de tela mostrando uma caixa de diálogo no painel do Copilot Chat perguntando se o usuário autoriza a execução dos testes](../../../_images/ex3-agent-mode-run-tests.png)

8. Você pode encontrar pausas e até ver alguns testes falharem durante o processo. Tudo bem! O Copilot alterna entre geração de código e testes até concluir a tarefa e não detectar mais erros.

   ![Captura de tela mostrando uma sessão concluída do Chat no modo agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

9. Explore o código gerado em busca de possíveis problemas.

> [!CAUTION]
> Lembre-se: sempre é importante revisar o código gerado pelo Copilot ou por qualquer ferramenta de IA.

10. Retorne ao navegador com o site em execução. Explore a nova funcionalidade!
11. Depois de confirmar que tudo funciona e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Parabéns! Neste exercício, exploramos como usar o modo agente do GitHub Copilot para adicionar novos recursos ao site da Tailspin Toys. Aprendemos como:

- o modo agente do GitHub Copilot pode implementar novos recursos na interface e na camada de dados.
- o modo agente do Copilot pode explorar o projeto, identificar arquivos relevantes e aplicar alterações coordenadas.
- revisar alterações e testes gerados pelo modo agente antes do merge na base de código.

Agora vamos [testar o recurso com o servidor MCP do Playwright][next-lesson] e abrir um pull request.

### Exercício bônus — implementar paginação

À medida que a lista de jogos cresce, será necessário habilitar a paginação. Usando as habilidades deste exercício, peça ao Copilot que atualize o site para implementar a paginação. Algumas questões a considerar:

- seguir as melhores práticas existentes, inclusive usar os arquivos de instruções existentes.
- decidir como implementar a paginação, se a pessoa usuária poderá selecionar o tamanho da página ou se ele será fixo.
- ao criar o prompt, fornecer ao Copilot a orientação necessária para produzir a implementação desejada.
- talvez seja necessário iterar com o GitHub Copilot, solicitar alterações e fornecer contexto. Esse é o fluxo normal ao trabalhar com o Copilot.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar][choose-mode]
- [Modo agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
