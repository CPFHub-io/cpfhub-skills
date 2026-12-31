---
name: cpfhub-cpf-lookup
description: Look up a Brazilian CPF with the CPFHub.io API. Use when the user gives a CPF and wants the holder's name, gender or birth date, or wants to know whether the CPF is regular at Receita Federal (situação cadastral, death year, official proof). Requires a CPFHUB_API_KEY.
---

# CPFHub.io — Brazilian CPF lookup

CPFHub.io is a REST API for Brazilian CPF numbers (the individual taxpayer ID issued by Receita Federal). It has two lookups that share one API key and one credit balance.

## When to use this skill

- The user pastes a CPF and asks who it belongs to, or wants to confirm a name or birth date.
- The user asks whether a CPF is "regular", "ativo", "cancelado", "suspenso" or whether the holder has died, according to Receita Federal.
- The user wants to check their CPFHub credit balance.

Do not use it for addresses, mother's name or finding a CPF from a name: CPFHub.io does not offer these. For CNPJ lookup and identity verification, see https://www.cpfhub.io/en/documentation/getting-started.

## Setup

- API key in the environment variable `CPFHUB_API_KEY` (free account with 50 credits/month at https://app.cpfhub.io).
- Base URL `https://api.cpfhub.io`, header `x-api-key`. Errors are in Portuguese: branch on the HTTP status, not the text.

## 1. Simple lookup (Consulta Simples)

`GET /cpf/{cpf}` → `data.name`, `data.gender` (`M`, `F` or `null`), `data.birthDate` (`DD/MM/AAAA`), `data.day`, `data.month`, `data.year`.

```bash
curl -s https://api.cpfhub.io/cpf/12345678909 -H "x-api-key: $CPFHUB_API_KEY"
```

- 1 credit per CPF found.
- `404` = CPF not in the database. This is a normal result and is not billed. Tell the user the CPF may be mistyped.
- `400`/`422` = invalid format or check digit (not billed). Ask the user to check the number.

## 2. Real-time check at Receita Federal (Consulta em Tempo Real)

`POST /cpf/realtime` with JSON `{"cpf": "...", "birthDate": "DD/MM/AAAA"}`. You need the holder's birth date; ask for it if you don't have it.

```bash
curl -s --max-time 60 -X POST https://api.cpfhub.io/cpf/realtime \
  -H "x-api-key: $CPFHUB_API_KEY" -H "content-type: application/json" \
  -d '{"cpf":"12345678909","birthDate":"15/06/1990"}'
```

Returns `data.name`, `data.birthDate`, `data.situation`, `data.deathYear`, and when available `data.emissionDate`, `data.emissionTime`, `data.controlCode`, `data.validationUrl`, `data.validationHtmlUrl`.

| `situation` | Tell the user |
|---|---|
| `REGULAR` | The CPF is regular, with no pending issues. |
| `PENDENTE DE REGULARIZAÇÃO` | There is a pending issue (usually a missing tax return or registration update). |
| `SUSPENSA` | The registration is suspended (incorrect or incomplete data). |
| `CANCELADA` | The registration was cancelled. |
| `NULA` | The registration was annulled (fraud). |
| `TITULAR FALECIDO` | Receita Federal records the holder as deceased. |

Rules:
- `deathYear` is an integer or `null`. Never present `null` as proof that the person is alive.
- ~1 s typical (not an SLA). Use a 60 s timeout.
- 1.5 credits, only on HTTP 200 (any `situation`). `422` (birth date doesn't match, or Receita refused), `429` and `502`/`503` are not billed. On `502`/`503`, retry after 2 s, 4 s, 8 s.
- Do **not** retry after a client-side timeout: the POST is not idempotent and may have been billed. Check `GET /quota` first.
- `validationHtmlUrl` opens the proof for anyone with the link. Don't paste it into shared channels or logs.

## 3. Credits

`GET /quota` → `data.plan`, `data.remainingCredits`, `data.usedCredits`, `data.billingStatus`. Free.

## Limits

Default per key: 30/min (simple) and 5/min (real-time). On `429`, wait the `Retry-After` seconds. For many CPFs, use `POST /cpf/bulk` (up to 10,000, simple lookup only) instead of looping.

## Privacy

Confirm the CPF with the user before looking it up. Don't repeat full CPFs in the conversation; use the result only for the purpose the user stated.

## Prefer MCP when available

If the client supports MCP, connect the remote server `https://api.cpfhub.io/mcp` (header `x-api-key`) and use the tools `lookup_cpf`, `lookup_cpf_realtime` and `get_quota_info` instead of raw HTTP.

Docs: https://www.cpfhub.io/documentacao · llms.txt: https://www.cpfhub.io/llms.txt
