# CPFHub.io Agent Skill: CPF and CNPJ lookup and identity checks in your project

🇺🇸 English · [🇧🇷 Português](#-português)

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) (`SKILL.md`) that teaches Claude, Cursor, Codex and other coding agents to integrate [CPFHub.io](https://www.cpfhub.io/en): CPF and CNPJ lookup, registration status at Receita Federal, batches, Identity Verification and Electronic Signature.

With [`cpfhub`](cpfhub/SKILL.md), the agent learns to:

- read your project and choose the right product and endpoint
- keep the API key on the server and personal data out of logs
- test without spending credits, and ask before any paid call
- handle errors, retries and webhooks

## Install

**Claude Code**

```bash
git clone https://github.com/CPFHub-io/cpfhub-skills
mkdir -p ~/.claude/skills
cp -r cpfhub-skills/cpfhub ~/.claude/skills/
```

**Other agents that read `SKILL.md`:** add the `cpfhub` folder to the agent's skills directory.

Then create a key at [app.cpfhub.io/api-keys](https://app.cpfhub.io/api-keys) and save it as `CPFHUB_API_KEY` in your project's environment. The Free plan has 50 credits a month, no card required.

## Try it

- "Add CPF lookup to my signup form with CPFHub.io."
- "Verify the identity of new customers with CPFHub.io before unlocking the account."
- "Check my whole supplier list by CNPJ with CPFHub.io."

## Just want to look things up in the conversation?

Connect the MCP server instead, with no code: `https://api.cpfhub.io/mcp`. See [cpfhub-mcp](https://github.com/CPFHub-io/cpfhub-mcp).

## Used the previous version?

The `cpfhub` skill replaces `cpfhub-cpf-lookup` and `get-person-by-cpf`. Delete those folders from your skills directory.

[Docs](https://www.cpfhub.io/en/documentation) · [Pricing](https://www.cpfhub.io/en/pricing) · [llms.txt](https://www.cpfhub.io/en/llms.txt)

---

## 🇧🇷 Português

Skill (`SKILL.md`) que ensina agentes de programação a integrar a [CPFHub.io](https://www.cpfhub.io) ao seu projeto: consulta de CPF e CNPJ, situação cadastral na Receita Federal, lotes, verificação de identidade e assinatura eletrônica.

Copie a pasta `cpfhub` para o diretório de skills do seu agente e salve a chave como `CPFHUB_API_KEY` no ambiente do projeto. A skill está em inglês, mas o agente responde no seu idioma.

Para só consultar durante a conversa, use o [servidor MCP](https://github.com/CPFHub-io/cpfhub-mcp).
