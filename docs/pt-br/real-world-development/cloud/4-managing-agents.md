---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você pediu ao Copilot Cloud Agent que assumisse três tarefas separadas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Embora o Cloud Agent tenha sido criado para operar de forma assíncrona e autônoma, a capacidade de monitorar essas tarefas continua importante.

Há várias ferramentas disponíveis para gerenciar tarefas atribuídas ao Cloud Agent, incluindo a [página de agentes][agents-page] no GitHub.com. Neste centro de controle, você pode ver todas as tarefas dos agentes com pull requests (PRs) abertos. É possível explorar as operações executadas e até orientar uma sessão em andamento para ajudar a conduzi-la.

Nesta lição, você vai:

- explorar a página de agentes para monitorar tarefas do Cloud Agent.
- orientar uma sessão em andamento para solicitar funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a tarefa de criar um modo de alto contraste, a equipe decidiu que seria uma boa oportunidade também adicionar um modo claro. Como o trabalho já estava atualizando o estilo do site e adicionando a funcionalidade de alternância, parecia lógico incluir esse recurso. Você deseja orientar o trabalho do agente para garantir que ele também adicione o modo claro junto ao modo de alto contraste.

## Revisar tarefas do Copilot Cloud Agent

Vamos verificar o estado atual de todas as tarefas atribuídas ao Copilot Cloud Agent.

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel esquerdo. Você deverá ver as tarefas atribuídas ao Copilot, incluindo:
   - Atualização da documentação da base de código.
   - Geração de APIs para modificar jogos.
   - Adição de um modo de alto contraste ao site.
3. Selecione uma das tarefas em execução. Revise as tarefas realizadas pelo Copilot. Elas podem incluir:
   - Extração do código do repositório.
   - Criação do ambiente para o Copilot trabalhar.
   - Configuração de servidores MCP.
   - Execução de várias etapas para concluir a tarefa atribuída.

> [!NOTE]
> As etapas exatas listadas variam conforme o estado do trabalho do Copilot e a abordagem que ele adotou.

4. Observe também o painel de pull request (PR) à direita. Ele permite visualizar o PR e os arquivos alterados para monitoramento adicional.

## Orientar o Cloud Agent

Agora que você viu as tarefas ativas, vamos pedir ao Copilot que inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão referente à adição do modo de alto contraste. O título exato varia conforme o nome usado pelo Copilot e o estado atual do trabalho.

   ![Sessão de acessibilidade no Mission Control](../../../_images/ex6-accessibility-session.png)

2. Observe a sessão por alguns minutos, até indicar que concluiu a configuração e começou o trabalho. Você saberá que isso ocorreu quando começar a ver mensagens semelhantes às exibidas abaixo.
3. Na caixa de diálogo **Steer active session while Copilot is working**, adicione o seguinte prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Captura de tela da tarefa do Cloud Agent na página de agentes, com a caixa de diálogo para orientar a sessão ativa do Copilot enquanto ele trabalha destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo.

## Deixar o Copilot realizar o trabalho

Como antes, o Copilot começa a trabalhar na tarefa atualizada! Ele incorporará a nova solicitação ao fluxo depois de concluir a etapa específica em que estava trabalhando quando você enviou a mensagem.

Como antes, isso levará alguns minutos, então é um bom momento para fazer uma pausa e refletir sobre tudo o que você aprendeu e explorou até agora.

## Resumo e próximos passos

Este exercício explorou a página de agentes do Copilot, seu centro central para monitorar e orientar tarefas do GitHub Copilot Cloud Agent. Neste Mission Control, você pode acompanhar todas as tarefas ativas e concluídas, revisar o trabalho realizado e até redirecionar tarefas em andamento para ajustar o escopo ou fornecer orientação adicional.

Você explorou estes conceitos:

- o Mission Control e a página de agentes para monitorar tarefas do Cloud Agent.
- o redirecionamento de uma sessão em andamento para solicitar funcionalidade adicional.

Enquanto o Copilot conclui o trabalho nos recursos de acessibilidade, podemos agora direcionar nossa atenção para [iterar nos pull requests criados pelo Copilot][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Exercício anterior: Agentes personalizados][previous-lesson] | [Próximo exercício: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
