# Visão geral

## Contexto

O atendimento em açougues envolve a escolha de cortes, a indicação de quantidades e o preparo no balcão. O Ao Ponto organiza esse domínio por meio de um totem de autoatendimento e de painéis destinados ao atendimento e à administração.

## Objetivos

- Facilitar a consulta dos produtos e a seleção de cortes.
- Estruturar o registro dos pedidos e o atendimento por senhas.
- Representar o agrupamento de cortes para organizar o preparo.
- Preservar a consistência dos dados durante o atendimento.
- Centralizar catálogo, usuários e parâmetros operacionais.

## Atores

| Ator        | Responsabilidade no domínio                                                             |
| ----------- | --------------------------------------------------------------------------------------- |
| Cliente     | Consultar o cardápio, selecionar cortes, indicar quantidades e acompanhar o atendimento |
| Funcionário | Consultar pedidos, organizar o preparo e executar chamadas de senhas                    |
| Gerente     | Administrar cortes, horários e parâmetros operacionais                                  |

## Escopo funcional

Os requisitos estão organizados nos casos de uso **UC01 a UC14**. A [especificação dos casos de uso](Casos-de-uso) descreve o comportamento esperado de cada operação e as condições de aceite. Os [contratos da API](API) documentam separadamente as rotas disponíveis.

O escopo do Ao Ponto é o autoatendimento e o fluxo do balcão. Pagamento, emissão fiscal, controle completo de estoque e contabilidade não fazem parte dos casos de uso desta documentação.

## Ambiente de referência

| Item                                        | Referência                                                     |
| ------------------------------------------- | -------------------------------------------------------------- |
| Interface                                   | Navegador web em computadores e totens                         |
| Idioma                                      | Português brasileiro                                           |
| Fuso operacional                            | `America/Sao_Paulo`                                            |
| Persistência                                | PostgreSQL 17                                                  |
| Volume estimado no documento de arquitetura | 5 usuários simultâneos e 200 acessos diários                   |
| Meta de transação                           | Até 3 segundos, sujeita à validação no ambiente de implantação |

Esses valores são requisitos e estimativas de dimensionamento, não resultados de um teste de carga.

[Voltar ao início](Home) · [Casos de uso](Casos-de-uso)
