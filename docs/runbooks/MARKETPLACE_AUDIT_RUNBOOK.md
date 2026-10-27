# Marketplace Audit Runbook

Recurring audit to catch "mollie" namespace impersonation across the plugin/extension marketplaces where `mollie/ai` is distributed. See [SECURITY.md](../../SECURITY.md) for the current namespace ownership status table.

**Cadence:** monthly.

**Owner:** DevRel team (see Linear ticket assignee on DEVREL-1599 for the current point of contact).

## Steps

1. Claude: visit [claude.com/marketplace/connectors/mollie](https://claude.com/marketplace/connectors/mollie) and confirm the listing still shows "Mollie B.V." as publisher. Search claude.com/marketplace for other listings containing "mollie" or close lookalikes (e.g. "molly", "mollie-pay", "mollie-official") and investigate any unexpected results.
2. Codex / OpenAI: search the ChatGPT/Codex plugin directory for "mollie" and confirm the listed developer is still "Mollie" / mollie.com. Investigate any additional "mollie"-like listings.
3. Cursor: search both [cursor.com/marketplace](https://cursor.com/marketplace) and [cursor.directory](https://cursor.directory) for "mollie" and lookalikes. Confirm the cursor.directory listing is unchanged and still accurate. Note whether the official cursor.com/marketplace submission has been completed yet.
4. Gemini CLI: visit [geminicli.com/extensions/?name=mollieai](https://geminicli.com/extensions/?name=mollieai) and confirm the listing still points to `github.com/mollie/ai`. Also search the extension gallery at [geminicli.com/extensions](https://geminicli.com/extensions) for "mollie" and lookalikes. Note: the shorter `geminicli.com/extensions/mollie` URL 404s — that is expected and not a sign of a problem; always use the `?name=mollieai` query URL to check the real listing.
5. Update the namespace status table in [SECURITY.md](../../SECURITY.md) with the audit date and any findings.
6. If an impersonating or suspicious listing is found on any platform, report it through that platform's official abuse/takedown process and notify the DevRel team and security stakeholders immediately.

**Reference:** Linear ticket [DEVREL-1599](https://linear.app/mollie/issue/DEVREL-1599/claim-mollie-namespace-and-monitor-plugin-marketplaces-for), parent [DEVREL-1603](https://linear.app/mollie/issue/DEVREL-1603/track-mitigations-from-the-mcpai-offering-risk-assessment-m-001-m-008) (risk R-005 / mitigation M-005).
