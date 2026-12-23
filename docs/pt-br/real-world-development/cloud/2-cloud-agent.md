---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações não têm dificuldades com dívidas técnicas. Isso pode incluir problemas de segurança não resolvidos, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode executar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir o trabalho, ele gera um PR em rascunho para revisão por uma pessoa desenvolvedora.

Neste exercício, você explorará:

- como personalizar o ambiente para geração de código;
- como garantir que as operações sejam executadas com segurança;
- a importância de issues claramente definidas;
- como atribuir issues ao Copilot.

## Cenários

O Tailspin Toys precisa resolver parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em péssimo estado — e, como você perceberá, ela praticamente não existe. Como primeiro passo, eles gostariam que comentários TSDoc fossem adicionados a todas as funções exportadas da aplicação.

A equipe de design também quer melhorar a descoberta de jogos. Eles gostariam que a página de detalhes de cada jogo mostrasse jogos relacionados — outros títulos da mesma categoria — para que as pessoas possam continuar navegando. Não é necessário implementar uma solução final neste momento; basta algo utilizável para testes de aceitação da experiência.

## Introdução ao agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) pode executar tarefas em segundo plano, assim como uma pessoa desenvolvedora. Depois de atribuir uma [issue do GitHub ao Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions), o agente criará um pull request em rascunho, configurará o ambiente e começará a trabalhar. Você poderá acompanhar a sessão enquanto ela estiver em andamento ou depois que terminar.

## Configurar o ambiente de desenvolvimento

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente de trabalho. Esse ambiente pode ser personalizado por meio de um [workflow de configuração][setup-workflow] no arquivo `.github/workflows/copilot-setup-steps.yml`, executado antes que o agente comece a trabalhar.

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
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
      - name: Set up the database
        run: npm run db:setup
```

## Adicionar documentação

A documentação é importante, mas muitos projetos têm informações desatualizadas ou não têm documentação. Esse é um tipo de dívida técnica que frequentemente fica sem tratamento.

1. Acesse seu repositório no github.com em uma nova guia.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o **Title** como `Code lacks documentation`.
6. Defina o **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create**.
8. Na lateral direita, selecione **Assign to Copilot**.
9. Selecione **Assign**.

## Adicionar uma seção de jogos relacionados

A equipe de design quer adicionar uma seção de jogos relacionados à página de detalhes do jogo.

1. Crie uma nova issue em branco no repositório.
2. Defina o **Title** como `Show related games on the game details page`.
3. Defina o **Description** como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Selecione **Create** e atribua a issue ao Copilot.

## Resumo e próximos passos

Você explorou o agente de nuvem do GitHub Copilot e atribuiu tarefas que ele executará de forma assíncrona. Agora você pode avançar para a criação e o uso de agentes personalizados.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Melhores práticas do workflow de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
