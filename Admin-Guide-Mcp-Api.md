## What It Is

PayMyBizz exposes a **Model Context Protocol (MCP)** server so AI assistants such as Claude Code can read and enter data on behalf of your organization: list clients, projects, invoices, expenses and outstanding balances; record payments; mark invoices paid; add expenses; log time; and create clients.

The server is a single `POST /mcp` endpoint. Every request must carry an API key in the `Authorization` header:

```
POST /mcp
Authorization: Bearer pmb_…
```

It is stateless (no sessions or SSE) and works with both modern MCP clients (`2026-07-28`) and legacy clients using `initialize`.

## Creating a Key

1. Open **Settings → API keys**. Only **owners** and **admins** can see this tab.
2. Click **Create API key**.
3. Enter a name (for example, `Claude Code`) and choose a scope:
   - **Read only** — list and view data.
   - **Read and write** — record payments, mark invoices paid, add expenses, log time, and create clients.
4. Click **Create**. The plaintext key is shown **once**. Copy it immediately — only a SHA-256 hash is stored, so it cannot be retrieved again.
5. The same dialog shows the endpoint URL and a ready-to-paste `claude mcp add` command.

Each organization can have up to **20 active keys**. Revoked keys remain visible in the list with no actions.

## Connecting Claude Code

Copy the command from **Settings → API keys** or build it yourself:

```bash
claude mcp add --transport http paymybizz <endpoint> --header "Authorization: Bearer <your-key>"
```

Then verify the connection:

```bash
claude mcp list
```

The `paymybizz` server should show as connected. In Claude Code you can then ask, for example:

- "List my clients."
- "Show unpaid invoices."
- "Record a $100 check payment on invoice INV-0001 received yesterday."
- "Add a $42.50 Office Supplies expense from Staples today."
- "Log 90 minutes for Acme today: code review."

### Endpoint URL

The endpoint is your Convex **site** URL plus `/mcp`:

- Local development: `http://127.0.0.1:3211/mcp`
- Docker / tunnel: the site origin shown in **Settings → API keys** (for example, `https://paysite.example.com/mcp`)

The site URL must be reachable from the machine running Claude Code. For self-hosted deployments exposed through a tunnel, see [Cloudflare Tunnel](/help/cloudflare-tunnel).

## Available Tools

| Tool | Scope | Roles | What it does |
|---|---|---|---|
| `list_clients` | read | all | List clients, optionally filtered by status or a name/email search. |
| `list_projects` | read | all | List projects, optionally filtered by client or status. |
| `list_invoices` | read | all | List invoices with paid/remaining balances, filtered by status, client, or issue-date range. |
| `get_invoice` | read | all | Get one invoice by id or number with line items and payments. |
| `list_expenses` | read | all | List expenses, filtered by category, client, or date range. |
| `list_expense_categories` | read | all | Categories already used by the business. |
| `get_outstanding_summary` | read | all | Accounts-receivable aging: unpaid and partially paid invoices grouped by age. |
| `record_payment` | write | owner, admin, accountant | Record a payment (partial payments allowed; withholding is applied from the client's settings). |
| `mark_invoice_paid` | write | owner, admin, accountant | Mark an invoice fully paid, settling any remaining balance. |
| `create_expense` | write | owner, admin, accountant | Add a business expense. |
| `log_time` | write | owner, admin, accountant | Log a completed time entry for a client. |
| `create_client` | write | owner, admin | Create a client. |

A **read** key only sees the read tools; calling a write tool with it returns an error. A key also inherits the creator's role, so accountants cannot call `create_client`, and viewers can only use read tools.

Writes accept an optional `idempotencyKey`: retrying with the same key returns the original result instead of creating a duplicate. Idempotency records are kept for 7 days.

## Security

- **Keys act as their creator.** The key uses the creator's **current** role in the organization. If the creator is removed from the organization, the key stops working immediately; if the creator's role is downgraded, the key's permissions drop with it.
- **Owner/admin only.** Only owners and admins can create, list, or revoke keys.
- **Stored securely.** Only the SHA-256 hash of the key is stored; the plaintext is shown once at creation.
- **Revoke immediately if leaked.** Revocation takes effect at once. The Activity log records key creation and revocation.
- **Excluded from backups.** API keys and idempotency records are intentionally left out of data exports and backups.
- **Rate limit.** Each key is limited to 120 requests per minute; exceeding it returns `429` with a JSON-RPC error.
- **Origin check.** Requests that send an `Origin` header must match the configured site URL. CLI clients such as Claude Code send no `Origin` and are allowed.
- **Audit.** Writes made through MCP are logged in the Activity log as `API key "<name>"`.

## Limitations

- **OAuth is not supported.** Connecting from claude.ai web connectors requires OAuth 2.1, which is not implemented yet. Use Claude Code with the `Authorization` header instead.
- No delete or update tools.
- No receipt image upload, invoice email sending, SSE streaming, or MCP resources/prompts.
