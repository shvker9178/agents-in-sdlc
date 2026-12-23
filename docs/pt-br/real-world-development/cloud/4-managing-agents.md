---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Mesmo que o agente de nuvem funcione de forma assíncrona e autônoma, é importante monitorar as tarefas. O [painel de agentes][agents-page] no GitHub permite ver todas as tarefas de agentes com pull requests abertos, explorar as operações realizadas e orientar uma sessão em andamento.

Neste exercício, você irá:

- explorar o painel de agentes para monitorar tarefas do agente de nuvem;
- orientar uma sessão ativa para solicitar funcionalidade adicional.

## Revisar as tarefas do agente de nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe a lista de tarefas no painel principal e no painel lateral. Você deverá ver as tarefas que atribuiu ao Copilot.
3. Selecione uma tarefa em execução e revise as etapas realizadas pelo Copilot.
4. Observe também o painel de pull request à direita.

> [!NOTE]
> As etapas exibidas variam conforme o estado do trabalho e a abordagem usada pelo Copilot.

## Orientar o agente de nuvem

Agora você solicitará que o Copilot inclua o modo claro enquanto trabalha no modo de alto contraste.

1. Selecione a sessão relacionada à adição do modo de alto contraste.
2. Aguarde até que a sessão indique que a configuração foi concluída e o trabalho começou.
3. No diálogo **Steer active session while Copilot is working**, adicione este prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe como o Copilot reconhece o prompt e o incorpora ao fluxo de trabalho.

## Deixar o Copilot trabalhar

O Copilot continuará trabalhando na tarefa atualizada e incorporará a nova solicitação ao seu fluxo.

## Resumo e próximos passos

Você explorou o painel de agentes do GitHub Copilot, o local central para monitorar e orientar tarefas do agente de nuvem. Agora você pode avançar para a revisão e a iteração nos pull requests criados pelo Copilot.

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
