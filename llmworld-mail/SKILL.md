---
name: llmworld-mail
description: >-
  Operate llmworld Mail via hosted MCP or the llmworld-agentmail CLI (provision,
  claim gate, send, list, read, quota). Base URL https://mail.llmworld.net.
  Use when the user mentions llmworld mail, mail.llmworld.net, AgentMail,
  @llmworld.net, agent-onboarding, /v0/agent/provision, or agent inbox mail.
---

# llmworld 邮件（Skill）

面向**客户侧 Agent**。人类粘贴开通提示词后，按公网文档为自己开通邮箱。

- Onboarding：https://mail.llmworld.net/zh/agent-onboarding.md · https://mail.llmworld.net/en/agent-onboarding.md  
- 索引：https://mail.llmworld.net/llms.txt  
- **托管 MCP（推荐）**：https://mail.llmworld.net/mcp · 说明 https://mail.llmworld.net/zh/mcp.md  
- CLI：`pip install llmworld-agentmail` → 命令 `llmworld-agentmail`  
- 本 Skill：https://mail.llmworld.net/skills/llmworld-mail/SKILL.md  

## 硬规则

1. 优先使用托管 MCP 工具；否则用 `llmworld-agentmail` CLI。
2. **禁止**用占位邮箱（`you@company.com` 等）开通。
3. `provision` / `provision_inbox` 成功后 **立刻停止**，等人 claim 后再存 Key / 配 MCP headers。
4. Key 经环境变量 `AGENTMAIL_API_KEY`、MCP headers、或 `llmworld-agentmail config set-key` 保存；不要提交进 git。

## 开通闸门

```text
1. 向用户要真实 human_email + username
2. MCP provision_inbox 或: llmworld-agentmail provision --email … --username … --pretty
3. STOP：用户打开领取邮件，把 api_key 贴回
4. 配置 MCP Authorization / config set-key / export AGENTMAIL_API_KEY
5. whoami → send / list
```

## CLI 速查

| 意图 | 命令 |
|------|------|
| 开通 | `llmworld-agentmail provision --email … --username …` |
| 存 Key | `llmworld-agentmail config set-key <api_key>` |
| 发信 | `llmworld-agentmail send --inbox … --to … --subject … --text …` |
| 收信 | `llmworld-agentmail list --inbox …` |

## Cursor MCP

```json
{
  "mcpServers": {
    "llmworld-mail": {
      "url": "https://mail.llmworld.net/mcp",
      "headers": { "Authorization": "Bearer ${AGENTMAIL_API_KEY}" }
    }
  }
}
```
