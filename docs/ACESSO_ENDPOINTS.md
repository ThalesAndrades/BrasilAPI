# Guia de Acesso aos Endpoints — BrasilAPI

Este documento descreve **como acessar cada endpoint** da BrasilAPI: URL, método,
parâmetros e exemplos prontos para copiar e colar.

## Informações gerais

| Item | Valor |
|---|---|
| **URL base (produção)** | `https://brasilapi.com.br/api` |
| **Protocolo** | HTTPS |
| **Método** | Todos os endpoints são `GET` |
| **Autenticação** | ❌ Nenhuma — API pública e gratuita |
| **Formato de resposta** | `application/json` |
| **CORS** | Liberado para qualquer origem (`Access-Control-Allow-Origin: *`) |
| **Cache** | Respostas são cacheadas (padrão de 1 dia; varia por endpoint) |

> **URL final** = `URL base` + `caminho do endpoint`.
> Exemplo: `https://brasilapi.com.br/api/cep/v1/89010025`

### Padrão de erros

Quando algo dá errado, a resposta segue o schema padrão `ErrorMessage`:

```json
{
  "name": "BadRequestError",
  "message": "Descrição legível do erro",
  "type": "bad_request"
}
```

| Status | Significado |
|---|---|
| `400` | Parâmetro inválido (ex: CEP malformado) |
| `404` | Recurso não encontrado |
| `422` | Entidade não processável |
| `500` | Erro interno / falha na fonte de dados externa |

---

## Índice de domínios

