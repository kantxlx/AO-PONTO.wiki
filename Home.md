# Ao Ponto

### Sistema de autoatendimento e organização do atendimento em açougues

**Participantes:** Cauã Assunção e Welly Aguiar.

[Documento de arquitetura atualizado - versão 2.0 (PDF)](https://github.com/kantxlx/AO-PONTO/blob/main/output/pdf/ArquiteturaAoPonto-Atualizada.pdf)

O **Ao Ponto** conecta o pedido do cliente à organização do balcão. O cliente consulta os cortes, compõe a seleção e recebe uma senha; a equipe acompanha a fila e o preparo; o gerente administra o catálogo, a equipe e os horários.

## Explore a documentação

| Para conhecer…                           | Consulte                                       |
| ---------------------------------------- | ---------------------------------------------- |
| Objetivos e usuários                     | [Visão geral](Visao-geral)                     |
| Fluxos UC01–UC14                         | [Casos de uso](Casos-de-uso)                   |
| Telas, identidade e navegação             | [Interface e experiência](Interface-e-experiencia) |
| Quantidades, preços, pedidos e senhas    | [Regras de negócio](Regras-de-negocio)         |
| Camadas e responsabilidades              | [Arquitetura](Arquitetura)                     |
| Tabelas, relacionamentos e migrações     | [Banco de dados](Banco-de-dados)               |
| Instalação e uso no notebook             | [Instalação e execução](Instalacao-e-execucao) |
| Endpoints e exemplos                     | [API](API)                                     |
| Testes e integração contínua             | [Qualidade](Qualidade)                         |
| Docker, backup e recuperação             | [Operação](Operacao)                           |
| Indicadores e acompanhamento por QR code | [Extensões](Extensoes)                         |
| Solução de problemas                     | [Perguntas frequentes](Perguntas-frequentes)   |

## Áreas do sistema

```mermaid
flowchart LR
  C[Cliente] --> T[Cardápio e seleção]
  T --> P[Pedido e senha]
  P --> F[Atendimento e preparo]
  F --> S[Painel de senhas]
  G[Gerente] --> A[Catálogo, equipe e horários]
  P --> DB[(PostgreSQL)]
  A --> DB
  F --> DB
  P --> Q[Link e QR code]
```

O painel recebe chamadas por SSE e se reconecta após falhas. A confirmação pendente no navegador reutiliza a mesma chave na sincronização; a senha é emitida pelo servidor depois de validar o pedido.

## Acesso rápido

```powershell
npm.cmd ci --include=dev
npm.cmd run demo
```

Abra **http://127.0.0.1:4173**. A demonstração usa dados fictícios em memória, apagados ao encerrar. Na área Atendimento, use `gerente@demo.local` e `DemoAoPonto2026!`. Para persistência, configure PostgreSQL e crie o primeiro gerente conforme o guia de instalação.

[Código-fonte](https://github.com/kantxlx/AO-PONTO) · [Trello](https://trello.com/b/KojhXpU7/ao-ponto) · [Validação automática](https://github.com/kantxlx/AO-PONTO/actions)
