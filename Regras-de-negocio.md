# Regras de negócio

## Catálogo

| Regra           | Descrição                                                 |
| --------------- | --------------------------------------------------------- |
| Disponibilidade | Cortes indisponíveis não podem entrar em uma nova seleção |
| Ativação        | Cortes desativados deixam o catálogo público              |
| Unidade         | Cada seleção utiliza uma unidade permitida pelo corte     |
| Busca           | A busca por nome ignora diferenças de caixa e acentos     |

## Quantidades e valores

- Quilogramas aceitam até três casas decimais, com vírgula ou ponto.
- Unidades devem ser inteiras.
- A quantidade é maior que zero e limitada a 100 por corte/unidade, incluindo adições repetidas.
- Valores monetários são representados em centavos.
- O subtotal é arredondado por item: `quantidade × preço unitário em centavos`.
- O total apresentado é estimado; o peso efetivo no balcão determina o valor final.

**Exemplo:** 0,500 kg de um corte a R$ 79,90/kg produz subtotal estimado de **R$ 39,95**.

## Integridade dos pedidos

O contrato de registro exige validação dos itens no servidor e persistência transacional de pedido, itens e senha. A chave de idempotência identifica a solicitação e impede duplicações no reenvio.

O nome e o preço do item são armazenados como dados históricos. Alterações posteriores no catálogo não devem modificar pedidos registrados.

```mermaid
stateDiagram-v2
    [*] --> REGISTERED
    REGISTERED --> IN_PREPARATION
    IN_PREPARATION --> COMPLETED
    COMPLETED --> [*]
```

Esses estados compõem o contrato do domínio. O serviço de atendimento deve validar as transições; o banco exige uma data ao armazenar um pedido concluído.

## Senhas e chamadas

- Cada pedido admite no máximo uma senha.
- O PostgreSQL gera números únicos em sequência contínua.
- A sequência pode ter lacunas após rollback e não possui reinício diário.
- O histórico vincula cada chamada à senha e, quando aplicável, ao funcionário.
- Reemitir uma chamada não cria outra senha.

Estados da senha: `PENDING`, `CALLED`, `FINISHED` e `EXPIRED`. Tipos de chamada: `MANUAL`, `AUTOMATIC` e `REISSUE`.

## Configuração operacional

O esquema contém uma configuração central com fuso `America/Sao_Paulo`, 15 segundos de exibição e limite de 3 reemissões como valores iniciais. Os horários representam um intervalo por dia da semana; não abrangem períodos que cruzam a meia-noite.

## Continuidade de operação

Recuperar a seleção no navegador não equivale a sincronizar pedidos offline. O requisito de continuidade exige distinguir pedido pendente de envio e pedido confirmado, reenviar sem duplicação e obter a senha definitiva do servidor.

[Voltar ao início](Home) · [Casos de uso](Casos-de-uso)

## Conexão e confirmação

O navegador mantém a confirmação pendente com uma chave UUID. A sincronização reutiliza a chave e o hash do conteúdo para impedir duplicação. A senha só é exibida após resposta do servidor. Na reconexão, horário, disponibilidade e preços são validados novamente.

O modo automático é opcional e inicia desativado. Ao esgotar as reemissões, a senha expira. A equipe pode recolocá-la na fila preservando o número e o histórico; os contadores acumulados não são apagados.
