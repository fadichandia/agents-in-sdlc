---
title: "Exercício 2 - GitHub Copilot Cloud Agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Instruções personalizadas][previous-lesson] |
|:--|

Provavelmente, existem poucas organizações — ou nenhuma — que não enfrentem dívida técnica. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog porque simplesmente não havia tempo para implementá-las. O GitHub Copilot Cloud Agent foi criado para executar tarefas como atualizar código e adicionar funcionalidades de forma totalmente autônoma. Quando o agente conclui seu trabalho, ele gera um PR em rascunho pronto para revisão por uma pessoa desenvolvedora. Isso permite delegar tarefas repetitivas e acelerar o processo de desenvolvimento, liberando as pessoas desenvolvedoras para se concentrar em itens de maior abrangência.

Você explorará os seguintes pontos com o Copilot Cloud Agent:

- personalizar o ambiente para gerar código.
- garantir que as operações sejam realizadas com segurança.
- a importância de issues com escopo claro.
- atribuir issues ao Copilot.

## Cenários

A Tailspin Toys tem uma dívida técnica que gostaria de resolver. Os profissionais contratados inicialmente para criar a primeira versão do site deixaram a documentação em um estado inadequado — e, na prática, ela está totalmente ausente. Como primeira etapa, gostariam de ver comentários de documentação TSDoc adicionados a todas as funções exportadas do aplicativo.

Além disso, a equipe de design está pronta para melhorar a descoberta de jogos. Gostariam que a página de detalhes de cada jogo mostrasse jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Ainda não precisam de uma implementação refinada; querem algo que possam usar para testes de aceitação da experiência do usuário. Esta é uma questão bloqueadora, mas há outros problemas com prioridade maior no momento.

Esses são exemplos de tarefas que podem ser facilmente despriorizadas e são adequadas para serem atribuídas ao Copilot Cloud Agent. O Copilot Cloud Agent poderá trabalhá-las de forma assíncrona, permitindo que a pessoa desenvolvedora cuide de outras tarefas e depois retorne para revisar o trabalho do Copilot e garantir que tudo esteja correto.

## Apresentando o GitHub Copilot Cloud Agent

