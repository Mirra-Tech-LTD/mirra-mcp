# Mirra MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mirra-tech-ltd-mirra-mcp-fdca4093/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mirra-tech-ltd-mirra-mcp-fdca4093)


Check and improve your website from your AI assistant. Ask Claude, ChatGPT, Cursor, n8n or any MCP client *"what's new on my site?"* and it reads your [Mirra](https://mirra.page) reports: page speed, SEO issues, AI search visibility, security, A/B test results and the fixes waiting for your OK. With your permission it can also approve fixes, start tests and make redesigns.

- **Endpoint:** `https://app.mirra.page/api/mcp` (remote, Streamable HTTP)
- **Sign-in:** OAuth 2.1 with your Mirra account. You pick the workspace and whether the assistant may make changes. Nothing to install, no API key to paste.
- **Free to start:** speed and security checks work on any public site without a plan, and the free plans cover one site per product. Paid plans raise the limits.
- **Registry:** `page.mirra/mirra` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=page.mirra).

## Example

> **You:** How fast is mirra.page on mobile, and what would help most?

The assistant calls `check_speed` and gets a real PageSpeed result back (this one ran on 10 December 2026):

```json
{
  "strategy": "mobile",
  "url": "https://mirra.page/",
  "score": 100,
  "metrics": { "lcpMs": 1051, "cls": 0, "tbtMs": 52, "fcpMs": 1051, "speedIndexMs": 2358 },
  "opportunities": [
    { "title": "Render-blocking requests", "detail": "Est savings of 150 ms", "savingsMs": 150 },
    { "title": "Reduce unused JavaScript", "detail": "Est savings of 159 KiB", "savingsBytes": 162752 }
  ]
}
```

Your assistant turns that into a short answer, for example:

> mirra.page scores 100 on mobile: the largest paint shows in 1.1 s with no layout shift. The biggest remaining win is the render-blocking requests (about 150 ms), then 159 KiB of unused JavaScript.

## Connect

**Claude (claude.ai and the desktop app):** Settings → Connectors → Add custom connector → paste `https://app.mirra.page/api/mcp`. Guide: [mirra.page/resources/mirra-mcp-claude](https://mirra.page/resources/mirra-mcp-claude)

**Claude Code:**

```bash
claude mcp add --transport http mirra https://app.mirra.page/api/mcp
```

**Cursor:** add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "mirra": { "url": "https://app.mirra.page/api/mcp" } } }
```

**ChatGPT:** Settings → Connectors → Create → paste the endpoint URL (developer mode).

**n8n:** an MCP Client node (or MCP Client Tool under an AI Agent), transport HTTP Streamable, the endpoint above, authentication MCP OAuth2 with Register Client Automatically on.

**VS Code, Windsurf and other MCP clients:** add a remote (HTTP) server with the endpoint URL. The client opens the Mirra sign-in page on first use.

Revoke access any time in Mirra under Settings → Account → Connected assistants.

## Tools

60 tools. Read-only tools work with any connection. Tools marked ✎ change something and need the "make changes" permission on the sign-in page; the assistant asks you first.

| Job | Tools |
|---|---|
| **Check any public site** (no plan needed) | `check_speed` PageSpeed score, metrics and top fixes · `scan_security` SSL, domain expiry, SPF/DMARC, Safe Browsing, vulnerable software · `get_brand` colours, fonts and tone · `search_styles` Mirra design styles |
| **Your account** | `account_status` · `list_workspaces` · `capabilities` · `list_services` · `upgrade` (returns a link; plans are bought in the browser) |
| **Add a site** | `add_site` ✎ every product on its free plan · `connect_service` ✎ one product · `verify_install` checks the tag · `try_page` ✎ one-page speed trial · `get_job` |
| **What's new and what to decide** | `whats_new` alerts, decisions and results · `list_actions` fixes waiting for you · `approve_action` ✎ · `skip_action` ✎ · `site_report` the latest numbers |
| **SEO and AI search** (Mirra Rank) | `rank_overview` · `rank_issues` · `rank_indexing` · `rank_ai_visibility` are you named in ChatGPT, Perplexity and Google AI answers · `rank_citations` · `rank_fact_check` · `rank_correct_fact` ✎ · `rank_competitors` · `rank_set_competitor` ✎ · `rank_demand` · `rank_page_gaps` · `rank_results` · `rank_weekly` · `rank_add_fix` ✎ · `rank_draft_page` ✎ · `rank_edit_draft` ✎ · `rank_publish_status` |
| **A/B tests** (Mirra Lift) | `lift_list_tests` · `lift_get_results` numbers and verdict · `lift_check_element` · `lift_generate_versions` ✎ new texts with AI · `lift_create_test` ✎ draft test · `lift_resume` ✎ · `lift_pause` ✎ |
| **Redesigns** (Mirra Transform) | `transform_site` ✎ 2 or 3 designs in Mirra styles · `preview_design` · `edit_design` ✎ · `list_versions` · `restore_version` ✎ · `buy_design` ✎ (checkout link, paid in the browser) · `get_order` |
| **Mirra-built sites** | `site_get` · `site_schema` · `site_patch` ✎ · `site_upload_asset` ✎ · `site_versions` · `site_restore` ✎ · `site_preview` · `site_publish` ✎ |
| **Alerts** | `get_notifications` · `set_notifications` ✎ Slack |

Prompts: `mirra_today` and `mirra_week` give a short daily or weekly rundown.

## Things to ask

- "How fast is example.com on mobile, and what should I fix first?"
- "Run a security check on example.com."
- "What's new on my site this week?"
- "Does ChatGPT recommend us when people ask for a coffee roaster in Exeter?"
- "Write a better meta description for our gifts page and add it as a fix."
- "How is the A/B test on the home page headline doing?"
- "Add shop.example.com to Mirra."

## In workflows

The same tools work in automation tools that speak MCP (n8n, Make's MCP Client) and in Mirra's Zapier integration (invite only for now):

- Every Monday, `site_report` to Slack or email.
- Every morning, `whats_new` and a message only when there is a new alert or decision.
- After each deploy, `check_speed` on the home page next to last week's score.
- An AI agent reads `list_actions`, asks you in chat, then runs `approve_action` or `skip_action`.

## Safety

The assistant never pays for anything: plans and designs are bought in the browser. It can only make changes if you ticked "make changes" when you connected, every change shows in Mirra, and site changes can be rolled back. Text the tools read from websites is marked as untrusted data.

## Links

- Website: https://mirra.page
- MCP page: https://mirra.page/mcp
- Docs: https://app.mirra.page/docs
- Support: https://mirra.page/contact
