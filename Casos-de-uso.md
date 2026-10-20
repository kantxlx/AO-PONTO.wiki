# Casos de uso

Esta página documenta os fluxos funcionais do Ao Ponto, implementados no totem, atendimento e administração. Os contratos HTTP estão na [API](API); os testes e a execução do CI estão em [Qualidade](Qualidade).

## Índice

| Grupo           | Casos de uso                  |
| --------------- | ----------------------------- |
| Autoatendimento | UC01, UC02, UC03 e UC05       |
| Atendimento     | UC04, UC06, UC07, UC08 e UC09 |
| Administração   | UC10, UC11, UC12, UC13 e UC14 |

## UC01 — Consultar cardápio

**Ator:** cliente. **Objetivo:** conhecer os cortes e suas informações.

Fluxo: abrir o totem, consultar nome, categoria, descrição, unidade e preço; filtrar categoria ou buscar um corte.

Critérios: indicar indisponibilidade, apresentar estado de carregamento e permitir nova tentativa em caso de falha.

## UC02 — Selecionar corte

**Ator:** cliente. **Objetivo:** compor uma seleção com quantidades e unidades.

Fluxo: escolher corte disponível, informar quantidade e unidade permitida, adicionar à seleção e revisar os itens.

Critérios: validar quantidade, somar itens repetidos, permitir alteração/remoção e calcular valor estimado.

## UC03 — Registrar pedido

**Ator:** cliente. **Objetivo:** confirmar a seleção e obter uma senha de atendimento.

Contrato: validar os itens no servidor, persistir pedido e itens, emitir senha em transação, apresentar confirmação e limpar a sessão do totem.

Critérios: exigir pelo menos um item; impedir pedido parcial e duplicação por reenvio; utilizar disponibilidade e preços do banco.

## UC04 — Visualizar painel de senhas

**Ator:** cliente. **Objetivo:** acompanhar as chamadas no ambiente de espera.

Contrato: apresentar senha atual e histórico recente, refletir chamadas confirmadas e recuperar o estado após reconexão.

Critérios: usar o servidor como fonte de verdade e indicar falha de comunicação.

## UC05 — Indicar escolha presencial

**Ator:** cliente. **Objetivo:** informar a intenção de escolher a peça no balcão.

Contrato: capturar a indicação antes da confirmação, persistir com o pedido e exibir ao funcionário.

Critérios: preservar a indicação até o atendimento; a modelagem utiliza `orders.in_person`, no nível do pedido.

## UC06 — Visualizar pedidos agrupados

**Ator:** funcionário. **Objetivo:** organizar o preparo por corte e demanda.

Contrato: agregar itens dos pedidos pendentes por corte/unidade e identificar as senhas associadas.

Critérios: não somar unidades distintas, retirar pedidos concluídos e aplicar uma política que evite espera indefinida.

## UC07 — Chamar próxima senha

**Ator:** funcionário. **Objetivo:** chamar a próxima senha elegível.

Contrato: selecionar a senha conforme a política de fila, atualizar o estado, registrar o histórico e comunicar o painel.

Critérios: autorizar a operação e impedir disputas de concorrência que chamem indevidamente a mesma senha.

## UC08 — Reemitir chamada

**Ator:** funcionário. **Objetivo:** repetir uma chamada existente.

Contrato: validar o estado e o limite de reemissões, registrar a repetição e comunicar o painel.

Critérios: manter a mesma senha e registrar uma nova ocorrência no histórico.

## UC09 — Concluir pedido

**Ator:** funcionário. **Objetivo:** encerrar o atendimento.

Contrato: validar a transição, registrar a conclusão e atualizar a fila e os agrupamentos.

Critérios: manter consistência entre pedido e senha, preservar o histórico e tratar repetições de forma segura.

## UC10 — Autenticar gerente

**Ator:** gerente. **Objetivo:** acessar operações administrativas autorizadas.

Contrato: identificar usuário por e-mail/senha, verificar hash e aplicar permissões no backend.

Critérios: rejeitar credenciais inválidas e sessões expiradas; não armazenar senha em texto; manter o totem acessível no escopo público.

## UC11 — Cadastrar corte

**Ator:** gerente. **Objetivo:** adicionar um produto ao catálogo.

Contrato: validar nome, descrição, categoria, preço, unidade e disponibilidade; persistir o cadastro.

Critérios: restringir a usuários autorizados e rejeitar dados inválidos no servidor.

## UC12 — Editar corte

**Ator:** gerente. **Objetivo:** atualizar os dados de um corte.

Contrato: recuperar o produto, validar alterações e atualizar o catálogo.

Critérios: manter os dados históricos dos pedidos e tratar corte inexistente.

## UC13 — Remover corte

**Ator:** gerente. **Objetivo:** retirar um produto do catálogo.

Contrato: confirmar a ação e desativar o corte, preservando os vínculos históricos.

Critérios: impedir novos pedidos do corte desativado e preservar os itens já registrados.

## UC14 — Configurar horários

**Ator:** gerente. **Objetivo:** definir funcionamento e parâmetros operacionais.

Contrato: validar dias e intervalos, persistir a configuração e aplicar o fuso operacional.

Critérios: impedir horários inválidos, restringir alterações e definir o comportamento do totem fora do expediente.

[Voltar ao início](Home) · [Regras de negócio](Regras-de-negocio)
