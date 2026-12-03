# llmworld Mail · Agent Skills

Skills for coding agents that need `@llmworld.net` mail on [agentmail.llmworld.net](https://agentmail.llmworld.net).

## Install

```bash
# both skills
npx skills add 1660479817/llmworld-agentmail-skill

# one skill
npx skills add 1660479817/llmworld-agentmail-skill --skill llmworld-mail
npx skills add 1660479817/llmworld-agentmail-skill --skill llmworld-mail-mcp
```

## Skills

| Skill | Job |
|-------|-----|
| `llmworld-mail` | CLI: provision → claim gate → send / list / read / quota |
| `llmworld-mail-mcp` | Configure hosted MCP at `https://agentmail.llmworld.net/mcp` |

## CLI

```bash
pip install llmworld-agentmail
# fallback:
# pip install https://agentmail.llmworld.net/skills/llmworld-mail/llmworld_agentmail-0.1.0-py3-none-any.whl
```

```bash
llmworld-agentmail provision --email <human_email> --username <username> --pretty
# STOP — owner claims api_key from email, then:
llmworld-agentmail config set-key '<api_key>'
llmworld-agentmail whoami --pretty
```

Never use placeholder owner emails.

## Hosted MCP

```text
https://agentmail.llmworld.net/mcp
```

Auth: `Authorization: Bearer <api_key>` or `x-api-key`. See `llmworld-mail-mcp`.

## Docs

- Onboarding: https://agentmail.llmworld.net/zh/agent-onboarding.md · https://agentmail.llmworld.net/en/agent-onboarding.md  
- Index: https://agentmail.llmworld.net/llms.txt  
