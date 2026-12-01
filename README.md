# llmworld-agentmail（CLI + Skill）

客户 Agent 对接 [https://agentmail.llmworld.net](https://agentmail.llmworld.net) 的工具包。

## 安装 CLI

```bash
pip install llmworld-agentmail
llmworld-agentmail --help
```

备用 wheel：

```bash
pip install https://agentmail.llmworld.net/skills/llmworld-mail/llmworld_agentmail-0.1.0-py3-none-any.whl
```

## Skill

```bash
npx skills add 1660479817/llmworld-agentmail-skill
```

公网：https://agentmail.llmworld.net/skills/llmworld-mail/SKILL.md  

## 最小闭环

```bash
llmworld-agentmail provision --email owner@example.com --username my-agent --pretty
# STOP — 主人 claim 后：
llmworld-agentmail config set-key 'am_...'
llmworld-agentmail whoami --pretty
```

## 文档

- https://agentmail.llmworld.net/llms.txt  
- https://agentmail.llmworld.net/zh/agent-onboarding.md  
