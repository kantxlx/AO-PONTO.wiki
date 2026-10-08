# API

Esta referência descreve os endpoints disponibilizados pela aplicação na branch `main`. Os demais contratos funcionais estão especificados em [Casos de uso](Casos-de-uso).

## Endereços locais

| Modo | Endereço |
| --- | --- |
| Demonstração | `http://127.0.0.1:4173` |
| API de desenvolvimento | `http://127.0.0.1:3001` |

## GET /api/health

Verifica se a aplicação HTTP está respondendo.

```json
{ "status": "ok" }
```

Esse endpoint não executa uma consulta ao banco e não comprova sua disponibilidade.

## GET /api/cuts

Retorna o catálogo público e indica a fonte de demonstração.

```json
{
  "cuts": [
    {
      "id": "picanha",
      "name": "Picanha",
      "category": "Bovinos",
      "description": "Sabor marcante e capa de gordura. Ideal para a churrasqueira.",
      "priceCents": 7990,
      "units": ["kg"],
      "available": true
    }
  ],
  "demo": true
}
```

| Campo | Significado |
| --- | --- |
| `priceCents` | Preço unitário em centavos |
| `units` | Unidades permitidas pelo corte |
| `available` | Disponibilidade para seleção |
| `demo` | Uso do catálogo fictício |

A resposta utiliza `Cache-Control: no-store`. No PostgreSQL, a consulta considera cortes ativos. A busca e o filtro por categoria são aplicados pelo frontend.

## Erros

| Código | Condição |
| --- | --- |
| `404` | Recurso não encontrado |
| `503` | Falha ao consultar o catálogo |

```json
{ "message": "Não foi possível carregar o cardápio. Tente novamente." }
```

Os detalhes internos da falha não são enviados na resposta pública.

## Testar no PowerShell

```powershell
Invoke-RestMethod http://127.0.0.1:4173/api/health
Invoke-RestMethod http://127.0.0.1:4173/api/cuts
```

[Voltar ao início](Home) · [Arquitetura](Arquitetura)
