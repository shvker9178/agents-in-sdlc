---
title: "Exercício 1 - Instruções personalizadas (Agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser feita de determinada forma — ou houver informações importantes que o Copilot deva conhecer — esse contexto deve estar acessível. Os [arquivos de instruções][instruction-files] permitem fornecer essas orientações, para que o Copilot entenda não apenas **o que** você deseja, mas **como** deseja fazê-lo.

Neste exercício, você irá:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções com escopo de caminho;
- adicionar um novo padrão global para o repositório em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos ambientes do VS Code e da CLI, você não executará um prompt de antes/depois aqui — o agente de nuvem do Copilot funciona de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Você verá a influência do arquivo de instruções mais adiante neste ambiente, ao revisar os pull requests gerados pelo agente de nuvem.

## Arquivos de instruções

Como uma boa equipe de desenvolvimento, o Tailspin Toys possui um conjunto de diretrizes e requisitos para as práticas de desenvolvimento. Eles incluem:

- A camada de dados deve ter testes de unidade.
- A interface deve usar o modo escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo explicando sua finalidade.

Usando arquivos de instruções, você garantirá que o Copilot tenha as informações certas para executar as tarefas alinhadas às práticas destacadas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot, para que ele compreenda melhor seu estilo de código e seus requisitos.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot para **cada** solicitação relacionada ao repositório;
- arquivos `.github/instructions/*.instructions.md`, que podem ser usados para tarefas ou tipos de arquivos específicos.

> [!NOTE]
> Ao trabalhar em seu IDE, os arquivos de instruções são usados para geração de código no Copilot Chat — não para conclusões de código ou sugestões de próxima edição.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam arquivos de instruções tanto no nível do repositório quanto `*.instructions.md` com frontmatter `applyTo`.

## Explorar os arquivos de instruções deste projeto

Reserve um momento para ler os arquivos de instruções fornecidos por este repositório — há um arquivo central `copilot-instructions.md` e uma coleção de arquivos `*.instructions.md`. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Examine a breve descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra a pasta `.github/instructions` e observe as instruções para arquivos Astro, a camada de dados Drizzle, testes e outros componentes.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob que determina quais arquivos recebem essas instruções.
5. Leia as instruções específicas para criar testes de unidade.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicionar um novo padrão ao repositório

1. A partir do terminal do codespace, crie e selecione uma nova branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md`.
3. Localize a seção **Code formatting requirements**.
4. Logo abaixo das regras existentes, adicione:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Salve `copilot-instructions.md`.

## Confirmar, enviar e mesclar a atualização de instruções

O agente de nuvem lê os arquivos de instruções da branch usada pela issue. Quando atribuir uma issue ao Copilot no próximo exercício, ele criará a branch a partir de `main`, portanto suas alterações precisam estar em `main`.

1. Prepare e confirme as alterações:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra um pull request de `custom-instructions-cloud` para `main` no github.com e mescle-o.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e adicionou um novo padrão global ao repositório. Essa regra será usada nos pull requests gerados pelo agente de nuvem ao longo do restante deste ambiente.

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Melhores práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de instruções, agentes personalizados e recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
[awesome-copilot]: https://github.com/github/awesome-copilot