- [BANKS — Bancos](#banks--bancos)
- [CAMBIO — Câmbio](#cambio--câmbio)
- [CEP — Códigos postais](#cep--códigos-postais)
- [CNPJ — Empresas](#cnpj--empresas)
- [CVM Corretoras](#cvm-corretoras)
- [CVM Fundos](#cvm-fundos)
- [CPTEC — Clima e previsão](#cptec--clima-e-previsão)
- [DDD — Códigos de área](#ddd--códigos-de-área)
- [FERIADOS — Feriados nacionais](#feriados--feriados-nacionais)
- [FIPE — Veículos](#fipe--veículos)
- [IBGE — Estados e municípios](#ibge--estados-e-municípios)
- [ISBN — Livros](#isbn--livros)
- [NCM — Nomenclatura de mercadorias](#ncm--nomenclatura-de-mercadorias)
- [PIX — Participantes](#pix--participantes)
- [REGISTRO.BR — Domínios .br](#registrobr--domínios-br)
- [TAXAS — Juros e índices](#taxas--juros-e-índices)
- [TICKERS — B3](#tickers--b3)
- [TUSS — Saúde suplementar](#tuss--saúde-suplementar)
- [STATUS — Saúde da API](#status--saúde-da-api)

---

## BANKS — Bancos

| Endpoint | Descrição |
|---|---|
| `GET /banks/v1` | Lista todos os bancos do Brasil |
| `GET /banks/v1/{code}` | Busca um banco pelo código (obtido na listagem) |

```bash
curl https://brasilapi.com.br/api/banks/v1
curl https://brasilapi.com.br/api/banks/v1/260
```

---

## CAMBIO — Câmbio

| Endpoint | Descrição |
|---|---|
| `GET /cambio/v1/moedas` | Lista as moedas disponíveis para cotação |
| `GET /cambio/v1/cotacao/{moeda}/{data}` | Cotação do Real frente a outra moeda em uma data |

- **`moeda`** (obrigatório): `AUD`, `CAD`, `CHF`, `DKK`, `EUR`, `GBP`, `JPY`, `SEK`, `USD`.
- **`data`** (obrigatório): formato `YYYY-MM-DD`. Dados disponíveis a partir de **28/11/1984**.

```bash
curl https://brasilapi.com.br/api/cambio/v1/moedas
curl https://brasilapi.com.br/api/cambio/v1/cotacao/USD/2024-01-15
```

---

## CEP — Códigos postais

| Endpoint | Descrição |
|---|---|
| `GET /cep/v1/{cep}` | Busca por CEP com múltiplos provedores de fallback |
| `GET /cep/v2/{cep}` | Igual ao v1, **acrescentando geolocalização** (lat/long e timezone) |

- **`cep`** (obrigatório): 8 dígitos, com ou sem hífen. Ex: `01310-930` ou `01310930`.

```bash
curl https://brasilapi.com.br/api/cep/v1/89010025
curl https://brasilapi.com.br/api/cep/v2/89010025
```

---

## CNPJ — Empresas

| Endpoint | Descrição |
|---|---|
| `GET /cnpj/v1/{cnpj}` | Dados da empresa (via API Minha Receita) |

- **`cnpj`** (obrigatório): 14 dígitos, com ou sem pontuação.

```bash
curl https://brasilapi.com.br/api/cnpj/v1/19131243000197
```

---

## CVM Corretoras

| Endpoint | Descrição |
|---|---|
| `GET /cvm/corretoras/v1` | Lista todas as corretoras dos arquivos da CVM |
| `GET /cvm/corretoras/v1/{cnpj}` | Detalhe de uma corretora pelo CNPJ |

```bash
curl https://brasilapi.com.br/api/cvm/corretoras/v1
curl https://brasilapi.com.br/api/cvm/corretoras/v1/02332886000104
```

---

## CVM Fundos

| Endpoint | Descrição |
|---|---|
| `GET /cvm/fundos/v1` | Lista fundos de investimento registrados na CVM (paginado) |
| `GET /cvm/fundos/v1/{cnpj}` | Detalhe de um fundo pelo CNPJ |

- **`page`** (query): página da listagem (padrão `1`).
- **`size`** (query): itens por página (padrão `100`, **máximo 200**). Apenas o limite superior é validado.

```bash
curl "https://brasilapi.com.br/api/cvm/fundos/v1?page=1&size=50"
curl https://brasilapi.com.br/api/cvm/fundos/v1/00000000000000
```

---

## CPTEC — Clima e previsão

| Endpoint | Descrição |
|---|---|
| `GET /cptec/v1/cidade` | Lista todas as localidades atendidas pelo CPTEC |
| `GET /cptec/v1/cidade/{name}` | Busca localidades pelo nome (parcial) |
| `GET /cptec/v1/clima/capital` | Condições atuais em todas as capitais |
| `GET /cptec/v1/clima/aeroporto/{airport}` | Condições atuais em um aeroporto (código ICAO de 4 letras) |
| `GET /cptec/v1/clima/previsao/{cityCode}` | Previsão para a cidade (1 dia) |
| `GET /cptec/v1/clima/previsao/{cityCode}/{days}` | Previsão para até 6 dias |
| `GET /cptec/v1/clima/previsao/semana/{lat}/{long}` | Previsão por latitude/longitude |
| `GET /cptec/v1/ondas/{cityCode}` | Previsão oceânica (ondas) |
| `GET /cptec/v1/ondas/{cityCode}/{days}` | Previsão oceânica para até 6 dias |

- **`cityCode`**: código obtido em `/cptec/v1/cidade`.

```bash
curl https://brasilapi.com.br/api/cptec/v1/cidade/São%20Paulo
curl https://brasilapi.com.br/api/cptec/v1/clima/capital
curl https://brasilapi.com.br/api/cptec/v1/clima/aeroporto/SBGR
curl https://brasilapi.com.br/api/cptec/v1/clima/previsao/244/4
curl https://brasilapi.com.br/api/cptec/v1/ondas/241/3
```

---

## DDD — Códigos de área

| Endpoint | Descrição |
|---|---|
| `GET /ddd/v1/{ddd}` | Retorna estado e lista de cidades de um DDD |

- **`ddd`** (obrigatório): apenas os 2 dígitos do código de área.

```bash
curl https://brasilapi.com.br/api/ddd/v1/11
```

---

## FERIADOS — Feriados nacionais

| Endpoint | Descrição |
|---|---|
| `GET /feriados/v1/{ano}` | Lista os feriados nacionais do ano |

- **`ano`** (obrigatório): inteiro entre **1900 e 2199**.
- Chamar `GET /feriados/v1` **sem** o `{ano}` retorna `400` (`"Por favor informe um ano."`).

```bash
curl https://brasilapi.com.br/api/feriados/v1/2024
```

---

## FIPE — Veículos

| Endpoint | Descrição |
|---|---|
| `GET /fipe/marcas/v1` | Marcas de **todos** os tipos de veículo |
| `GET /fipe/marcas/v1/{tipoVeiculo}` | Marcas de um tipo específico de veículo |
| `GET /fipe/preco/v1/{codigoFipe}` | Preço de um veículo pelo código FIPE |
| `GET /fipe/tabelas/v1` | Tabelas de referência existentes |
| `GET /fipe/veiculos/v1/{tipoVeiculo}/{codigoMarca}` | Veículos por marca e tipo |

- **`tipoVeiculo`**: `caminhoes`, `carros` ou `motos`. Omitir (usando `/fipe/marcas/v1`) retorna todos os tipos.
- **`tabela_referencia`** (query, opcional): código da tabela FIPE; padrão é a mais atual.

```bash
curl https://brasilapi.com.br/api/fipe/marcas/v1
curl https://brasilapi.com.br/api/fipe/marcas/v1/carros
curl https://brasilapi.com.br/api/fipe/preco/v1/001004-9
curl https://brasilapi.com.br/api/fipe/tabelas/v1
curl https://brasilapi.com.br/api/fipe/veiculos/v1/carros/21
```

---

## IBGE — Estados e municípios

| Endpoint | Descrição |
|---|---|
| `GET /ibge/uf/v1` | Lista todos os estados |
| `GET /ibge/uf/v1/{code}` | Estado pela sigla ou código |
| `GET /ibge/municipios/v1/{siglaUF}` | Municípios de uma UF |

- **`providers`** (query, opcional em `/municipios`): lista separada por vírgula.
  Disponíveis: `dados-abertos-br`, `gov`, `wikipedia`.

```bash
curl https://brasilapi.com.br/api/ibge/uf/v1
curl https://brasilapi.com.br/api/ibge/uf/v1/SP
curl "https://brasilapi.com.br/api/ibge/municipios/v1/SC?providers=dados-abertos-br,gov"
```

---

## ISBN — Livros

| Endpoint | Descrição |
|---|---|
| `GET /isbn/v1/{isbn}` | Informações de um livro pelo ISBN |

- **`isbn`** (obrigatório): 10 ou 13 dígitos, com ou sem traços.
- **`providers`** (query, opcional): provedores separados por vírgula; padrão usa todos.

```bash
curl https://brasilapi.com.br/api/isbn/v1/9788545702870
```

---

## NCM — Nomenclatura de mercadorias

| Endpoint | Descrição |
|---|---|
| `GET /ncm/v1` | Lista todos os NCMs |
| `GET /ncm/v1?search={termo}` | Pesquisa por código ou descrição |
| `GET /ncm/v1/{code}` | Detalhe de um NCM pelo código |

- **`code`**: com ou sem pontos (ex: `3305.10.00` ou `33051000`).

```bash
curl https://brasilapi.com.br/api/ncm/v1
curl "https://brasilapi.com.br/api/ncm/v1?search=camisa"
curl https://brasilapi.com.br/api/ncm/v1/33051000
```

---

## PIX — Participantes

| Endpoint | Descrição |
|---|---|
| `GET /pix/v1/participants` | Participantes do PIX no dia atual ou último dia útil |

```bash
curl https://brasilapi.com.br/api/pix/v1/participants
```

---

## REGISTRO.BR — Domínios .br

| Endpoint | Descrição |
|---|---|
| `GET /registrobr/v1/{domain}` | Avalia o status de um domínio `.br` |

- **`domain`** (obrigatório): o domínio ou nome a avaliar.

```bash
curl https://brasilapi.com.br/api/registrobr/v1/brasilapi.com.br
```

---

## TAXAS — Juros e índices

| Endpoint | Descrição |
|---|---|
| `GET /taxas/v1` | Taxas de juros e índices oficiais (SELIC, CDI, IPCA, etc.) |
| `GET /taxas/v1/{sigla}` | Detalhe de uma taxa pela sigla |

```bash
curl https://brasilapi.com.br/api/taxas/v1
curl https://brasilapi.com.br/api/taxas/v1/SELIC
```

---

## TICKERS — B3

| Endpoint | Descrição |
|---|---|
| `GET /tickers/b3/acoes/v1` | Tickers das empresas listadas na B3 |
| `GET /tickers/b3/fundos/v1/{typeFund}` | Tickers de fundos listados na B3, por tipo |

```bash
curl https://brasilapi.com.br/api/tickers/b3/acoes/v1
curl https://brasilapi.com.br/api/tickers/b3/fundos/v1/fii
```

---

## TUSS — Saúde suplementar

Terminologia Unificada da Saúde Suplementar.

| Endpoint | Descrição |
|---|---|
| `GET /tuss/v1` | Lista termos com busca simples por nome e/ou código |
| `GET /tuss/v1/{tuss}` | Detalhe de um termo pelo código |
| `GET /tuss/v1/search` | Busca avançada (full-text, filtros, ordenação) |
| `GET /tuss/v1/autocomplete` | Sugestões de autocomplete |

**`/tuss/v1`** — query params: `name`, `tuss`, `limit`, `offset`.
**`/tuss/v1/search`** — query params: `q`, `name`, `tuss`, `match`, `sort`, `order`, `fields`, `limit`, `offset`.
**`/tuss/v1/autocomplete`** — query params: `q`, `name`, `tuss`, `limit` (padrão 10).

```bash
curl "https://brasilapi.com.br/api/tuss/v1?name=consulta&limit=10"
curl https://brasilapi.com.br/api/tuss/v1/10101012
curl "https://brasilapi.com.br/api/tuss/v1/search?q=consulta&sort=name&order=asc"
curl "https://brasilapi.com.br/api/tuss/v1/autocomplete?q=cons"
```

---

## STATUS — Saúde da API

| Endpoint | Descrição |
|---|---|
| `GET /status/v1` | Status de saúde dos serviços/endpoints da API |

```bash
curl https://brasilapi.com.br/api/status/v1
```

---

## Notas finais

- Todos os exemplos usam a URL de produção. Em desenvolvimento local, substitua a
  base por `http://localhost:3000/api` (`npm run dev`).
- Por ser uma API pública sem custos de infraestrutura, faça uso responsável:
  prefira consumir respostas cacheadas e evite rajadas desnecessárias de requisições.
- A documentação interativa completa (OpenAPI/Swagger) está disponível em
  `https://brasilapi.com.br/docs`.
