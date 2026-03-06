# AI Tools

Beyond Google Ads API operations, the agent includes 12 AI-powered tools for research, analysis, and content creation.

## Web Search & Research

### `search_web`
Real-time search via SearchAPI.io with multiple engines:

| Engine | What It Does |
|--------|-------------|
| `google` | Standard Google search results |
| `google_trends` | Google Trends data, related queries, geographic interest |
| `google_ads_transparency` | See what ads competitors are running |
| `google_trends_trending` | Currently trending searches |

**Example prompts:**
- "Search for best practices in responsive search ads"
- "Show me Google Trends for 'AI marketing' in the US"
- "What ads is Nike running right now?"

### `analyze_keywords`
Keyword research using live SERP data:

| Mode | Description |
|------|-------------|
| `expand` | Generate related keywords from seed terms |
| `competitor` | Find keywords competitors rank for |
| `serp_analysis` | Analyze SERP features and competition |

### `scan_url`
Comprehensive URL analysis detecting:

- **Analytics**: GA4, GTM tags
- **Advertising pixels**: Google Ads, Meta Pixel, TikTok, LinkedIn
- **SEO elements**: Title, meta description, H1, canonical, schema markup
- **Consent mode**: CMP detection, consent mode v2
- **Data layer**: GTM dataLayer contents

### `fetch_pagespeed`
Google PageSpeed Insights integration:

- Core Web Vitals (LCP, FID, CLS)
- Performance score (0–100)
- Mobile and desktop strategies
- Specific optimization recommendations

---

## Creative Tools

### `build_creative`
AI-generated ad copy for multiple formats:

| Ad Type | Output |
|---------|--------|
| RSA | 15 headlines (30 chars) + 4 descriptions (90 chars) |
| PMax | Headlines, long headlines, descriptions, business name |
| Display | Headlines, descriptions, long headline, CTA |
| Social | Platform-specific copy (Facebook, Instagram, LinkedIn, TikTok) |

### `review_image`
AI vision analysis of creative assets:
- Ad creative effectiveness assessment
- Brand consistency checking
- Platform compliance verification
- Competitor creative analysis

---

## Planning & Organization

### `propose_action_plan`
Structured action plans with risk assessment:
- Each action includes: description, expected impact, risk level, confidence score
- Actions can reference specific Google Ads mutations

### `create_plan`
Multi-step execution plans with:
- Phases and task dependencies
- Estimated impact per phase
- Dependency tracking

### `manage_tasks`
Visible task list management:
- Create, update, complete tasks
- Status tracking (pending, in_progress, completed)

---

## Data & Export

### `calculate`
Deterministic ad math calculations:

| Calculation | What It Computes |
|-------------|-----------------|
| `budget_projection` | Projected spend/conversions for budget changes |
| `roas_target` | Required CPA/budget for target ROAS |
| `bid_recommendation` | Suggested CPC bids based on goals |
| `cpa_target` | Budget needed for target CPA |
| `conversion_forecast` | Expected conversions from budget/bid changes |
| `impression_share_opportunity` | Additional budget needed for IS targets |

### `verify_output`
Self-verification for:
- RSA character limits (30 headline, 90 description)
- Mathematical accuracy
- Data consistency between claims and actual data

### `export_file`
Export any data as downloadable CSV.

### `save_document` / `load_document`
Persistent storage for:
- Audit reports
- Strategy documents
- Performance analyses
- Creative briefs
- Session notes

---

## Memory (Buddy Only)

### `search_memory`
Semantic search over past conversations:
- Vectorize embeddings index all conversation turns
- Natural language queries across conversation history
- Returns relevant past context for informed recommendations
- Only available in the Cloudflare Buddy deployment
