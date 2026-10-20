# API

A API utiliza JSON, valores monetários em centavos e datas ISO 8601. As respostas não são armazenadas em cache HTTP. Login usa cookie de sessão; o token não é exposto ao JavaScript.

## Rotas públicas

| Método | Endpoint                 | Resposta                                               |
| ------ | ------------------------ | ------------------------------------------------------ |
| GET    | `/api/health`            | Estado do processo HTTP                                |
| GET    | `/api/ready`             | Prontidão após consulta ao armazenamento               |
| GET    | `/api/cuts`              | `{cuts, demo}` com cortes ativos                       |
| GET    | `/api/status`            | Horário, fuso e indicador de atendimento aberto        |
| POST   | `/api/orders`            | Pedido confirmado e senha                              |
| GET    | `/api/orders/:id/status` | Estado público de uma senha por UUID                   |
| GET    | `/api/display`           | Senhas chamadas, aguardando e dez ocorrências recentes |
| GET    | `/api/events`            | Stream SSE do estado do painel, com heartbeat          |
| POST   | `/api/auth/login`        | `{user, demo}` e cookie HttpOnly                       |
| POST   | `/api/auth/logout`       | Encerra a sessão                                       |

## Sessão e atendimento

| Método | Endpoint                   | Permissão                              |
| ------ | -------------------------- | -------------------------------------- |
| GET    | `/api/auth/me`             | Funcionário ou gerente                 |
| GET    | `/api/operations`          | Funcionário ou gerente                 |
| POST   | `/api/calls/next`          | Funcionário ou gerente                 |
| POST   | `/api/orders/:id/reissue`  | Funcionário ou gerente                 |
| POST   | `/api/orders/:id/complete` | Funcionário ou gerente                 |
| POST   | `/api/orders/:id/restore`  | Funcionário ou gerente; senha expirada |
| GET    | `/api/admin`               | Gerente                                |
| POST   | `/api/admin/cuts`          | Gerente                                |
| PUT    | `/api/admin/cuts/:id`      | Gerente                                |
| DELETE | `/api/admin/cuts/:id`      | Gerente; desativação lógica            |
| POST   | `/api/admin/users`         | Gerente                                |
| PUT    | `/api/admin/users/:id`     | Gerente                                |
| PUT    | `/api/admin/settings`      | Gerente                                |

## Confirmar pedido

```http
POST /api/orders
Content-Type: application/json
```

```json
{
  "idempotencyKey": "b296cc60-82fc-48a5-bf1c-b0b951bab186",
  "inPerson": true,
  "items": [{ "cutId": "picanha", "quantity": 0.5, "unit": "kg" }]
}
```

A resposta `201` contém `{order, replayed:false}`. O pedido inclui `id`, `orderNumber`, `status`, `inPerson`, `items`, `totalCents` e `ticket`, cujo `number` é a senha. Um reenvio do mesmo conteúdo/chave retorna `200`, `replayed:true` e o mesmo pedido. Reutilizar a chave com outro conteúdo retorna `409`.

Nome, preço e subtotal são determinados pelo servidor. Pedido, itens e senha são persistidos em uma transação. São aceitos de 1 a 50 itens; um corte/unidade não pode aparecer duplicado. Disponibilidade e horário são conferidos no momento da confirmação.

## Autenticar

```json
{ "email": "usuario@exemplo.com", "password": "senha escolhida" }
```

Envie o objeto para `/api/auth/login`. O cookie tem `HttpOnly`, `SameSite=Strict`, duração de 8 horas e `Secure` em produção. Reiniciar a API encerra as sessões. Após 10 tentativas inválidas por IP, o login retorna `429` por até 15 minutos. Alterar uma conta revoga suas sessões.

## Catálogo administrativo

```json
{
  "name": "Alcatra",
  "category": "Bovinos",
  "description": "Corte para bifes e churrasco",
  "priceCents": 4990,
  "units": ["kg"],
  "available": true
}
```

O preço deve ser inteiro, de 0 a 10.000.000 centavos. Unidades permitidas: `kg`, `un` ou ambas. A desativação altera `active=false` e mantém os itens históricos.

## Configurações

O objeto contém `ticketDisplaySeconds` (1–3600), `maxReissues` (0–100), `automaticCalls` booleano e `hours`, com exatamente sete entradas. Cada dia informa `weekday` (0=domingo a 6=sábado), `isClosed`, `opensAt` e `closesAt` no formato `HH:mm`. Dias fechados usam horários nulos. Os intervalos não atravessam a meia-noite. O fuso é fixo em `America/Sao_Paulo`.

## Erros

Formato: `{ "message": "Descrição da falha" }`.

| Status | Significado                                                    |
| ------ | -------------------------------------------------------------- |
| 400    | Corpo, quantidade ou campo inválido                            |
| 401    | Login necessário ou sessão encerrada                           |
| 403    | Perfil ou origem sem autorização                               |
| 404    | Recurso inexistente                                            |
| 409    | Conflito de estado, indisponibilidade, horário ou idempotência |
| 413    | Corpo HTTP acima de 32 KB                                      |
| 415    | Escrita sem Content-Type JSON                                  |
| 429    | Limite de tentativas de login                                  |
| 503    | Serviço ou armazenamento temporariamente indisponível          |

As escritas exigem JSON e verificam `Origin` quando presente. Rotas administrativas não retornam hashes de senha. O acompanhamento individual apresenta somente o estado da senha, sem itens ou dados pessoais.

[Início](Home) · [Arquitetura](Arquitetura)
