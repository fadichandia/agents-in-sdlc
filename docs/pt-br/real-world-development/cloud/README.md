---
slug: pt-br/real-world-development/cloud
title: "GitHub Copilot Cloud Agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Cloud Agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** permite que o GitHub Copilot trabalhe de forma assíncrona na nuvem. Você atribui trabalho no GitHub e o Cloud Agent o executa em segundo plano — explorando o repositório, fazendo alterações e abrindo um pull request — enquanto você fica livre para realizar outras atividades.

Ao longo destes exercícios, você adicionará instruções personalizadas que o Cloud Agent seguirá, atribuirá uma issue do GitHub e permitirá que ele implemente o trabalho. Você revisará e usará agentes personalizados para orientar sua abordagem, monitorará e direcionará sessões pelo painel de agentes e finalizará revisando seus pull requests e iterando sobre os resultados.

## Exercícios

| Exercício | Tema | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e Codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione instruções personalizadas que o Cloud Agent seguirá |
| [2. Cloud Agent][ex2] | Agente assíncrono | Atribua issues ao GitHub Copilot Cloud Agent |
| [3. Agentes personalizados][ex3] | Agentes especializados | Revise e use agentes personalizados |
| [4. Gerenciando agentes][ex4] | Monitoramento | Monitore e direcione sessões de agentes |
| [5. Iteração][ex5] | Revisão | Revise PRs, itere sobre o trabalho do Copilot e escolha próximos passos |

## Pré-requisitos

Antes de participar deste workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] O Copilot Cloud Agent habilitado para sua conta ou organização

> [!TIP]
> Não tem um plano pago? Pessoas estudantes verificadas podem usar o GitHub Copilot gratuitamente por meio do [GitHub Education][callout-student-plan-education]. O plano **Copilot Student** inclui o agente, MCP, revisão de código e recursos do Copilot CLI usados neste workshop — para que você possa concluir todos os ambientes com ele.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> O Cloud Agent está disponível nos planos **Copilot Student, Pro, Pro+, Business e Enterprise** — todos, exceto o Copilot Free. No Copilot Business ou Enterprise, um administrador deve habilitá-lo para sua organização.

> [!NOTE]
> O MCP não é abordado neste ambiente. Para explorar o uso de servidores MCP com o Copilot, consulte o [ambiente do CLI](../cli/) ou o [ambiente do VS Code](../vscode/).

## Começar

**[Começar pelo Exercício 0: Pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
