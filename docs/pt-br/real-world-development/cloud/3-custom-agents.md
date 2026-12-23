---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

Os [agentes personalizados][custom-agents-concept] no GitHub Copilot permitem criar assistentes de IA especializados para tarefas ou áreas específicas do seu fluxo de desenvolvimento. Ao definir agentes por meio de arquivos Markdown na pasta `.github/agents` do repositório, você pode fornecer ao Copilot instruções, práticas recomendadas, padrões de código e conhecimento específico que orientam seu trabalho.

Os agentes personalizados são definidos por arquivos Markdown em `.github/agents`, ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento e as instruções do agente.

### Agentes personalizados comparados com habilidades de agentes

Há uma sobreposição lógica entre agentes personalizados e [habilidades de agentes][agent-skills-concept]. Ambos são definidos principalmente por arquivos Markdown e instruem uma IA sobre como executar operações. Uma separação prática é: um **agente personalizado** é o trabalhador, e as **habilidades** são ferramentas.

Neste laboratório, o agente personalizado de acessibilidade revisa e atualiza o site seguindo diretrizes de acessibilidade.

> [!NOTE]
> Não há uma única maneira correta de criar um agente personalizado. Como em tudo relacionado a IA, teste e iterar para encontrar o que funciona melhor em seu ambiente.

## Revisar o agente personalizado de acessibilidade

Um agente personalizado para acessibilidade já foi criado para você.

1. Abra `.github/agents/accessibility.md`.
2. Observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> Os campos `name` e `description` no frontmatter são obrigatórios.

3. Revise as seções seguintes, que apresentam responsabilidades essenciais, práticas de acessibilidade, exemplos de código e armadilhas comuns.

## Criar e atribuir uma issue

O painel de agentes é o local central para trabalhar com todos os agentes disponíveis no seu ambiente.

1. Acesse seu repositório.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Add high contrast mode to website`.
6. Defina o **Description** como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.
9. Selecione **Accessibility agent** na lista de agentes personalizados.

   ![Captura de tela da atribuição no agente de nuvem, com agente personalizado e acessibilidade destacados](../../../_images/ex5-select-custom-agent.png)

10. Selecione **Assign**.

## Resumo e próximos passos

Você explorou agentes personalizados no GitHub Copilot e criou uma issue para que um agente especializado implemente o modo de alto contraste. Agora você pode avançar para o monitoramento e a orientação da sessão do agente.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados em sua organização][org-custom-agents]
- [Preparar o uso de agentes personalizados em sua empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
