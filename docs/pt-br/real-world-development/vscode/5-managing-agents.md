---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Exercício anterior: Agentes personalizados][previous-lesson] |
|:--|

Quando você coloca o GitHub Copilot no modo agente, ele trabalha de forma autônoma — explorando sua base de código, propondo alterações, editando arquivos e executando comandos. Como esse trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e cada edição de arquivo conforme elas acontecem. Você pode revisar cada diff em linha, aceitar ou rejeitar alterações individuais e orientar a conversa com prompts de acompanhamento para refinar ou ampliar o trabalho sem sair do editor.

Neste exercício, você vai:

- monitorar o trabalho do agente de acessibilidade em tempo real.
- revisar e aceitar as edições de arquivos propostas.
- orientar o agente durante a sessão para adicionar uma alternância de modo claro junto ao modo de alto contraste.

## Cenário

O agente personalizado de acessibilidade usado no [Exercício 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho está em andamento, a equipe de design retorna com uma solicitação adicional — eles também gostariam de uma alternância de modo claro para pessoas que considerem o tema padrão muito escuro. Em vez de iniciar uma nova conversa do zero, você orientará a sessão existente para ampliar o trabalho.

## Monitorar o progresso do Copilot

A visualização do Copilot Chat mostra cada etapa executada pelo agente — arquivos explorados, comandos executados e edições propostas. Cada edição aparece em linha no chat com um diff e controles **Keep** / **Undo**.

1. Retorne à visualização do Copilot Chat do Exercício 4.
2. Enquanto o agente trabalha, role o chat para acompanhar cada chamada de ferramenta. Você verá leituras de arquivos, edições e qualquer comando de terminal que ele solicite executar.
3. Quando o agente propor uma edição, o diff aparecerá em linha:
   - Selecione **Keep** para aceitar a alteração.
   - Selecione **Undo** para reverter a alteração e permitir que o agente faça outra tentativa.
4. Também é possível abrir o indicador **Files changed** na parte superior do chat para ver todos os arquivos modificados pelo agente durante esta sessão.

> [!NOTE]
> Se uma chamada de ferramenta solicitar permissão (por exemplo, para executar um comando de terminal), o agente pausará e mostrará uma solicitação **Allow**. Aprove somente os comandos com os quais você se sinta confortável.

5. Aguarde o agente concluir a implementação do modo de alto contraste. Você deverá ver uma mensagem final resumindo as alterações realizadas.

## Orientar o agente para adicionar o modo claro

Agora que o modo de alto contraste está implementado, você ampliará a mesma conversa para adicionar uma alternância de modo claro. Como está continuando a mesma sessão de chat, o agente mantém todo o contexto do trabalho anterior — incluindo os componentes alterados, a abordagem de estilo usada e o padrão de armazenamento local configurado.

1. Na entrada do Copilot Chat, envie o seguinte prompt de acompanhamento:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente retomará o trabalho, explorará as alterações já feitas e proporá adições para o modo claro.
3. Revise cada nova edição conforme ela aparecer, da mesma forma que fez para o modo de alto contraste. Use **Keep** ou **Undo** em cada diff.
4. Se o agente seguir uma direção indesejada — por exemplo, tentar refatorar a interface das alternâncias de modo que você não deseja — você pode interrompê-lo com o botão **Stop** ao lado da entrada do chat e enviar uma mensagem de acompanhamento que esclareça a intenção.

> [!TIP]
> Orientar uma sessão em andamento é mais rápido do que recomeçar. Use prompts de acompanhamento para solicitar ajustes ("simplify the CSS — use CSS variables instead of duplicating selectors"), corrigir o rumo ("don't add a third toggle, integrate light mode into the existing settings panel") ou ampliar o escopo ("also add keyboard shortcuts for both toggles").

## Revisar o conjunto de trabalho

Antes de confirmar o trabalho, faça uma rápida revisão de tudo que o agente alterou.

1. Abra a visualização **Source Control** no VS Code.
2. Revise a lista completa de arquivos alterados. Você deverá ver atualizações nos componentes Astro, estilos e testes relacionados.
3. Abra alguns dos arquivos alterados e examine os diffs. Confirme que os padrões de acessibilidade do agente personalizado estão presentes — atributos ARIA, navegação por teclado, HTML semântico e persistência via armazenamento local.
4. Quando estiver satisfeito, prepare e confirme as alterações pelo painel Source Control. Você as publicará na [próxima lição][next-lesson].

## Resumo e próximos passos

Você usou o modo agente do Copilot Chat para monitorar e orientar uma sessão em andamento — revisando cada edição de arquivo à medida que aparecia, aceitando ou rejeitando alterações e enviando prompts de acompanhamento para ampliar o trabalho sem perder o contexto.

Nesta lição, você explorou:

- como monitorar o trabalho de um agente em tempo real.
- como aceitar ou rejeitar edições individuais de arquivos.
- como orientar uma sessão durante o trabalho com prompts de acompanhamento.

Na [próxima lição][next-lesson], você publicará o trabalho de acessibilidade como um pull request e revisará as alterações produzidas pelo agente personalizado local ao longo deste laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo agente][agent-mode]

---

| [← Exercício anterior: Agentes personalizados][previous-lesson] | [Próximo exercício: Iterar sobre o trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
