<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/koywe-wordmark-dark.svg">
    <img src="docs/assets/koywe-wordmark-light.svg" height="40" alt="Koywe">
  </picture>
</p>

# Koywe plugins for AI agents

This repo publishes Koywe's MCP server to AI agent marketplaces: **Cursor** (also known as **Grok Build**) and **Grok Bot**.

The plugin contains no code. It points to Koywe's hosted MCP server, and each person signs in with their own Koywe account over OAuth. There are no API keys or secrets.

| Plugin | What it does |
| --- | --- |
| [`koywe`](plugins/koywe) | Operate your Koywe account from your agent: balances, orders, payouts, pay-ins, conversions and crypto. A person approves every outgoing payment in Koywe. |

Docs: [docs.koywe.com/en/ai-assistants](https://docs.koywe.com/en/ai-assistants)

To report a vulnerability, write to [soporte@koywe.com](mailto:soporte@koywe.com). Please do not open a public issue.

## License

[MIT](LICENSE) © Koywe
