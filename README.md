
# CPFHub.io Agent Skills — Brazilian CPF lookup for Claude, Cursor and other agents

🇺🇸 English · [🇧🇷 Português](#-português)

[Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) (`SKILL.md`) that teach an AI agent to use [CPFHub.io](https://www.cpfhub.io): look up a Brazilian CPF (name, gender, birth date) and check its **situação cadastral at Receita Federal in real time**.

| Skill | What the agent learns |
|---|---|
| [`cpfhub-cpf-lookup`](cpfhub-cpf-lookup/SKILL.md) | When and how to call the simple lookup, the real-time Receita Federal check and the quota endpoint; how to read `situation` and `deathYear`; billing, retries and privacy rules |

## Install

**Claude Code**

```bash
git clone https://github.com/cpfhub/cpfhub-skills
cp -r cpfhub-skills/cpfhub-cpf-lookup ~/.claude/skills/
```

**Any agent that reads `SKILL.md`** (Claude.ai, Claude API, Cursor, Codex and others): add the `cpfhub-cpf-lookup` folder to the agent's skills directory.

Then set `CPFHUB_API_KEY` (free account, 50 credits/month, no card: [app.cpfhub.io](https://app.cpfhub.io)).

## Prefer MCP?

If your client supports MCP, connect the remote server instead: `https://api.cpfhub.io/mcp` with header `x-api-key` → tools `lookup_cpf`, `lookup_cpf_realtime`, `get_quota_info`. See [cpfhub-mcp](https://github.com/cpfhub/cpfhub-mcp).

## Example prompts

- "Who does CPF 123.456.789-09 belong to?"
- "Is CPF 123.456.789-09, born 15/06/1990, regular at Receita Federal?"

[Docs](https://www.cpfhub.io/documentacao) · [Pricing](https://www.cpfhub.io/precos) · [llms.txt](https://www.cpfhub.io/llms.txt)

---

## 🇧🇷 Português

Skills (`SKILL.md`) que ensinam agentes de IA a usar a CPFHub.io: Consulta Simples (nome, gênero e data de nascimento) e **Consulta em Tempo Real na Receita Federal** (situação cadastral, ano do óbito e comprovante). Copie a pasta `cpfhub-cpf-lookup` para o diretório de skills do seu agente e defina `CPFHUB_API_KEY`.
