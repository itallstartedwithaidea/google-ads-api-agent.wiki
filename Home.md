# Google Ads API Agent — Wiki

An enterprise-grade, AI-powered Google Ads management system with **250+ API actions**, **6 specialized sub-agents**, and **live read/write access** to Google Ads accounts.

**Live at:** [ahmeego.com](https://ahmeego.com)  
**MCP Server:** [google-ads-mcp](https://github.com/itallstartedwithaidea/google-ads-mcp)

---

## Quick Navigation

### Getting Started
- [[Quick Start]] — Install, configure, and run in 5 minutes
- [[Credentials Setup]] — Google Ads API, Cloudinary, SearchAPI, Gemini

### Architecture
- [[Architecture Overview]] — System design, data flow, and components
- [[Buddy Architecture]] — Cloudflare production system (Durable Objects, Agents SDK, D1, R2)
- [[Tool Reference]] — All 47 read queries + 62 write operations

### Tools & Capabilities
- [[Read Tools]] — 47 GAQL queries for pulling Google Ads data
- [[Write Tools]] — 62 mutation operations (campaigns, ads, keywords, budgets, etc.)
- [[AI Tools]] — Web search, keyword research, URL scanning, PageSpeed, creative builder
- [[Sub-Agents]] — 6 specialist agents (Reporting, Research, Optimization, Shopping, Creative, Baymax)

### Deployment
- [[Path A — Anthropic API|Quick Start]] — Programmatic deployment with Python
- [Path B — Agent Platform](https://github.com/itallstartedwithaidea/google-ads-api-agent#path-b-deploy-on-an-agent-platform-manual-ui) — Visual builder deployment
- [[Path C — Cloudflare Production|Buddy Architecture]] — Full-stack Buddy deployment

### Reference
- [[GAQL Query Reference]] — All 47 Google Ads Query Language queries
- [[Mutation Reference]] — All 62 write operations with parameters
- [[Security]] — CORS, rate limiting, encryption, write safety
- [[API Endpoints]] — REST API reference for the FastAPI server
- [[Troubleshooting]] — Common issues and fixes

---

## What's Included

| Component | Count | Description |
|-----------|-------|-------------|
| GAQL Read Queries | 47 | Account, campaign, keyword, search term, audience, device, geo, video, shopping, PMax, placement, conversion data |
| Write Operations | 62 | Campaign CRUD, keyword management, bidding, budgets, extensions, labels, audiences, Merchant Center |
| AI Tools | 12 | Web search, keyword research, URL scan, PageSpeed, creative builder, document storage, task management |
| Sub-Agents | 6 | Reporting, Research, Optimization, Shopping/PMax, Creative, Creative Innovate |
| Google Ads API | v26 | Full REST API coverage via `googleads.googleapis.com` |
| Merchant Center | v2.1 | Product CRUD via Content API |

---

## Comparison: Repo vs MCP vs Buddy

| Capability | This Repo (Python) | MCP Server | Buddy (Production) |
|---|---|---|---|
| Read queries | 47 | 23 | 47 |
| Write operations | 62 | 11 | 62 |
| Sub-agents | 6 | — | 6 |
| Semantic memory | — | — | Vectorize |
| Real-time WebSocket | — | — | Agents SDK |
| Credit billing | — | — | D1 + Stripe |
| Encrypted key storage | — | — | AES-256-GCM |
| Web search/trends | SearchAPI | — | SearchAPI |
| URL scanning | — | — | GA4, GTM, Meta, consent |
| PageSpeed | — | — | Core Web Vitals |
| Keyword Planner | — | Yes | Yes |
| Offline conversions | — | — | GCLID upload |
| Customer Match | — | — | Email/phone lists |
| Merchant Center | — | — | 5 operations |

---

Built by [John Williams](https://itallstartedwithaidea.com) · [ahmeego.com](https://ahmeego.com)

## Use Buddy without any setup

**[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent. No API keys needed.

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.
