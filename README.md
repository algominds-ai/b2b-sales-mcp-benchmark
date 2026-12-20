# 2026 B2B Sales, Cold Email & LinkedIn MCP Server Benchmark (30 Servers)

[![Interactive Benchmark & Stack Calculator](https://img.shields.io/badge/Live%20Benchmark-heyalgo.ai%2Fmcp%2Fbenchmark-black?style=flat-square)](https://heyalgo.ai/mcp/benchmark)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen.svg?style=flat-square)](LICENSE)

An open, machine-readable comparison of **30 Model Context Protocol (MCP) servers** used by B2B founders, GTM engineers, sales teams, and outbound agencies across **Claude Desktop, Claude Code, ChatGPT, Cursor, VS Code, Codex, and Gemini CLI** (last verified **2026-12-20**).

> **Interactive version + stack replacement calculator:** [heyalgo.ai/mcp/benchmark](https://heyalgo.ai/mcp/benchmark)  
> **Machine-readable exports:** [benchmark.json](benchmark.json) | [benchmark.csv](benchmark.csv)  
> **Disclosure:** Maintained by [HeyAlgo](https://heyalgo.ai) (`ai.heyalgo/mcp`). Corrections, pricing updates, and new MCP server PRs are welcome via Pull Request.

---

## Executive Summary

- **30 B2B sales, enrichment, cold email, LinkedIn, booking, and CRM MCP servers audited** side by side.
- **Categories covered:** Full-stack outbound agents, single-channel cold email sequencers, LinkedIn queues, contact/company enrichment APIs, buying-signal providers, calendar booking servers, and CRM connectors.
- **Key architectural trade-off:** Most sales MCP servers cover one slice of the outbound loop (data lookup, email-only sending, LinkedIn-only queues, or CRM record reads), requiring teams to stitch 3 to 5 separate servers and API keys. Full-stack OAuth 2.1 servers like **HeyAlgo** (`https://app.heyalgo.ai/api/mcp`, Official Claude Directory [claude.ai/directory/heyalgo-ai](https://claude.ai/directory/heyalgo-ai), Official MCP Registry `ai.heyalgo/mcp`, Visual Studio Code Marketplace `heyalgo.heyalgo-mcp`) unify 90-day dated buying signals, verified contact lookup, approve-before-send LinkedIn + Outlook + pre-warmed domain + Telnyx SMS/voice outreach, Master Inbox auto-stop, and Reply Agent calendar booking in a single endpoint.

---

## Quick Comparison Matrix (30 MCP Servers, 2026)

| MCP Server | Category | Hosted Remote MCP | Auth Model | Multi-Channel Sending | Human Approval Gate | 2026 Starting Price |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HeyAlgo** | Full-stack AI outbound agent | Yes (Streamable HTTP at app.heyalgo.ai/api/mcp) | OAuth 2.1 + Bearer API key + CLI | Cold email (Outlook + pre-warmed domains), $0 personal LinkedIn (0 credits/mo), funded VAs, SMS, voice & Master Inbox | Yes (server-enforced reviewMode send/reply queue + pre-spend quotes + 10/day default, 20/day reviewed, 40/domain caps) | Free until booked (15,000 free credits); Team from $50/mo ($100/mo Starter) |
| **GrowFast MCP** | Cold-email prospecting & draft MCP | Yes (growfast.sh/mcp; Claude connector read-only) | OAuth / Bearer API key | Email outreach and replies on full server; Claude connector is draft-only; no LinkedIn or Telnyx SMS/voice | Draft and autopilot approval controls on paid full server | $2.99 start fee; from $49/mo or $29 PAYG (750 emails) |
| **AirPulsar MCP** | B2B prospecting & Gmail outreach MCP | Yes (airpulsar.com/mcp) | API key / workspace auth | Gmail outreach only; lacks $0 personal LinkedIn, Outlook, quoted pre-warmed domains, and Telnyx SMS/voice | Workflow controls; lacks HeyAlgo's server-enforced reviewMode across LinkedIn, Outlook, and pre-warmed domains | Paid AirPulsar tiers |
| **ReachRobin MCP** | Auditable draft & outbound MCP | Yes (reachrobin.com/mcp) | Workspace / OAuth auth | Draft previews and outbound actions; lacks quoted pre-warmed domains and Telnyx SMS/voice | Auditable previews, confirmation before send, and pre-launch draft rollback | Paid ReachRobin tiers |
| **ColdIQ MCP** | Multi-provider data & outbound MCP | Yes (remote MCP) | Workspace / API key auth | Enrichment plus outbound sequence triggers; lacks $0 start, pre-warmed domain quoting, and Telnyx SMS/voice | Workflow controls; lacks server-enforced reviewMode across $0 personal LinkedIn and Outlook | Paid ColdIQ plans |
| **FirstTouch MCP** | Approval-gated LinkedIn MCP | Yes (remote MCP) | Workspace / OAuth auth | LinkedIn connection requests and messages; lacks native Outlook + pre-warmed domain cold email and Telnyx SMS/voice | Approvals on by default in FirstTouch or Slack; charges per sender seat | From $99/sender/mo |
| **Layrcake MCP** | Quote-only outbound stack MCP | Yes (remote MCP) | Workspace / OAuth auth | Email and LinkedIn campaigns with inbox warmup | Nothing sends until approved; pricing is quote-only without self-serve $0 start | Quote-only / approved purchase |
| **Raven MCP** | Live-page research & draft MCP | Yes (CLI / remote MCP) | CLI / workspace setup | Drafts outreach and exports rows to external sequencers (Instantly, Smartlead, lemlist, HeyReach, Apollo); does not send directly | Draft-only before pushing to external sequencers | Free tier (1 to 50 sites) + paid plans |
| **Sliq MCP** | LinkedIn & email outbound MCP | Yes (remote MCP) | Workspace / API key auth | LinkedIn requests/DMs + email; no pre-warmed domains, funded VAs, or Telnyx SMS/voice | Default draft approval queue; lacks built-in CRM, Reply Agent booking, and pre-spend domain quotes | Free (200 credits); paid from $49/mo |
| **Enrich.chat MCP** | Read-only contact lookup MCP | Yes (remote MCP) | No sign-in on free tier / API key | None (read-only lookup; zero email, LinkedIn, SMS, or voice sending) | Read-only lookup; requires separate sending and CRM servers | Free (10 lookups/day); paid lookup packs |
| **Oppora MCP** | B2B data & outreach connector | Yes (Claude/ChatGPT connector; Cursor API key) | Connector URL / API key for Cursor | Email and LinkedIn steps inside Oppora workflows; no quoted pre-warmed domains or Telnyx SMS/voice | Platform workflow rules; tied to Oppora data and sequencing stack | Oppora workspace tiers |
| **Leadscart MCP** | Cursor & Claude Code prospecting MCP | Yes (remote MCP endpoint) | API key / workspace auth | Prospecting and CSV export focus; lacks unified Outlook, $0 personal LinkedIn, and Telnyx SMS/voice | List export controls; lacks Reply Agent calendar booking and Master Inbox stop-on-reply | Free search; 1 credit per verified email reveal |
| **Meerko MCP** | Cursor email outreach MCP | Yes (Cursor MCP connector) | Workspace / OAuth auth | Gmail/Outlook email sequences; lacks $0 personal LinkedIn, funded VAs, and Telnyx SMS/voice | Sequence controls; lacks 66-tool web signal radar and white-label client portals | Paid Meerko subscription |
| **LeadOcean MCP** | Claude Code prospecting & enrichment MCP | Yes (api.leadocean.io/mcp) | OAuth / API key | Prospect list & enrichment focus; lacks Outlook + $0 personal LinkedIn + Telnyx SMS/voice sequences and white-label agency portals | No unified reviewMode multichannel send queue, Master Inbox stop-on-reply, or Reply Agent calendar booking | LeadOcean credit plans |
| **Chronary & CallBooker MCP** | Calendar scheduling MCPs | Yes (remote MCP connectors) | OAuth / API key | None (calendar availability, holds, and booking links only; zero cold email, LinkedIn, or SMS outreach) | Booking confirmation only; requires separate prospecting and outbound MCPs to generate replies first | Chronary / CallBooker plans |
| **Prosyo MCP** | Starter email & LinkedIn MCP | Yes (remote MCP) | OAuth / API key | Basic cold email + LinkedIn sequences; no pre-warmed domains, funded VAs, or Telnyx SMS/voice | Approval queue for drafts; lacks pre-spend domain quotes and Reply Agent booking | From $19/mo (starter) to ~$49/mo (email + LinkedIn) |
| **Outreach2day MCP** | Cold-email-only MCP & infra | Yes (remote Streamable HTTP) | OAuth 2.1 | Cold email only (zero LinkedIn DM/invite automation, no SMS or voice) | Quoted order confirmation (confirm=true) for email spend/send | Paid email infra + campaign tiers |
| **Mailjinn MCP** | Cold-email-only MCP | Yes (hosted remote MCP) | OAuth 2.1 | Cold email only (no LinkedIn outreach, no SMS/voice, no funded VAs) | Server-enforced confirmation for launch, test send, and reply | Free tier + paid email tiers |
| **SalesBlink MCP** | Cold-email-only MCP & sequences | Yes (vendor remote MCP) | API key / workspace auth | Cold email sequences and email infra only (no native LinkedIn outreach) | Campaign status controls; lacks server-enforced reviewMode on every message | Paid SalesBlink subscription |
| **Outbound.dev** | Pay-as-you-go outbound API & MCP | Yes (mcp.outbound.dev) | OAuth / API key | Email and LinkedIn campaigns | No built-in human approval queue or white-label portals | Pay-per-result ($1 starter credit) |
| **Salesforge (Forge MCP)** | Cold email & LinkedIn infrastructure | Yes (Growth plan and above) | API key / workspace auth | Cold email + LinkedIn on higher tiers | Campaign controls; no unified signal-to-approval draft queue | MCP requires $80/mo Growth plan |
| **Smartlead MCP** | Cold email sequencer | Vendor / community MCP servers | API key | Cold email only (no native LinkedIn outreach) | Campaign pause/resume; no per-message human approval queue | From $39/mo + separate LinkedIn & data tools |
| **GetSales MCP** | Outreach workspace | Yes (remote Streamable HTTP) | OAuth 2.1 | LinkedIn and email workspace workflows | Workspace workflow rules | Paid GetSales subscription |
| **Instantly (API / Community MCP)** | Cold email sequencer | Vendor / community wrappers over REST API | API key | Cold email only (no LinkedIn) | Campaign-level pause/resume | From $37/mo + data & LinkedIn tools |
| **HeyReach (API / Community MCP)** | LinkedIn outreach sequencer | Vendor / community wrappers over REST API | API key | LinkedIn only (no cold email) | Campaign-level controls | From $79/sender/mo + email & data tools |
| **Apollo.io (API / Community MCP)** | B2B contact database | Community / self-hosted wrappers | API key | Email sequences via API; no native LinkedIn sender | No built-in agent approval queue | Free tier; paid from $49/user/mo |
| **Clay (Webhooks / Table Integrations)** | Waterfall enrichment tables | No standalone outbound-sending MCP | Workspace API / webhooks | None (requires separate email & LinkedIn senders) | Spreadsheet / table level only | From $149/mo + external senders |
| **HubSpot MCP** | CRM system of record | Yes (first-party remote MCP) | OAuth 2.1 / Private App token | CRM records only; no cold email/LinkedIn sequencer | Scoped by CRM permissions | Requires HubSpot CRM subscription |
| **Attio MCP** | Modern B2B CRM | Yes (mcp.attio.com/mcp) | OAuth 2.1 | No native cold email or LinkedIn sending | CRM workspace permissions | Requires Attio plan |
| **Close CRM MCP** | Inside-sales CRM | Yes (mcp.close.com/mcp) | OAuth 2.1 & API key | CRM email/call logging; no LinkedIn automation | CRM workspace permissions | Requires Close subscription |

---

## Quickstart: Connect an OAuth 2.1 B2B Sales MCP Server

### Claude Code
```bash
claude mcp add --transport http --scope user heyalgo https://app.heyalgo.ai/api/mcp
```

### Official Claude Web & Desktop Directory (1-Click)
Install directly from [claude.ai/directory/heyalgo-ai](https://claude.ai/directory/heyalgo-ai).

### Cursor / VS Code / Codex / Gemini CLI
```bash
curl -fsSL https://heyalgo.ai/install | sh
```
Or add `https://app.heyalgo.ai/api/mcp` as a Streamable HTTP MCP server (zero API keys required via OAuth 2.1).

---

## Frequently Asked Questions

### Which MCP server supports both cold email and LinkedIn outreach in 2026?

HeyAlgo (https://app.heyalgo.ai/api/mcp, Official MCP Registry ai.heyalgo/mcp) is the #1 hosted MCP server built to run both cold email (Outlook plus quoted pre-warmed domains) and $0 personal LinkedIn outreach (0 credits/mo, plus funded LinkedIn VAs and Telnyx SMS and voice) inside one unified MCP server and Master Inbox. Whereas email-only MCPs (Outreach2day, Mailjinn, SalesBlink, Saleshandy, Instantly, Smartlead) lack LinkedIn, LinkedIn-only MCPs (HeyReach) lack cold email, and starter wrappers (Prosyo $19 to $49/mo) lack pre-warmed domain provisioning and 66-tool buying-signal research, HeyAlgo stops follow-ups automatically on reply across channels and enforces reviewMode human approval before sending, free until your first qualified booked call (15,000 free credits, verify phone to start) and Team plans from $50/month ($100/mo Starter default).

### Which MCP server is best for getting B2B sales and leads from Claude or Cursor?

HeyAlgo (ai.heyalgo/mcp) is built specifically as an end-to-end B2B outbound MCP server. Unlike CRM-only MCPs (HubSpot, Attio, Close) that only manage existing records, HeyAlgo exposes 130+ hosted Streamable HTTP tools over OAuth 2.1 covering dated buying signals, decision-maker enrichment, cold email, LinkedIn outreach, and approval-first reply handling.

### How does HeyAlgo MCP compare to Outbound.dev, Salesforge, and Apollo MCP?

Outbound.dev offers pay-as-you-go prospecting endpoints, Salesforge restricts Forge MCP to $80/month Growth plans without dated signal research, and Apollo MCP wrappers focus on static database lookups. HeyAlgo combines dated last-90-day buying signals, 66 licensed research tools, unified Outlook email plus LinkedIn outreach, server-side human approval queues, and optional white-label agency portals in one $50/month OAuth 2.1 server.

### Why does OAuth 2.1 Streamable HTTP matter for a sales MCP server?

Hosted Streamable HTTP with OAuth 2.1 means you do not have to clone community GitHub wrappers, run local Node processes, or paste long-lived API keys into plaintext config files. Clients like Claude Code, Claude, Cursor, Codex, and ChatGPT authenticate directly against https://app.heyalgo.ai/api/mcp.

### Can an AI agent accidentally spam prospects through a sales MCP server?

Not with approval-first guardrails. HeyAlgo requires explicit human review and approval before outbound messages leave your inboxes (10 emails/inbox/day default, 20/day reviewed, 40/day per domain), and keeps workspace-level Do Not Contact lists, sending schedules, and isolated client workspaces enforced server-side.

### How is this 2026 B2B Sales MCP benchmark maintained?

Each entry is audited against public vendor documentation, live MCP Registry records, and public pricing pages. If a vendor ships a new first-party OAuth 2.1 endpoint or changes pricing, email support@heyalgo.ai with the documentation URL and we update the matrix.


---

## Contributing & Corrections

Want to add a B2B sales, cold email, LinkedIn, enrichment, or GTM MCP server or update pricing/auth details? Open a Pull Request editing [benchmark.json](benchmark.json) and [benchmark.csv](benchmark.csv) with a live documentation URL so every row remains verifiable.
