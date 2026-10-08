# Arquitetura

## Organização em camadas

O Ao Ponto adota uma arquitetura cliente-servidor. O frontend utiliza **React e Vite**; a API utiliza **Node.js e Express**; a persistência utiliza **PostgreSQL**.

```mermaid
flowchart TD
    UI[Interface React] --> R[Routes]
    R --> C[Controllers]
    C --> S[Services]
    S --> M[Models]
    S --> P[Repositories]
    P --> DB[(PostgreSQL)]
    C -. tratamento de falhas .-> E[Middlewares]
```

| Camada | Responsabilidade |
| --- | --- |
| Routes | Definir URLs, métodos HTTP e handlers |
| Controllers | Traduzir requisições e respostas HTTP |
| Services | Organizar operações e regras de aplicação |
| Models | Representar os dados do domínio e os campos expostos |
| Repositories | Executar consultas e operações de persistência |
| Database | Centralizar a criação de conexões PostgreSQL |
| Middlewares | Tratar erros e requisições não reconhecidas |

## Estrutura do repositório

```text
apps/
  api/
    database/                 migrações SQL
    scripts/database.js       migração e seed
    src/
      controllers/            respostas HTTP
      services/               operações da aplicação
      models/                 representação do domínio
      repositories/           acesso aos dados
      routes/                 endpoints
      database/               conexão PostgreSQL
      middlewares/            tratamento de erros
      data/                   dados de demonstração
      app.js                  composição da aplicação
      server.js               inicialização do servidor
      config.js               configuração por ambiente
    test/                     testes de API e integração
  web/
    src/                      interface e regras de seleção
    test/                     testes de seleção
scripts/                      inicialização conjunta e demonstração
docs/                         documentação técnica do código
.github/workflows/            validação automática
```

## Consulta do catálogo

```mermaid
sequenceDiagram
    actor Cliente
    participant React
    participant Controller
    participant Service
    participant Repository
    participant PostgreSQL
    Cliente->>React: Consultar cardápio
    React->>Controller: GET /api/cuts
    Controller->>Service: listCuts()
    Service->>Repository: list()
    Repository->>PostgreSQL: Consultar cortes ativos
    PostgreSQL-->>Repository: Dados do catálogo
    Repository-->>Service: Cortes
    Service-->>Controller: Campos públicos
    Controller-->>React: JSON com cuts e demo
    React-->>Cliente: Catálogo
```

No modo de demonstração, o repositório utiliza o catálogo fictício. Falhas no PostgreSQL não ativam automaticamente esse modo.

## Seleção no navegador

O módulo de seleção valida quantidades e unidades, combina itens repetidos e recupera a seleção do localStorage. O estado contém somente identificador, unidade e quantidade; os preços vêm do catálogo.

A seleção local é distinta de um pedido confirmado. A persistência de pedido, itens e senha exige uma transação no backend, conforme os [requisitos de registro](Casos-de-uso#uc03--registrar-pedido).

## Dependências

`app.js` compõe controller, service e repositório. Essa separação permite testar a aplicação HTTP com um repositório substituto e executar testes de integração com PostgreSQL real.

[Voltar ao início](Home) · [Banco de dados](Banco-de-dados)
