<img src="icon.svg" alt="" width="56" height="56">

# Tax AI MCP

Your 2026 federal tax return, filled in by the AI you already use: ChatGPT, Claude, Claude Code, Cursor, Codex, Kazi or any MCP client. Your assistant types in what's on your W-2s and 1099s; the IRS's own instructions work out every line it computes. Each number links to the IRS wording it came from, and you see each page before you sign.

- **Every computed line from the IRS.** Form 1040 with Schedules 1, 1-A, 2, 3, 8812 and EIC, and the worksheets they point to. A computed line follows the IRS's instructions, worksheets and tables, each with its IRS source.
- **Your AI enters inputs only.** Each field after reading every IRS rule for it. A value for a computed line is refused.
- **We never see your identity.** No Social Security number, name, address or bank details reach the server. Your assistant fills them into the downloaded PDF on your device.
- **The IRS's own PDFs.** The return comes out as the IRS's fillable forms, filled and read back to check every field.
- **Not tax advice.** Judgment calls come back as questions for you, quoted from the IRS.
- **One hosted address:** `https://api.taxmcp.ai/mcp` (Streamable HTTP, OAuth sign-in with a Kazi account).

Website: [taxmcp.ai](https://taxmcp.ai) · Official MCP Registry: [`ai.taxmcp/taxmcp`](https://registry.modelcontextprotocol.io/v0.1/servers/ai.taxmcp%2Ftaxmcp/versions/latest)

## Connect

Add this address as a remote MCP server:

```
https://api.taxmcp.ai/mcp
```

| App | How |
|---|---|
| ChatGPT | On chatgpt.com, open Plugins and click Add. [Steps](https://taxmcp.ai/connect) |
| Claude (web, Desktop, Cowork) | On claude.ai, open Plugins and click Add. [Steps](https://taxmcp.ai/connect) |
| Claude Code | `claude mcp add --transport http taxmcp https://api.taxmcp.ai/mcp`, then `/mcp` to sign in. |
| Cursor, VS Code, Codex, Zed, Goose, Devin, Gemini | [Steps](https://taxmcp.ai/connect) |
| Kazi | Built in: nothing to paste and no separate sign-in. |

Any client that takes a remote server:

```json
{ "mcpServers": { "taxmcp": { "url": "https://api.taxmcp.ai/mcp" } } }
```

Listing the tools needs no sign-in; working on a return signs you in with a Kazi account.

## Tools

| Tool | What it does |
|---|---|
| `return.create` | Starts an empty return and gives its `return_id`. Kept until 7 days after its last use. |
| `return.list` | Your returns, with when each is deleted. |
| `return.delete` | Deletes a return and every page of it, now. |
| `page.get` | One page: every field with its line, printed label, whether it is yours to fill or computed, and its value. |
| `page.rules` | Every IRS rule for a page, grouped by field. |
| `field.rules` | One field's rules, each with the IRS passage it comes from. |
| `field.set` | Enters one input field, with the rules considered for it. |
| `field.batch` | Enters several input fields at once, each as `field.set` would; all or nothing. |
| `field.formula` | How a computed line is worked out, next to the IRS sentences it was read from. |
| `page.draft` | The page so far: values entered and computed, inputs still owed, failed checks. |
| `page.render` | The page drawn over the printed IRS form, each computed value linked to its formula. |
| `page.remove` | Takes one page out of a return and recomputes it. |
| `return.export` | The return as the IRS's own fillable PDFs, identity boxes left for you to fill. |
| `forms.search` | Finds an IRS form by name, number or purpose. |
| `law.search` | Searches the IRS instructions, the Internal Revenue Code and the regulations. |
| `skills.search` | Looks for a written method for a common job. |
| `skills.get` | Reads one method. |
| `formula.report` | Reports a computed line that does not do what its IRS sentence says. |
| `support.contact` | Sends a message to the people who run the service. |

## About this repository

Tax AI MCP is a hosted service; its server is not open source. This repository holds what directories read to list it: this README, [`server.json`](server.json) for the Official MCP Registry, [`glama.json`](glama.json) and the icon.

Support: [taxmcp.ai/support](https://taxmcp.ai/support) · Privacy: [taxmcp.ai/privacy](https://taxmcp.ai/privacy) · Terms: [taxmcp.ai/terms](https://taxmcp.ai/terms)
