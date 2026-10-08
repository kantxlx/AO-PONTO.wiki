# Qualidade e validação

## Estratégia

| Nível | O que verifica |
| --- | --- |
| Regras de seleção | Quantidades, unidades, soma de itens e recuperação local |
| API | Contrato do catálogo e resposta em caso de falha |
| Integração PostgreSQL | Persistência do catálogo, chaves, restrições e integridade |
| Build | Compilação da interface para distribuição |
| Revisão visual | Fluxo de seleção e apresentação no navegador |

## Executar

```powershell
npm.cmd test
npm.cmd run build
```

Os testes de PostgreSQL exigem `TEST_DATABASE_URL` e um banco isolado com migrações e seed aplicados. Sem a variável, esses testes são explicitamente ignorados.

## Integração contínua

O workflow em `.github/workflows/ci.yml`:

1. Provisiona PostgreSQL 17.
2. Instala as dependências pelo lockfile.
3. Executa migrações duas vezes para conferir reexecução.
4. Carrega o catálogo de desenvolvimento.
5. Executa os testes da API, seleção e integridade.
6. Gera o build do frontend.

A execução [37844664503](https://github.com/kantxlx/AO-PONTO/actions/runs/37844664503) aprovou a arquitetura em camadas e as migrações no commit `d58cf92`.

## Casos de integridade

- E-mail duplicado com diferença de caixa é rejeitado.
- Chave de idempotência repetida é rejeitada.
- Quantidade zero e unidade fracionária são rejeitadas.
- Subtotal de 0,500 kg a R$ 79,90 é R$ 39,95.
- Corte referenciado por item não pode ser excluído.
- Um pedido não recebe duas senhas.
- Horários invertidos e configurações adicionais inválidas são rejeitados.

Os testes utilizam transação com rollback. Eles verificam restrições do banco; não equivalem a um teste completo de atendimento nem a uma medição de desempenho.

## Critério de manutenção

Mudanças de contrato devem atualizar testes e documentação. Alterações do esquema utilizam novas migrações, sem editar scripts já aplicados. A homologação no ambiente do estabelecimento complementa a validação automatizada.

[Voltar ao início](Home) · [Perguntas frequentes](Perguntas-frequentes)
