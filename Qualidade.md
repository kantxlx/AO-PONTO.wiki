# Qualidade

## Testes

A validação utiliza Node.js Test Runner, testes HTTP reais e integração PostgreSQL. A suíte contém 19 testes, incluindo os 3 testes que exigem PostgreSQL. A suíte verifica:

- Catálogo, preços em centavos, arredondamento fracionado consistente com PostgreSQL e tratamento de falhas.
- Seleção, quantidades, unidades e recuperação local.
- Preços administrativos com vírgula/ponto e rejeição de entradas ambíguas ou frações de centavo.
- Pedido transacional, escolha presencial, rejeição de itens e reenvios concorrentes sem duplicação.
- Fila FIFO, agrupamento, disputa de chamadas, reemissões e conclusão idempotente.
- Expiração automática e recuperação da mesma senha.
- Login, cookie, origem, perfil de funcionário e último gerente ativo.
- Catálogo histórico, desativação, horários e integridade SQL.
- SSE e consulta pública de acompanhamento sem itens privados.
- Carga de 200 consultas com 5 clientes simultâneos.

```powershell
npm.cmd test
npm.cmd run build
```

Os testes PostgreSQL são ignorados localmente quando `TEST_DATABASE_URL` não existe. Essa variável deve apontar somente para um banco de teste com migrações e seed.

## Integração contínua

A [execução 39484532758](https://github.com/kantxlx/AO-PONTO/actions/runs/39484532758), no commit `d631d7a`, aprovou as etapas:

1. PostgreSQL 17 e instalação das dependências.
2. Migrações aplicadas duas vezes e seed.
3. Testes de API, domínio, seleção, concorrência e PostgreSQL.
4. Build Vite.
5. `pg_dump` e restauração em um banco novo isolado.
6. Build da imagem Docker e verificação de prontidão, catálogo e página compilada.

## Conferência no navegador

Foram conferidos seleção de 0,500 kg de picanha (R$ 39,95), confirmação e emissão de senha, escolha presencial no atendimento, chamada no painel e acesso à administração.

Na interface renovada, foram conferidos notebook e viewport de celular (390 × 844), edição para 0,750 kg de picanha (R$ 59,93), revisão antes da emissão, recuperação do comprovante após recarregar, chamada e confirmação da entrega, gravação de preço com vírgula e de configurações de expediente. As oito imagens do catálogo carregaram sem erros de console no ensaio.

Também foi interrompido o servidor local de teste: o cardápio reabriu pelo cache, a confirmação ficou pendente sem emitir senha e, após restabelecer o servidor, o envio automático confirmou o pedido e exibiu o link/QR code.

## Desempenho e limites

O fluxo de totem também foi conferido com carrinho separado, senha em tela inteira, reinício automático após 30 segundos, botão **Novo pedido** e recarga preservando o prazo restante. Os pedidos 003 (0,500 kg de picanha, R$ 39,95) e 004 (0,500 kg de alcatra, R$ 24,95) apareceram na fila do atendimento no ensaio demonstrativo. O reinício da tela deixou o carrinho vazio e manteve os pedidos enviados na fila.

O teste de carga executa 200 consultas ao catálogo com 5 clientes simultâneos e verifica resposta abaixo de 3 segundos naquele ambiente. No ensaio local em memória, o percentil 95 ficou em 35,5 ms e a resposta máxima em 63,1 ms. Esses números descrevem esse ensaio e não são garantia de desempenho em outra máquina ou instalação.

O CI repete o cenário usando PostgreSQL. A homologação em equipamentos do estabelecimento, endereço público/HTTPS e backups externos agendados dependem da implantação escolhida. A configuração e o ensaio de recuperação estão em [Operação](Operacao).

[Início](Home)

