# Projeto Sprint 7 — Portal Ford (Angular)

Aplicação Angular do programa Ford `<Enter>` (sprint 7): portal da Ford com login, página inicial e dashboard de veículos, consumindo uma API local com dados de veículos e busca por VIN.

> **Contexto:** Ford `<Enter>` — sprint 7

## Sobre

O projeto é a evolução em Angular do portal da Ford: o usuário faz login, navega pela página inicial e acessa um dashboard com dados dos veículos. A autenticação é feita contra uma API em `http://localhost:3001` (login) e o dashboard consome os endpoints de veículos dessa mesma API, com busca de um veículo pelo código VIN. As rotas internas são protegidas por um guarda de autenticação.

## Funcionalidades

- Login com autenticação via API (`POST /login`) e guarda de rota (`authGuard`)
- Página inicial (home) após o login
- Dashboard de veículos com listagem (`GET /vehicles`)
- Busca de veículo por VIN (`POST /vehicleData`)
- Menu e cabeçalho de navegação

## Tecnologias

- Angular 19.2 e TypeScript 5.7
- Bootstrap 5.3
- RxJS e Angular Router
- API local em `http://localhost:3001` (veículos e login)

## Pré-requisitos

- Node.js 20+ e npm
- API local rodando em `http://localhost:3001` com os endpoints `/login`, `/vehicles` e `/vehicleData` — a API não está incluída neste repositório

## Como rodar

```bash
npm install
npm start
```

O comando `npm start` roda `ng serve`. Por padrão, o Angular CLI serve a aplicação em `http://localhost:4200`.

Rotas da aplicação:

```text
/login       # tela de login (rota inicial)
/home        # página inicial (protegida)
/dashboard   # dashboard de veículos (protegida)
```

## Estrutura

```
src/
├── index.html              # título "Projeto Sprint 7", favicon da Ford
├── main.ts
├── styles.css
└── app/
    ├── app.routes.ts       # login, home e dashboard (com authGuard)
    ├── app.component.ts
    ├── components/
    │   ├── header/
    │   └── menu/
    ├── pages/
    │   ├── login/
    │   ├── home/
    │   └── dashboard/
    ├── services/
    │   └── auth.service.ts        # login e controle de sessão
    ├── servicesVeiculos/
    │   └── dashboard.service.ts   # veículos e busca por VIN
    ├── models/
    │   ├── usuario.model.ts
    │   ├── veiculo.model.ts
    │   └── vehicleData.model.ts
    ├── guards/
    │   └── auth.guard.ts
    └── utils/
        └── carroVinInterface.ts
```

## Aprendizados / Contexto acadêmico

- Angular com componentes standalone e lazy loading de rotas
- Guarda de rotas e controle de sessão com `localStorage`/`sessionStorage`
- Consumo de API REST com `HttpClient` e RxJS
- Modelagem de dados de veículos (lista e detalhe por VIN)

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
