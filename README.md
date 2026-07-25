# QA WebdriverIO — Instagram (TypeScript)

Projeto de exemplo em **WebdriverIO + TypeScript** para ensinar automação de testes web. Material de apoio da série de vídeos no Instagram (Parte 1).

## Stack

| Tecnologia | Uso |
|---|---|
| [WebdriverIO](https://webdriver.io/) v9 | Framework de automação E2E |
| TypeScript | Tipagem estática |
| Mocha | Framework de testes (BDD) |
| Chrome | Browser padrão |
| expect-webdriverio | Asserções |
| Page Object Model | Organização das páginas |

## Pré-requisitos

- [Node.js](https://nodejs.org/) (LTS recomendado)
- npm
- Google Chrome instalado

## Instalação

```bash
npm install
```

## Executar os testes

```bash
npm run wdio
```

O comando acima executa o WebdriverIO com a configuração em `wdio.conf.ts`.

## Estrutura do projeto

```
.
├── wdio.conf.ts              # Configuração do WebdriverIO
├── tsconfig.json             # Configuração do TypeScript
├── package.json
└── test/
    ├── specs/
    │   └── test.e2e.ts       # Specs / cenários de teste
    └── pageobjects/
        ├── page.ts           # Page Object base
        ├── login.page.ts     # Página de login
        └── secure.page.ts    # Área logada (secure)
```

## O que o teste faz

O cenário atual (`test/specs/test.e2e.ts`) cobre o fluxo de login no site de demo [the-internet.herokuapp.com](https://the-internet.herokuapp.com/login):

1. Abre a página de login
2. Preenche usuário e senha válidos (`tomsmith` / `SuperSecretPassword!`)
3. Valida a mensagem de sucesso na área segura

## Configuração principal (`wdio.conf.ts`)

- **Runner:** local
- **Specs:** `./test/specs/**/*.ts`
- **Browser:** Chrome
- **Framework:** Mocha (timeout de 60s)
- **Reporter:** spec
- **Wait timeout:** 10s

## Page Objects

Os page objects encapsulam seletores e ações da UI:

- `Page` — classe base com o método `open(path)`
- `LoginPage` — campos de usuário/senha e ação de login
- `SecurePage` — alerta de feedback após o login

## Scripts

| Script | Descrição |
|---|---|
| `npm run wdio` | Executa a suíte de testes E2E |

## Próximos passos (série)

Este repositório começa com o scaffold oficial do WebdriverIO. Nos próximos vídeos, o projeto evolui com exemplos voltados a fluxos reais e boas práticas de automação.

## Referências

- [Documentação WebdriverIO](https://webdriver.io/docs/gettingstarted)
- [Page Object Pattern](https://webdriver.io/docs/pageobjects)
- [the-internet (app de demo)](https://the-internet.herokuapp.com/)
