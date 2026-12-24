<p align="center">
  <img src="icon.jpg" alt="Logo NestJS Full Color Theme" width="128">
</p>

<h1 align="center">NestJS Full Color Theme</h1>

<p align="center">Tema escuro, moderno e de alto contraste, com as cores do NestJS.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.5-0078D4"></a>
  <a href="https://github.com/estevam5s/nestjs-codes-vscode-theme/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/nestjs-codes-vscode-theme/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.13.0%2B-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-codes-vscode-theme">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.nestjs-codes-vscode-theme">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/nestjs-codes-vscode-theme/issues">Problemas</a>
</p>

Um tema escuro com cores vivas, pensado para telas de código com muito TypeScript e decoradores.

## Índice

- [Em números](#em-números)
- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Temas](#temas)
- [Como funciona](#como-funciona)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Problemas comuns](#problemas-comuns)
- [Perguntas frequentes](#perguntas-frequentes)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Outras extensões do autor](#outras-extensões-do-autor)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Em números

| | |
|---|---|
| Temas de cor | 1 escuro |
| Bibliotecas de terceiros | nenhuma |
| Roda código no editor | não, só arquivos de dados |
| VS Code mínimo | 1.13.0 |
| Versão | 0.0.5 |

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **nestjs full color theme** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.nestjs-codes-vscode-theme
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/nestjs-codes-vscode-theme/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.nestjs-codes-vscode-theme) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra a paleta de comandos com `Ctrl+K` seguido de `Ctrl+T` (no Mac, `Cmd+K` e `Cmd+T`).
2. Percorra a lista com as setas: o editor mostra cada tema na hora.
3. Aperte `Enter` no que preferir.

## Temas

![Prévia dos temas](docs/temas.png)

| Tema | Tipo |
|---|---|
| nestjs.codes | escuro |

## Como funciona

É só um arquivo de dados que o VS Code aplica. Nenhum código roda.

```mermaid
flowchart LR
  A[Você escolhe na lista] --> B[VS Code lê o arquivo JSON]
  B --> C[Cores do editor, do código e do terminal]
```

## Estrutura do repositório

```text
nestjs-codes-vscode-theme/
├── .github/               integração e publicação (2 arquivos)
├── docs/                  documentação completa (1 arquivo)
├── images/                imagens (1 arquivo)
├── scripts/               conferência antes de publicar (1 arquivo)
├── themes/                temas de cor (1 arquivo)
├── CHANGELOG.md           o que mudou em cada versão
└── package.json           manifesto: nome, versão e o que a extensão oferece
```

## Problemas comuns

| O que acontece | O que fazer |
|---|---|
| O tema não mudou | Aperte `Ctrl+K` e depois `Ctrl+T`, e escolha o tema na lista. Instalar não troca o tema sozinho. |
| As cores do código estão diferentes do esperado | Veja se há `editor.tokenColorCustomizations` nas suas configurações: elas valem mais que o tema. |

## Perguntas frequentes

**Ela coleta algum dado?**

Não. A extensão não tem código, só arquivos que o VS Code lê.

**Funciona no Cursor, Windsurf ou VSCodium?**

Esses editores usam outra loja. Baixe o `.vsix` nas [releases](https://github.com/estevam5s/nestjs-codes-vscode-theme/releases) e use **Instalar do VSIX**. Não é testada neles.

**Como atualizo?**

O VS Code atualiza sozinho. Para forçar, abra a extensão no painel e clique em **Atualizar**.

**Como removo?**

`code --uninstall-extension EstevamSouza.nestjs-codes-vscode-theme`

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/nestjs-codes-vscode-theme.git
cd nestjs-codes-vscode-theme
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension nestjs-codes-vscode-theme-0.0.5.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.5 && git push origin v0.0.5`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Outras extensões do autor

| Grupo | Extensões |
|---|---|
| Atalhos de código | [NestJS Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nestjs-snippets-for-vscode) · [Fastify Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.fastify-snippets-for-vscode) · [Apollo Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.apollo-snippets) · [Ultimate Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets) · [CodeCraft C/C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.codecraftcplusplussnippets) · [C and C++ Snippets](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.csnippetsforvscode) · [Emoji Programming Languages Badges](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.emoji-programming-languages-badges) |
| Temas e ícones | [The Best Themes for Programmers](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers) · [Slick Icon Theme](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.slick-icon-theme) · [PyTrack Themes](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-themes) |
| Python | [Python Project API](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.generate-python-project) · [Python Project Creator API Master](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pp-ai-api) · [PyTrack para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack) · [PyTrack Autocomplete](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pytrack-autocomplete) |
| Pacotes | [Nest Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nest-essentials) · [Pack Essentials](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.pack-extension-essentials) · [Node.js Full Pack](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.nodejs-full-pack) |
| Ferramentas | [Algorithm Complexity Analyzer Pro](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.algorithm-complexity-analyzer-pro) · [Emoji Commits](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-commited-for-vscode) · [TypeScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-ts-docstrings) · [JavaScript Docstrings](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.snippets-js-docstrings) · [Barreira ._](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.barreira-appledouble) · [DataForge para VS Code](https://marketplace.visualstudio.com/items?itemName=EstevamSouza.dataforge-language) |

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/nestjs-codes-vscode-theme/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

Ainda sem licença definida. Enquanto isso, valem os direitos autorais padrão.
