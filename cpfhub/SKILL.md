---
name: cpfhub
description: Use to integrate the CPFHub.io API into a project. CPF and CNPJ lookup (Brazilian individual and company taxpayer IDs), registration status at Receita Federal, batch lookup, Identity Verification (ID document, selfie and liveness) and Electronic Signature.
---

# Integrate CPFHub.io

CPFHub.io is a REST API with one API key and one credit balance for every product. A CPF is Brazil's individual taxpayer ID, a CNPJ is the company one, and Receita Federal is Brazil's federal tax authority.

- Base URL: `https://api.cpfhub.io` (JSON, no version prefix)
- Authentication: `x-api-key` header, with the key read from the `CPFHUB_API_KEY` environment variable. There is no `Authorization: Bearer`.
- Index for AI: https://www.cpfhub.io/en/llms.txt
- OpenAPI 3.1: https://www.cpfhub.io/openapi.json

This file says how to run the integration. Fields, errors and complete examples are on each product page. API error messages are in Portuguese.

Talk to the person in their own language, whatever the language of this file. In code, comments and texts shown to users, follow the language the project already uses.

## Before you start

1. **Does the person only want to look things up in the conversation, without writing code?** Then do not integrate the API. Help them connect the MCP server (`https://api.cpfhub.io/mcp`) with https://www.cpfhub.io/en/documentation/ai/mcp/md and stop here.
2. **Read the project.** Check the language, framework, HTTP client, error handling and tests. Follow what is already there and add no dependency without need.
3. **Ask what the code cannot tell you:** which product to use, where it goes in the system and what to do when the result is negative. Ask everything at once.

## Choose the product

| The person wants | Endpoint | Default cost | Read before implementing |
|---|---|---|---|
| Name, gender and date of birth from a CPF | `GET /cpf/{cpf}` | 1 credit per CPF found | https://www.cpfhub.io/en/documentation/reference/cpf/md |
| Registration status, year of death and proof from Receita Federal | `POST /cpf/realtime` | 1.5 credits per confirmed lookup | https://www.cpfhub.io/en/documentation/reference/cpf-realtime/md |
| A list of up to 10,000 CPFs | `POST /cpf/bulk` | 1 credit per CPF found | https://www.cpfhub.io/en/documentation/reference/batch/md |
| Registration status of up to 10,000 CPFs | `POST /cpf/bulk/realtime` | 1.5 credits per CPF confirmed | https://www.cpfhub.io/en/documentation/reference/batch-realtime/md |
| Company data and partners | `GET /cnpj/{cnpj}` | 1 credit per CNPJ found | https://www.cpfhub.io/en/documentation/reference/cnpj/md |
| A list of up to 10,000 CNPJs | `POST /cnpj/bulk` | 1 credit per CNPJ found | https://www.cpfhub.io/en/documentation/reference/cnpj-batch/md |
| Confirm that a person is who they say they are | `POST /kyc/links` | 5 credits per processed session | https://www.cpfhub.io/en/documentation/reference/identity-verification/md |
| Send a PDF to be signed | `POST /sign/documents` | 3 credits per completed document, plus any verifications requested | https://www.cpfhub.io/documentacao/referencia/assinatura-eletronica.md (in Portuguese) |
| Check the balance | `GET /quota` | Free | https://www.cpfhub.io/en/documentation/reference/quota/md |

Read the whole page of the chosen product and follow the prompt at the end of it, when there is one.

A name and a CPF do not prove identity. If the person needs to know who is on the other side, use Identity Verification.

## Suggest what makes sense

The person may not know there is a better way. After reading the project, compare it with the table. When something fits, **suggest it before implementing, explain the benefit in one sentence and wait for the answer**. If nothing fits, suggest nothing.

| What you saw in the project | What to do |
|---|---|
| Looks up one CPF or CNPJ and uses the answer right away | Do not suggest a webhook. The answer comes in the call itself |
| Uses Identity Verification and needs to act after the decision | Suggest the `kyc.decision` webhook. The person being verified finishes in their own time |
| Uses Electronic Signature and needs to know when the document moves forward | Suggest the `signature.*` webhooks, only with the events the system will handle |
| Polls either of these two results from time to time | Suggest replacing the polling with the webhook |
| Processes a batch of CPFs or CNPJs | Batches have no webhook. Check the status at intervals, as the batch page explains |
| Looks up a list one item at a time | Suggest the batch lookup |
| Looks up the same CPF or CNPJ more than once | Suggest storing the result for as long as the business needs it |
| Blocks signup when the API fails | Ask what should happen: try again later, review by hand or decline |

