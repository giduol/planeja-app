# planeja-app

Front-end em **Angular** do Planeja, um projeto de estudo para cadastro de cartões. Usa a API [planeja-api](https://github.com/giduol/planeja-api), feita em Spring Boot.

![Tela de cadastro de cartão, com os campos nome e bandeira](docs/imagens/cadastro-cartao.jpg)

## O que já funciona

- Cadastro de cartão, com nome e bandeira (Visa, Mastercard, American Express, Diners e Elo).
- Envio dos dados para a API, que valida e grava no banco.

## Tecnologias

Angular 21 (componentes standalone e formulários reativos), TypeScript, RxJS, SCSS e Vitest.

## Como rodar

Pré-requisitos:

- Node.js 22.12 ou superior (versão LTS) e npm
- A [planeja-api](https://github.com/giduol/planeja-api) rodando em `http://localhost:8080`

```bash
npm ci
npm start
```

Acesse **`http://localhost:4200/paginas/cadastro-cartoes`**. O endereço raiz ainda não tem página.

Use a porta 4200: é a única origem que a API libera no CORS. O endereço da API fica em `src/app/cartoes/cartao-service.ts`.

## Comandos

| Comando | O que faz |
|---|---|
| `npm start` | Sobe o front em `http://localhost:4200` |
| `npm run build` | Gera o build de produção em `dist/` |
| `npm test` | Roda os testes unitários com Vitest |

## Estrutura

```
src/app/
├── template/          menu lateral e área de conteúdo
├── cartoes/
│   ├── cadastro-cartao/   tela de cadastro
│   ├── cartao-service.ts  chamadas à API
│   └── dados-cartao.ts    modelos de dados
└── app.routes.ts      rotas
template/              protótipo das telas em HTML e CSS
```

## Limitações conhecidas

- O resultado do cadastro, com sucesso ou erro, aparece só no console do navegador.
- O botão **Cancelar** ainda não tem ação.
- Não há tela para consultar ou editar cartões, embora a API já ofereça essas operações.
- Um dos dois testes unitários falha: é o teste padrão do Angular, que procura um título que não existe mais.
