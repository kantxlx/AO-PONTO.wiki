# Ao Ponto

### Sistema de autoatendimento e organização do atendimento em açougues

O **Ao Ponto** reúne a experiência do cliente no totem e a organização do atendimento no balcão em uma arquitetura web. Esta wiki apresenta o domínio, os casos de uso, as regras de negócio, a estrutura do software e os procedimentos de execução.

---

## Explore a documentação

| Para conhecer… | Consulte |
| --- | --- |
| O problema, os objetivos e os usuários | [Visão geral](Visao-geral) |
| Os fluxos do cliente, funcionário e gerente | [Casos de uso](Casos-de-uso) |
| Quantidades, preços, pedidos e senhas | [Regras de negócio](Regras-de-negocio) |
| Camadas, responsabilidades e organização das pastas | [Arquitetura](Arquitetura) |
| Tabelas, relacionamentos e migrações | [Banco de dados](Banco-de-dados) |
| Instalação e execução no notebook | [Instalação e execução](Instalacao-e-execucao) |
| Contratos HTTP e exemplos de resposta | [API](API) |
| Testes, integridade e integração contínua | [Qualidade](Qualidade) |
| Problemas comuns e suas soluções | [Perguntas frequentes](Perguntas-frequentes) |

## Áreas do sistema

**Autoatendimento:** consulta do catálogo e composição da seleção de cortes pelo cliente.

**Atendimento:** domínio dos pedidos, preparação e chamadas de senhas pelos funcionários.

**Administração:** domínio dos usuários, catálogo e configurações operacionais do estabelecimento.

```mermaid
flowchart LR
    Cliente[Cliente / Totem] --> Aplicacao[Ao Ponto]
    Funcionario[Funcionário / Atendimento] --> Aplicacao
    Gerente[Gerente / Administração] --> Aplicacao
    Aplicacao --> Persistencia[(PostgreSQL)]
```

## Acesso rápido

```powershell
npm.cmd ci --include=dev
npm.cmd run demo
```

Abra **http://127.0.0.1:4173**. O modo de demonstração utiliza catálogo fictício e permite consultar e selecionar cortes, sem exigir PostgreSQL.

---

[Código-fonte](https://github.com/kantxlx/AO-PONTO) · [Planejamento](https://trello.com/b/KojhXpU7/ao-ponto) · [Validação automática](https://github.com/kantxlx/AO-PONTO/actions)
