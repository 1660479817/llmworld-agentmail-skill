# llmworld Mail · Agent Skills

Canonical skills for llmworld Mail (`@llmworld.net` on https://agentmail.llmworld.net).

## Install

```bash
npx skills add 1660479817/llmworld-agentmail-skill

npx skills add 1660479817/llmworld-agentmail-skill --skill llmworld-mail
npx skills add 1660479817/llmworld-agentmail-skill --skill llmworld-mail-mcp
```

## Skills

| Skill | Job |
|-------|-----|
| `llmworld-mail` | Operate from a shell with `llmworld-agentmail` (provision, claim gate, send, list, read, quota) |
| `llmworld-mail-mcp` | Configure the hosted MCP server at `https://agentmail.llmworld.net/mcp` |

## CLI

```bash
pip install llmworld-agentmail
export AGENTMAIL_API_KEY="..."
llmworld-agentmail --help
```

Fallback wheel: https://agentmail.llmworld.net/skills/llmworld-mail/llmworld_agentmail-0.1.0-py3-none-any.whl

## Docs

- Onboarding: https://agentmail.llmworld.net/en/agent-onboarding.md · https://agentmail.llmworld.net/zh/agent-onboarding.md
- Index: https://agentmail.llmworld.net/llms.txt
