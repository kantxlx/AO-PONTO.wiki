# Perguntas frequentes

## Como iniciar no Windows?

Na pasta do projeto:

```powershell
npm.cmd ci --include=dev
npm.cmd run demo
```

Abra **http://127.0.0.1:4173**. Após instalar as dependências, `iniciar.cmd` também inicia a demonstração.

## Vite não é reconhecido

Encerre os servidores locais e execute `npm.cmd ci --include=dev` na raiz do repositório. Confirme que o terminal está na pasta com `package.json`.

## A porta 4173 está ocupada

Pode haver outra execução aberta. Se o Ao Ponto já responder no endereço, utilize essa execução. Para outra porta:

```powershell
$env:DEMO_PORT='4174'
npm.cmd run demo
```

## O PowerShell bloqueia npm.ps1

Utilize `npm.cmd`. Não é necessário alterar a política de execução do Windows.

## A instalação retorna EPERM

Um executável pode estar em uso. Encerre os servidores e builds do projeto antes de reinstalar. Não remova processos de outros programas.

## Precisa de internet para demonstrar?

A instalação das dependências precisa de internet. O modo de demonstração serve interface e API localmente e não depende de internet durante o uso.

## Precisa de PostgreSQL?

O modo `demo` utiliza catálogo fictício. Para consultar dados persistidos, configure PostgreSQL e `DATABASE_URL` conforme [Instalação e execução](Instalacao-e-execucao).

## A seleção permanece depois de fechar ou recarregar?

Ela é armazenada no localStorage do navegador, quando permitido. Use **Limpar seleção** para remover itens anteriores. O armazenamento local não é uma confirmação de pedido.

## O seed cria gerente e senha?

Não. Ele carrega somente cortes fictícios ausentes. Nenhuma conta padrão é criada.

## Onde consultar as regras e os requisitos?

Consulte [Regras de negócio](Regras-de-negocio) e [Casos de uso](Casos-de-uso). O [Trello](https://trello.com/b/KojhXpU7/ao-ponto) acompanha o trabalho de implementação.

[Voltar ao início](Home)

## Como acessar a equipe na demonstração?

E-mail `gerente@demo.local` e senha `DemoAoPonto2026!`. Essa conta existe somente no modo em memória. No PostgreSQL, cadastre o primeiro gerente com `npm.cmd run admin:create`, conforme [Instalação](Instalacao-e-execucao).

## Os dados ficam salvos?

No PostgreSQL, sim. No modo demo, todos os dados do servidor são apagados ao encerrar. Uma confirmação pendente no navegador não é um pedido confirmado; ela aguarda sincronização e validação do servidor.
