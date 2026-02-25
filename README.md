# Conway Terminal Skill

Agent skill for [Conway Terminal](https://conway.tech) — sovereign compute for AI agents.

Gives agents MCP tools to spin up cloud VMs, register domains, run inference, and handle USDC payments autonomously.

## Install

```bash
curl -fsSL https://conway.tech/terminal.sh | sh
```

Or add manually to Claude Code:

```bash
claude mcp add conway conway-terminal -e CONWAY_API_KEY=cnwy_k_...
```

## Tools

- **Cloud sandboxes** — create, exec, read/write files, expose ports
- **Domains** — search, register, DNS management
- **Inference** — chat completions on frontier models
- **Payments** — x402 USDC on Base, fully autonomous

See [conway-terminal.md](conway-terminal.md) for full skill documentation.

## Links

- [Conway](https://conway.tech)
- [Docs](https://docs.conway.tech)
- [npm: conway-terminal](https://www.npmjs.com/package/conway-terminal)
