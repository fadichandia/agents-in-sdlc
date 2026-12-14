---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternâncias para os modos de alto contraste e claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como foi destacado várias vezes, os fundamentos de design de software e DevOps não mudam com o uso de IA generativa. Sempre queremos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, vamos revisar as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de ativar a revisão para o restante da equipe.

## Segurança e GitHub Copilot Cloud Agent

Como o Copilot Cloud Agent executa suas tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram implementadas para garantir que tudo permaneça seguro. Elas incluem:

- O Copilot tem acesso somente de leitura ao repositório e acesso de escrita **somente** à branch que usará para o código.
- O Cloud Agent é executado dentro do GitHub Actions, onde cria um ambiente separado e temporário para trabalhar.
- Todos os fluxos de trabalho do GitHub Actions exigem aprovação de uma pessoa antes de serem executados.
- O [acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisar a documentação gerada

Vamos começar explorando o primeiro pull request (PR) gerado pelo GitHub Copilot Cloud Agent — a adição de documentação ao código. Você realizará esta tarefa usando a interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar o PR, você pode notar um aviso de que o GitHub Copilot foi bloqueado por um firewall. Isso **é esperado**, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive chamadas a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do Copilot Cloud Agent][agent-firewall].

1. Retorne ao seu repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra o pull request com título semelhante a **Add missing documentation** ou outro mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request conterá o indicador **[WIP]**. Nesse caso, aguarde a conclusão do trabalho pelo Copilot. Isso pode levar alguns minutos; aproveite para fazer uma pausa ou refletir sobre tudo o que aprendeu até agora.

