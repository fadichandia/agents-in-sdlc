---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios do Copilot Cloud Agent, você precisa preparar tudo. Criará sua própria cópia do repositório Tailspin Toys e abrirá um [Codespace][codespaces] para editar arquivos de instruções e revisar o trabalho produzido pelo Cloud Agent.

## Configurar o repositório do laboratório

Para criar uma cópia do repositório para o código que você desenvolverá, faça uma instância a partir do [modelo][template-repository]. A nova instância conterá todos os arquivos necessários para o laboratório e você a usará durante os exercícios.

1. Em uma nova janela do navegador, acesse o [modelo da Tailspin Toys][tailspin-template].
2. Crie sua própria cópia do repositório selecionando o botão **Use this template** na página do repositório do laboratório. Depois, selecione **Create a new repository**.

   ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando do workshop como parte de um evento conduzido pelo GitHub ou pela Microsoft, siga as instruções fornecidas pelos mentores. Caso contrário, crie o novo repositório em uma organização em que você tenha acesso ao GitHub Copilot.

   ![Configurações do modelo do repositório](../../../_images/ex0-repository-settings.png)

4. Anote o caminho do repositório criado (**organization-or-user-name/repository-name**), pois você o utilizará mais adiante no laboratório.

## Criar um Codespace

Em seguida, você usará um Codespace para concluir os exercícios do laboratório.

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código diretamente no navegador. Ele oferece um IDE completo com suporte a várias linguagens de programação, extensões e ferramentas.

1. Acesse o repositório recém-criado.
2. Selecione o botão verde **Code**.

   ![Botão verde Code](../../../_images/ex0-code-button.png)

3. Selecione a aba **Codespaces** e o botão **+** para criar um novo Codespace.

   ![Criação de um novo Codespace](../../../_images/ex0-create-codespace.png)

A criação do Codespace levará vários minutos, embora ainda seja muito mais rápido do que instalar manualmente todos os serviços! Enquanto isso, você pode explorar outros recursos do GitHub Copilot, tema da próxima etapa.

> [!CAUTION]
> Você retornará ao Codespace em um exercício futuro. Por enquanto, mantenha-o aberto em uma aba do navegador.

> [!NOTE]
> Este workshop foi criado para funcionar em um Codespace ou em um [dev container][dev-containers] local. Ambos garantem que o ambiente tenha todos os pré-requisitos necessários para uma experiência tranquila. Se preferir executar localmente, abra o repositório clonado no VS Code e selecione **Reopen in Container** quando solicitado — o VS Code criará o mesmo dev container usado pelo Codespace.

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
## Resumo

Parabéns, você criou uma cópia do repositório do laboratório! Também iniciou o processo de criação do Codespace, que será usado enquanto você trabalha com o Copilot Cloud Agent.

## Próxima etapa

Vamos adicionar instruções personalizadas que o Cloud Agent seguirá. Continue para o [Exercício 1 - Instruções personalizadas][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Introdução aos Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
