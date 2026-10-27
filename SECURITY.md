# Security

## Plugin marketplace namespace & impersonation monitoring

Mollie's MCP/AI integration (`mollie/ai`) is distributed through four marketplace/extension ecosystems, tracked as five rows below since Cursor has two independently governed listings (the official marketplace and the community directory). This section tracks who owns the "mollie" listing on each, and defines the recurring audit used to catch impersonating listings.

### Current namespace status

| Platform | Registry | Owned by Mollie? | Notes |
|---|---|---|---|
| Claude Plugin Marketplace | [claude.com/marketplace/connectors/mollie](https://claude.com/marketplace/connectors/mollie) | Yes | Listed as "Mollie B.V.", Financial services category |
| Codex / OpenAI | ChatGPT/Codex universal plugin directory | Yes | Listed as developer "Mollie", mollie.com, Finance category |
| Cursor (official) | [cursor.com/marketplace](https://cursor.com/marketplace) | No | Not yet submitted/listed on the official, Cursor-reviewed marketplace. Tracked in DEVREL-1599 |
| Cursor (community) | [cursor.directory/plugins/mcp-mollie](https://cursor.directory/plugins/mcp-mollie) | Yes | Third-party community directory, confirmed owned/controlled by Mollie |
| Gemini CLI | [geminicli.com/extensions/?name=mollieai](https://geminicli.com/extensions/?name=mollieai) (auto-crawled gallery) | Yes | Listed as "mollieai", pointing to `github.com/mollie/ai`. Note: the shorter `geminicli.com/extensions/mollie` URL still 404s — use the `?name=mollieai` query URL instead |

Last verified: 2026-10-23. This table should be updated after every audit below.

### Recurring audit

See [MARKETPLACE_AUDIT_RUNBOOK.md](./docs/runbooks/MARKETPLACE_AUDIT_RUNBOOK.md) for the recurring monthly audit steps used to catch impersonating "mollie" listings.