Example of a suggestion: "I see the account is unlocked after the verification. I can create a webhook so your system receives the decision as soon as it is made. Do you want me to set it up?"

### If the person accepts the webhook

Read the page of the event (links in step 5 of "Implement") and the routes at https://api.cpfhub.io/swagger#tag/webhooks. Then:

1. Create the route in the project. It checks the signature against the raw body, ignores repeated events, stores the event and replies `2xx` within 10 seconds.
2. Confirm the public `https` URL with the person. **No public URL yet?** Leave the route ready, say what is missing and stop here. Do not register a temporary address.
3. Check `GET /webhooks` for what is already registered. If the URL is already there, propose changing its events instead of creating another one.
4. Show the URL and the events and ask for permission to register them with `POST /webhooks`. It is free.
5. The secret appears only in that response. Write it straight to `CPFHUB_WEBHOOK_SECRET`, in the project's environment, without showing it in the conversation or in a log. Remind the person to save it in production too.
6. With the route live and the secret saved, send the test event with `POST /webhooks/{id}/test`, check the delivery and report the result.

Do not delete, pause or rotate the secret of a webhook that already existed unless the person asks.

## Implement

1. Ask the person to create the key at https://app.cpfhub.io/api-keys and save it as `CPFHUB_API_KEY` in the project's environment file. The Free plan has 50 credits a month, no card required. **Never ask them to paste the key in the conversation.**
2. Add `CPFHUB_API_KEY` to the example environment file, without a value. Check that the file with the real key is kept out of the repository.
3. Write the call on the server. If you create an endpoint of your own, require the project's authentication and limit its use.
4. Handle every result the product page lists. "Not found", "invalid input", "out of credits" and "temporary failure" are different things to the caller.
5. If the product uses webhooks, check the signature before trusting the content and ignore repeated events.
   Identity Verification: https://www.cpfhub.io/en/documentation/reference/identity-verification-webhook/md
   Electronic Signature: https://www.cpfhub.io/documentacao/referencia/assinatura-eletronica-webhook.md (in Portuguese)

## Test without spending credits

**There is no test environment: every real lookup is charged.**

- In tests, mock the HTTP responses. Use fictitious data only: CPFs `12345678909` and `11144477735`, CNPJ `11222333000181`.
- To check that the key works, call `GET /quota`. It is free.
- Before any call that spends credits, say how much it costs and ask for permission.

## Common mistakes

- **The key in the browser or the app.** It is a server-side secret.
- **CPF or CNPJ as a number.** It loses the leading zeros, and a CNPJ can contain letters. Use text.
- **Treating a `404` for a CPF or CNPJ as a failure.** It is a normal result, at no cost. Do not retry.
- **Reading errors only one way.** `error` can be text or an object: `typeof body.error === "string" ? body.error : body.error?.message`.
- **Deciding by the message.** Use the HTTP status and `error.code`, when present.
- **Repeating a `POST` that timed out.** It may have been charged. Check first. For Electronic Signature, repeat with the same `Idempotency-Key`.
- **Looking up the same CPF in a loop.** Store the result.
- **Personal data in logs.** Do not log the full CPF, name, date of birth or the key.

## When to retry

| Status | What to do |
|---|---|
| `400`, `401`, `403`, `409`, `422` | Do not retry. Fix the input, the key or the balance. |
| `429` | Wait the seconds in `Retry-After`. If it is over 60, stop: it points to a loop in the code. Without `Retry-After`, do not retry: it is an Electronic Signature limit that does not reset. |
| `502`, `503` | Up to 3 times, with `Retry-After` or increasing waits. Exception: on `POST /cpf/bulk` and `POST /webhooks`, first check whether it was created. |
| `500` | On a `GET`, same as `503`. On a `POST`, do not retry automatically: check first. |

Full list: https://www.cpfhub.io/en/documentation/reference/error-codes/md

## Before you finish

- [ ] The call runs only on the server and reads `CPFHUB_API_KEY` from the environment
- [ ] No log, commit or browser response contains the key or unnecessary personal data
- [ ] Fields that can be `null` are typed that way
- [ ] The tests pass without calling the real API
- [ ] Every suggestion was accepted or declined by the person, and nothing beyond what was agreed was set up
- [ ] The person knows what was created, where the key lives and what each use costs
