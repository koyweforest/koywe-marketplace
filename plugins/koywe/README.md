# Koywe for AI agents

Operate your Koywe account from Cursor, Grok Build or Grok Bot: check balances and orders, quote and prepare payments.
**AI prepares, a person approves, Koywe executes.**

## What it does

The plugin connects your agent to Koywe's MCP server. It installs no code: it points to Koywe's hosted server, and each person signs in with their own account.

| Area | What you can ask |
| --- | --- |
| Balances and activity | "What's my USDC balance?", "Show me November's account statement" |
| Orders | "Find the order with reference ABC-123", "List this week's COP orders" |
| Payouts | "Quote a 500 USD payout to this contact", "Prepare the withdrawal to my bank account" |
| Collections | "Create a 50,000 CLP payment link", "Give me the deposit details" |
| Conversions and crypto | "Compare quotes to convert MXN to USDT", "Prepare a 1,000 USDC buy" |
| Contacts | "Add this bank account to Supplier Inc." |
| Approvals and rules | "What's waiting for approval?", "Propose a rule for payouts over 10,000 USD" |
| Webhooks | "Did the webhook for order ABC-123 reach my endpoint?" |

The server exposes about 60 tools. The agent picks the right ones for each request.

## Signing in

1. Install the plugin from the marketplace.
2. In your editor's MCP settings, connect the `koywe` server. A browser window opens.
3. Sign in to Koywe, choose the organization and merchants you want to share, and choose the permissions. Only read access is preselected; payouts, crypto and contacts are granted separately.

The plugin holds no API keys or secrets: sign-in is OAuth with your own account. A connection lasts one day, then you sign in again. You can revoke it at any time from **Connected apps** in your Koywe user menu.

Koywe shows your editor as an "unverified client". That's expected: editors register themselves when they connect.

## Production

The plugin connects to **production** (`https://mcp.koywe.com/mcp`): your real account, where operations move real money. To test without real money, see the sandbox setup in the [Koywe docs](https://docs.koywe.com/en/ai-assistants).

## A person confirms what leaves your account

The MCP server can't approve operations on your behalf. So:

- **Payouts, transfers, conversions, crypto buys, and new bank accounts or wallets** wait until the person who prepared them signs with their passkey in Koywe and, if your policy requires it, your approvers approve them.
- If Koywe can't guarantee that approval (the organization doesn't require it, or the merchant has a credit line that releases crypto buys), the MCP **doesn't create** the operation and returns `POLICY_NOT_ENFORCED`. If it can't tell, it doesn't create it either.
- Operations that only bring money in (payment links, deposits, crypto sells) or don't move money (creating or editing a contact's details, resending a notification) skip that step.

The agent can prepare, quote and compare. You decide.

## Privacy and security

- The agent only sees the organization and merchants you chose when signing in.
- Read and write permissions are granted separately.
- To report a vulnerability, write to [soporte@koywe.com](mailto:soporte@koywe.com). Please do not open a public issue.

## Support

Something not working? Write to [soporte@koywe.com](mailto:soporte@koywe.com) or open an issue in [koyweforest/koywe-marketplace](https://github.com/koyweforest/koywe-marketplace/issues).

## License

[MIT](https://github.com/koyweforest/koywe-marketplace/blob/main/LICENSE)
