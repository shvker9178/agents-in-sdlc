---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Nesta oficina, você trabalhou com o GitHub Copilot em várias tarefas para melhorar a experiência do usuário e adicionar funcionalidades. Vamos explorar as alterações de código e, quando necessário, fornecer comentários ao Copilot para aprimorar o trabalho.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo normal de DevOps.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem executa tarefas de forma assíncrona e sem supervisão direta, existem restrições de segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de escrita somente à branch usada para o código.
- O agente de nuvem é executado no GitHub Actions em um ambiente separado e temporário.
- Os workflows do GitHub Actions exigem aprovação humana antes da execução.
- [O acesso a recursos externos é limitado por padrão][agent-firewall], incluindo servidores MCP.

## Revisar a documentação gerada

1. Volte ao seu repositório no github.com.
2. Selecione **Pull Requests**.
3. Abra o pull request com um título semelhante a **Add missing documentation**.
4. Selecione a guia **Files changed** e revise as alterações.
5. Confira comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o pull request poderá conter a indicação **[WIP]**. Aguarde a conclusão da tarefa.

## Solicitar alterações ao GitHub Copilot

Você pode marcar o Copilot em comentários no pull request ou em comentários no código. O Copilot inicia uma nova sessão para tratar das solicitações.

1. Adicione um comentário solicitando uma alteração e marque **@copilot**.
2. Selecione **View Session** para acompanhar o trabalho.
3. Volte ao pull request após a conclusão.
4. Selecione **Files changed** e revise as alterações.

Quando estiver satisfeito, marque o PR como pronto e mescle-o na branch principal.

## Revisar os recursos relacionados a jogos

Retorne ao PR gerado para mostrar jogos relacionados na página de detalhes. Revise o código gerado e aprovar os workflows de verificação quando necessário.

## Revisar os recursos de acessibilidade

Revise o PR com os recursos de acessibilidade implementados pelo agente personalizado. Confira o modo de alto contraste, o modo claro, o armazenamento local, a navegação pelo teclado e os atributos ARIA.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, o pull request poderá conter a indicação **[WIP]**.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você entrega itens reais do backlog. Algumas ideias:

- Criar um formulário de interesse em apoiadores na página de detalhes do jogo.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o ambiente do agente de nuvem. Ao longo destas lições, você:

- inspeccionou os arquivos de instruções personalizados;
- atribuiu issues ao agente de nuvem do Copilot;
- criou e usou um agente personalizado;
- monitorou e orientou uma sessão pelo painel de agentes;
- revisou e iterou nos pull requests do Copilot.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[previous-lesson]: ../4-managing-agents/
[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