O [GitHub Copilot Cloud Agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, da mesma forma que uma pessoa desenvolvedora faria. E, assim como ao trabalhar com uma pessoa, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Depois da atribuição, o Copilot cria um pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar na tarefa. Você pode acompanhar a sessão do Copilot enquanto ela estiver em andamento ou depois de concluída. Quando a solução proposta estiver pronta para revisão, o Copilot marcará você no pull request.

## A importância de instruções com escopo adequado

Não há mágica no GitHub Copilot — você não pode deixar de pensar. Até operações aparentemente simples têm complexidade quando suas camadas são examinadas, portanto, [tenha cuidado ao definir o escopo das tarefas para o Copilot Cloud Agent][cloud-agent-best-practices]. Trate-o como um par de programação com IA: trabalhe em etapas, aprenda, experimente e adapte-se conforme necessário. Os fundamentos de desenvolvimento de software não mudam com o uso de IA generativa.

## Instruções personalizadas neste repositório

Os exercícios anteriores apresentaram as instruções personalizadas e mostraram como elas orientam o Copilot. Se você já fez uma prática de instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para dar uma olhada rápida. Antes de atribuir trabalho ao Copilot Cloud Agent, faça uma leitura somente dos arquivos de instruções já incluídos neste repositório para observar seus efeitos depois.

Abra os seguintes arquivos na interface web do GitHub do seu repositório ou em um Codespace já em execução:

- `.github/copilot-instructions.md` - Revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários de documentação TSDoc.
- `.github/instructions/unit-tests.instructions.md` - Observe o frontmatter `applyTo`, que delimita essas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation` ao Cloud Agent na próxima seção, observe no pull request resultante os comentários de documentação TSDoc, as convenções de TypeScript e os cabeçalhos de comentários — estes vêm desses arquivos de instruções. Retomaremos esse ponto ao revisar PRs em um exercício posterior.

## Configurar o ambiente de desenvolvimento do Copilot Cloud Agent

Criar código, independentemente de quem esteja envolvido, normalmente exige um ambiente específico e scripts de configuração. Isso também vale ao atribuir tarefas ao Copilot, que executa tarefas de forma semelhante a uma pessoa engenheira de software.

O Cloud Agent usa o [GitHub Actions][github-actions] como ambiente ao realizar seu trabalho. É possível personalizar esse ambiente criando um [fluxo de trabalho de configuração especial][setup-workflow], configurado no arquivo `.github/workflows/copilot-setup-steps.yml`, para executá-lo antes de o Copilot começar. Isso permite acesso às ferramentas e dependências necessárias de desenvolvimento. Esse fluxo já foi pré-configurado para o laboratório, facilitando o percurso e permitindo esta experiência de aprendizado. Ele garante que o Copilot tenha acesso ao Node.js, às dependências do projeto, aos binários do navegador para testes ponta a ponta e ao banco de dados SQLite migrado e populado para o único aplicativo Astro:

```yaml
name: "Copilot Setup Steps"

# Allows you to test the setup steps from your repository's "Actions" tab
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Set the permissions to the lowest permissions possible needed for *your steps*. Copilot will be given its own token for its operations.
    permissions:
      # If you want to clone the repository as part of your setup steps, for example to install dependencies, you'll need the `contents: read` permission. If you don't clone the repository in your setup steps, Copilot will do this for you automatically after the steps complete.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Frontend / app setup - Node.js (the whole app is now Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migrate + seed the local SQLite database so builds and tests have data.
      - name: Set up the database
        run: npm run db:setup
```

Ele se parece com qualquer outro arquivo de fluxo de trabalho, mas tem alguns pontos importantes:

- Contém um único job chamado `copilot-setup-steps`. Esse job é executado no GitHub Actions antes o Copilot começar a trabalhar no pull request.
- Observe o gatilho `workflow_dispatch`, que permite executar o fluxo manualmente na aba **Actions** do repositório. Isso é útil para testar se o fluxo funciona antes de esperar que o Copilot o execute.

## Adicionar documentação

Embora todos entendam a importância da documentação, a maioria dos projetos tem informações desatualizadas ou não possui documentação. Esse tipo de dívida técnica muitas vezes não é resolvida, reduzindo a produtividade e dificultando a manutenção da base de código ou a integração de novas pessoas desenvolvedoras. Felizmente, o Copilot se destaca na criação de documentação, e esta é uma issue perfeita para atribuir ao Copilot Cloud Agent. Ele trabalhará em segundo plano para gerar a documentação necessária. Em um exercício futuro, você retornará para revisar o trabalho.

1. Acesse seu repositório no github.com em uma nova aba do navegador.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo da nova issue.
4. Selecione **Blank issue** para criar a nova issue.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina a **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

   ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione a aba **Pull Requests**.
11. Abra o novo pull request (PR), que terá um título semelhante a `[WIP]: Code lacks documentation`. Se um novo PR não aparecer na lista, aguarde alguns instantes e atualize a janela.
12. Depois de alguns minutos, você deverá ver que o Copilot criou uma lista de tarefas.

> [!NOTE]
> Pode levar alguns minutos até a lista de tarefas do Copilot aparecer no PR. O Copilot está criando seu ambiente (executando o fluxo destacado anteriormente), analisando o projeto e determinando a melhor abordagem para resolver o problema.

13. Revise a lista e as tarefas que serão concluídas.
14. Role a linha do tempo do pull request até ver uma atualização indicando que o Copilot começou a trabalhar na issue.
15. Selecione o botão **View session**.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para ver o indicador atualizado.

16. Observe que você pode percorrer a sessão ao vivo e ver como o Copilot está resolvendo o problema. Isso inclui explorar o código e entender o estado, pausar para pensar e decidir o plano adequado e criar código.

Esse processo provavelmente levará vários minutos. Um dos principais objetivos do Copilot Cloud Agent é permitir que ele execute tarefas de forma assíncrona, liberando você para se concentrar em outros trabalhos. Vamos aproveitar esse recurso atribuindo outra tarefa ao Copilot Cloud Agent e direcionando sua atenção para escrever código que adicione recursos ao aplicativo.

## Adicionar uma seção de jogos relacionados à página de detalhes do jogo

Como destacamos, uma das grandes vantagens do Copilot Cloud Agent é a capacidade de dividir o trabalho, permitindo que você se concentre em um conjunto de tarefas enquanto ele trabalha em outro. Adicionar uma seção de jogos relacionados à página de detalhes pode não levar muito tempo, mas esse tempo poderia ser usado em outras tarefas. Vamos atribuí-la ao Copilot Cloud Agent!

1. Retorne ao seu repositório no github.com.
2. Selecione a aba **Issues**.
3. Selecione **New issue** para abrir a caixa de diálogo de nova issue.
4. Selecione **Blank issue** para usar o modelo em branco.
5. Defina o **Title** como `Show related games on the game details page`.
6. Defina a **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create** para criar a issue.
8. À direita, selecione **Assign to Copilot** para abrir a caixa de diálogo de atribuição.

   ![Atribuindo o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Pouco depois, você deverá ver um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando!

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot agora está trabalhando diligentemente em sua segunda solicitação! O Copilot Cloud Agent funciona de maneira semelhante a uma pessoa engenheira de software, portanto, você não precisa monitorá-lo ativamente; em vez disso, revise o trabalho quando ele estiver concluído. Vamos direcionar nossa atenção à criação e ao uso de agentes personalizados.

## Resumo e próximos passos

Este exercício explorou o [GitHub Copilot Cloud Agent][copilot-agents]. Com o Cloud Agent, você pode atribuir issues ao Copilot para que ele execute tarefas de forma assíncrona. Você pode usá-lo para resolver dívidas técnicas, criar novos recursos ou ajudar a migrar código de um framework para outro.

Você explorou estes conceitos:

- personalizar o ambiente para gerar código.
- garantir que as operações sejam realizadas com segurança.
- a importância de issues com escopo claro.
- atribuir issues ao Copilot.

Com o Cloud Agent trabalhando diligentemente em segundo plano, agora podemos direcionar nossa atenção à criação e ao uso de agentes personalizados. [O Copilot Cloud Agent também pode usar servidores MCP][cloud-agent-mcp] e tem instruções personalizadas disponíveis, que exploramos em exercícios anteriores.

## Recursos

- [Sobre o Copilot Cloud Agent][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do fluxo de configuração do Copilot Cloud Agent][cloud-agent-best-practices]

| [Próximo exercício: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