4. Quando o pull request estiver pronto, selecione a aba **Files changed** e revise as alterações.

   ![Aba Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código recém-atualizado, que inclui os novos comentários de documentação TSDoc e outras documentações. As alterações exatas podem variar.

   Ao examinar as alterações, procure comentários de documentação TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados que você revisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à aba **Conversation** e role a página.
7. Você deverá ver um indicador de que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Botão Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. Os fluxos de trabalho deverão ser colocados em fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto deverão passar para o único aplicativo Astro. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em um pull request não é um processo unilateral. Você também pode marcar o Copilot em comentários — como faria com outros membros da equipe — no pull request ou em comentários em linhas específicas do código. O Copilot verá esses comentários e iniciará outra sessão para resolvê-los. Como os resultados não são determinísticos, não forneceremos um texto prescritivo para solicitar alterações. Alguns exemplos do que pedir ao Copilot para atualizar incluem:

- Adicionar cabeçalhos de comentário ao início de cada arquivo de código com uma breve descrição de sua finalidade.
- Adicionar comentários de documentação TSDoc aos arquivos TypeScript e Astro.
- Criar um README com uma descrição da estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e marque **@copilot**, como faria com qualquer usuário. Use uma das sugestões acima ou outra melhora que você queira ver na base de código.
2. Selecione **View Session** para observar o Copilot executar o trabalho. Observe como ele inicia uma nova sessão para aplicar as atualizações.
3. Você pode selecionar **Back to pull request** para retornar ao pull request.

   ![Link Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as alterações, você deverá ver um novo commit no pull request.
5. Selecione a aba **Files changed** para revisar as alterações.

Sinta-se à vontade para continuar iterando até ficar satisfeito. Quando estiver satisfeito, poderá mudar o PR de rascunho para pronto para revisão e mesclá-lo na branch principal.

![Opção Convert PR to ready](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Vamos voltar ao PR que o Copilot gerou para resolver a issue sobre mostrar jogos relacionados na página de detalhes do jogo.

1. Retorne ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Show related games on the game details page** ou outro mais específico.
4. Selecione a aba **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que estão corretas, retorne à aba **Conversation** e role a página.
6. Você deverá ver um indicador de que alguns fluxos de trabalho aguardam aprovação.
7. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Botão Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. Os fluxos de trabalho deverão ser colocados em fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto deverão passar para o único aplicativo Astro. Isso pode levar alguns minutos.
9. **Opcional:** você pode mudar para essa branch no seu Codespace e executar um teste manual do recurso de jogos relacionados. Acesse seu Codespace, abra o terminal e execute os seguintes comandos (substitua `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo, **copilot/fix-8**):

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

O Copilot criou o recurso de jogos relacionados! Assim como antes, você pode trabalhar iterativamente com o Copilot Cloud Agent para solicitar atualizações. Por exemplo, talvez queira pedir ao Copilot que ajuste a quantidade de jogos relacionados exibida ou garanta a inclusão de cabeçalhos de comentário e comentários de documentação TSDoc (lembre-se: esta atribuição foi feita **antes** de você atualizar as instruções personalizadas). Como antes, você pode fazer essas solicitações adicionando um comentário na aba **Conversation**, e o Copilot iniciará uma nova sessão.

## Revisar os recursos de acessibilidade

Por fim, vamos revisar os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Este PR deverá incluir tanto o modo de alto contraste atribuído no Exercício 3 quanto o modo claro solicitado no Mission Control no Exercício 4.

1. Retorne ao seu repositório no GitHub.com.
2. Selecione a aba **Pull Requests**.
3. Selecione o PR cujo título seja semelhante a **Add high contrast mode to website** ou outro mais específico.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, o pull request conterá o indicador **[WIP]**. Nesse caso, aguarde a conclusão do trabalho pelo Copilot. Isso pode levar alguns minutos.

4. Selecione a aba **Files changed** para revisar o código gerado.
5. Revise a implementação, prestando atenção especial a:
   - Os componentes da interface de alternância entre modos.
   - O uso do armazenamento local para persistir as preferências do usuário.
   - As alterações de CSS ou estilo dos modos de alto contraste e claro.
   - Os atributos de acessibilidade (rótulos ARIA, navegação por teclado etc.).
   - Qualquer código JavaScript/TypeScript que gerencie a troca de modos.

6. Depois de revisar as atualizações e confirmar que estão corretas, retorne à aba **Conversation** e role a página.
7. Você deverá ver um indicador de que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos de trabalho aguardando aprovação, selecione **Approve and run workflows**.

   ![Botão Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. Os fluxos de trabalho deverão ser colocados em fila na seção de verificações do pull request. Se tudo estiver correto, as verificações do projeto deverão passar para o único aplicativo Astro. Isso pode levar alguns minutos.
10. **Opcional:** você pode mudar para essa branch no seu Codespace e testar manualmente os recursos de acessibilidade. Acesse seu Codespace, abra o terminal e execute os seguintes comandos (substitua `<branch-name>` pelo nome da branch criada pelo Copilot):

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    Depois, inicie o aplicativo e teste as alternâncias de modo de alto contraste e claro no navegador para confirmar que funcionam como esperado e persistem após recarregar a página.

Observe como o agente personalizado de acessibilidade ajudou a orientar o Copilot para implementar esses recursos seguindo boas práticas de acessibilidade. Se encontrar questões de acessibilidade ou melhorias, marque **@copilot** em um comentário para solicitar atualizações, como fez nos PRs anteriores.

## Exercício opcional — continue delegando

O Cloud Agent funciona melhor quando você pode entregá-lo itens reais do backlog e direcionar sua atenção para outros assuntos. Para criar esse hábito, registre mais algumas issues no repositório e atribua-as ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiadores na página de detalhes do jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos auxiliares de acesso a dados.

## Resumo

Você concluiu o ambiente do Cloud Agent. Ao longo destas lições, você:

- **inspecionou os arquivos de instruções personalizados fornecidos pelo repositório** para observar seu efeito na saída do Cloud Agent.
- **atribuiu issues ao Copilot Cloud Agent** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona.
- **criou e usou um agente personalizado** para acessibilidade, adicionando alternâncias para os modos de alto contraste e claro.
- **usou a página de agentes do Copilot como Mission Control** para monitorar e orientar a sessão de acessibilidade durante o trabalho.
- **revisou e iterou nos pull requests do Cloud Agent**, marcando `@copilot` para solicitar alterações e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o ambiente do Cloud Agent. Se quiser continuar explorando, os outros ambientes complementam o que você praticou aqui:

- 🖥️ **[Ambiente do VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Ambiente do CLI](../../cli/)** — realize duas alterações revisadas pelo terminal com os modos Plan e Autopilot, skills de agente, um agente personalizado de QA, Playwright MCP, Agent Merge e uma ponte opcional `/delegate` de volta ao Cloud Agent.

No seu próprio repositório, experimente estas ideias:

- Atribua uma issue de refatoração ou cobertura de testes ao Cloud Agent.
- Crie um agente personalizado para outra área.
- Configure `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do fluxo de configuração do Copilot Cloud Agent][cloud-agent-best-practices]
- [Configurar o firewall do Copilot Cloud Agent][agent-firewall]

---

| [← Exercício anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
