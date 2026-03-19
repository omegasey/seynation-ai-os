# SEYNATION — API Integration Map

> 24 live API connectors. Every endpoint, setup guide, and cost documented.

---

## SOCIAL & ADVERTISING

### Meta Marketing API
- **Endpoint:** `https://graph.facebook.com/v18.0/`
- **Used by:** Paid Ads Agent, Analytics Agent, Content Strategy Agent
- **What it does:** Create/manage Facebook & Instagram ad campaigns, pull performance data, manage Meta Pixel and Conversions API
- **Setup:** developers.facebook.com → Create App → Marketing API access
- **Cost:** Free API — ad spend billed separately
- **Key permissions:** `ads_management`, `ads_read`, `business_management`

### Instagram Graph API
- **Endpoint:** `https://graph.instagram.com/`
- **Used by:** Lead Hunter Agent, Content Strategy Agent, Analytics Agent
- **What it does:** Post content, read insights, manage comments, research leads (check for website links in bios)
- **Setup:** Same app as Meta Marketing API — add Instagram permissions
- **Cost:** Free
- **Key permissions:** `instagram_basic`, `instagram_manage_insights`

### Meta Ad Library API
- **Endpoint:** `https://graph.facebook.com/ads_archive`
- **Used by:** Competitor Intelligence Agent
- **What it does:** Research competitor ad campaigns — creative, copy, spend signals, targeting
- **Setup:** No app required — use access token from any Meta app
- **Cost:** Free
- **Example call:** `GET /ads_archive?access_token=TOKEN&ad_reached_countries=['TZ','KE']&search_terms=agency`

### Google Ads API
- **Endpoint:** `https://googleads.googleapis.com/`
- **Used by:** Paid Ads Agent
- **What it does:** Create/manage Search and Display campaigns, keyword research, performance reporting
- **Setup:** Google Cloud Console → Enable Google Ads API → OAuth 2.0
- **Cost:** Free API — ad spend billed separately
- **Note:** Requires Google Ads manager account

---

## ANALYTICS & SEO

### Google Analytics 4 API
- **Endpoint:** `https://analyticsdata.googleapis.com/`
- **Used by:** Analytics Agent, Performance Coach Agent
- **What it does:** Pull website traffic, conversions, user behavior, attribution data
- **Setup:** Google Cloud Console → Enable Analytics Data API → Service Account
- **Cost:** Free
- **Key report:** `runReport` with dimensions + metrics

### Google Search Console API
- **Endpoint:** `https://searchconsole.googleapis.com/`
- **Used by:** SEO Agent, Analytics Agent
- **What it does:** Track organic rankings, CTR, impressions, crawl errors, sitemap status
- **Setup:** Google Cloud Console → Enable Search Console API
- **Cost:** Free
- **Key endpoint:** `/webmasters/v3/sites/{siteUrl}/searchAnalytics/query`

### Ahrefs API
- **Endpoint:** `https://ahrefs.com/api/`
- **Used by:** SEO Agent, Prospect Research Agent, Competitor Intelligence Agent
- **What it does:** Keyword research, competitor analysis, backlink data, ranking tracking, content gaps
- **Setup:** ahrefs.com → Account → API → Generate token
- **Cost:** From $99/mo (included in paid Ahrefs plan)
- **Key endpoints:** `/v3/site-explorer/keywords`, `/v3/keywords-explorer/overview`

### Google PageSpeed Insights API
- **Endpoint:** `https://pagespeedonline.googleapis.com/pagespeedinspect/pages:analyzeUrl`
- **Used by:** SEO Agent, Website Strategist Agent
- **What it does:** Core Web Vitals scores, mobile performance, technical recommendations
- **Setup:** Google Cloud Console → Enable PageSpeed Insights API
- **Cost:** Free (quota: 25,000 requests/day)
- **Example:** `GET ?url=https://client-site.com&strategy=mobile&key=API_KEY`

---

## PAYMENTS (EAST AFRICA PRIORITY)

### M-Pesa API (Daraja)
- **Endpoint:** `https://sandbox.safaricom.co.ke/` (sandbox) / `https://api.safaricom.co.ke/` (live)
- **Used by:** Pricing & Proposal Agent, Client Onboarding Agent, AI Chatbot Builder
- **What it does:** Accept mobile money payments, trigger STK push to client phone, check payment status
- **Setup:** developer.safaricom.co.ke → Register → Create App → Get consumer key/secret
- **Cost:** Safaricom developer account required. Transaction fees apply.
- **Key flow:** OAuth → Get access token → Initiate STK Push → Check payment status
- **Note:** Tanzania uses M-Pesa Tanzania API (separate from Kenya Daraja)

### Pesapal API
- **Endpoint:** `https://api.pesapal.com/` (live) / `https://cybqa.pesapal.com/` (sandbox)
- **Used by:** Pricing & Proposal Agent, Client Onboarding Agent
- **What it does:** Multi-currency East African payment gateway — M-Pesa, Airtel Money, cards, bank transfer
- **Setup:** pesapal.com → Register Business → API credentials
- **Cost:** 2.5–3.5% per transaction
- **Supports:** TZS, KES, UGX, USD

### Flutterwave API
- **Endpoint:** `https://api.flutterwave.com/v3/`
- **Used by:** Pricing & Proposal Agent (alternative payment)
- **What it does:** Pan-African payments — mobile money, cards, bank transfers across 34 African countries
- **Setup:** flutterwave.com → Create account → API keys from dashboard
- **Cost:** 1.4% + fixed fee
- **Key endpoint:** `/payments` (standard payment), `/transfers` (payouts)

### Stripe API
- **Endpoint:** `https://api.stripe.com/v1/`
- **Used by:** Pricing & Proposal Agent, Performance Coach Agent
- **What it does:** International card payments, subscription management for retainer clients, automatic invoicing
- **Setup:** stripe.com → Create account → API keys from dashboard
- **Cost:** 2.9% + 30¢ per transaction
- **Note:** Primary for international/diaspora clients; EA clients prefer Pesapal/M-Pesa

---

## COMMUNICATIONS

### WhatsApp Business API
- **Endpoint:** `https://graph.facebook.com/v18.0/{phone-number-id}/messages`
- **Used by:** Outreach Agent, Client Support Agent, Client Onboarding Agent, AI Chatbot Builder
- **What it does:** Send outreach messages, client updates, chatbot flows, payment requests at scale
- **Setup:** developers.facebook.com → WhatsApp Business API → Get phone number ID + access token
- **Cost:** Conversation-based: ~$0.005–$0.02 per 24hr conversation window
- **Templates:** Pre-approved message templates required for outreach (utility/marketing categories)
- **EA note:** Highest penetration channel in Tanzania and Kenya — prioritize over email

### Gmail API
- **Endpoint:** `https://gmail.googleapis.com/gmail/v1/users/{userId}/`
- **Used by:** Outreach Agent, Client Onboarding Agent, Client Support Agent
- **What it does:** Send emails, read replies, log communication history, manage labels
- **Setup:** Google Cloud Console → Enable Gmail API → OAuth 2.0 with email scope
- **Cost:** Free
- **Key endpoints:** `/messages/send`, `/messages/list`, `/messages/{id}`

### Slack API
- **Endpoint:** `https://slack.com/api/`
- **Used by:** Operations Manager Agent
- **What it does:** Internal team notifications — new leads, payment alerts, project updates, daily briefs
- **Setup:** api.slack.com → Create App → Add Bot Token Scopes → Install to workspace
- **Cost:** Free (Slack plan dependent)
- **Key method:** `chat.postMessage` with channel ID

### Calendly API
- **Endpoint:** `https://api.calendly.com/`
- **Used by:** Client Onboarding Agent, AI Chatbot Builder
- **What it does:** Auto-book discovery calls, trigger workflows when meetings are booked, get availability
- **Setup:** calendly.com → Integrations → API & Webhooks → Generate Personal Access Token
- **Cost:** Free / Paid plans from $10/mo
- **Key endpoint:** `/event_types`, `/scheduled_events`, webhooks for booking notifications

---

## CRM & OPERATIONS

### Airtable API
- **Endpoint:** `https://api.airtable.com/v0/{baseId}/{tableId}`
- **Used by:** ALL agents (central logging system)
- **What it does:** Central CRM — lead tracking, project management, client records, payment status, content calendar
- **Setup:** airtable.com → Account → API → Generate personal access token
- **Cost:** Free (up to 5 bases) / Paid from $10/mo
- **Key operations:** Create record, update record, list records with filter formula
- **Base structure:** See `airtable/CRM_SCHEMA.md`

### Notion API
- **Endpoint:** `https://api.notion.com/v1/`
- **Used by:** Web Copywriter, Website Strategist, Operations Manager, Creative Direction
- **What it does:** Knowledge base, SOPs, client folders, project briefs, content drafts, templates
- **Setup:** notion.com → Settings → Integrations → New integration → Get internal integration token
- **Cost:** Free / Paid from $8/mo
- **Key endpoints:** `/pages`, `/databases`, `/blocks`

### PandaDoc API
- **Endpoint:** `https://api.pandadoc.com/public/v1/`
- **Used by:** Pricing & Proposal Agent
- **What it does:** Auto-generate professional proposals from agent output, e-signature, track opens/signs
- **Setup:** pandadoc.com → Settings → API → Generate API key
- **Cost:** Paid — from $19/mo
- **Workflow:** Create document from template → Send to client → Webhook on signature

### Make.com (Integromat)
- **Endpoint:** `https://eu1.make.com/api/v2/`
- **Used by:** Operations Manager Agent (automation backbone)
- **What it does:** Connect all APIs, trigger agent workflows, handle webhooks, scheduled automations
- **Setup:** make.com → Create account → Build scenarios
- **Cost:** From $9/mo (10,000 operations)
- **Key automations:**
  - Airtable new lead → WhatsApp notification
  - PandaDoc signed → Airtable status update + invoice trigger
  - New Calendly booking → Onboarding sequence start
  - Weekly → Operations Manager briefing trigger

---

## AI & INTELLIGENCE

### Anthropic Claude API
- **Endpoint:** `https://api.anthropic.com/v1/messages`
- **Used by:** All agents (core AI brain)
- **What it does:** Content generation, research, proposals, copy, strategic analysis
- **Setup:** console.anthropic.com → API Keys → Create key
- **Cost:** ~$3/MTok input tokens, ~$15/MTok output tokens (claude-sonnet-4-5)
- **Best model:** claude-sonnet-4-6 for balanced speed/quality
- **Example:**
```json
{
  "model": "claude-sonnet-4-6",
  "max_tokens": 2048,
  "system": "[MASTER PROMPT + AGENT PROMPT]",
  "messages": [{"role": "user", "content": "[TASK]"}]
}
```

### OpenAI API
- **Endpoint:** `https://api.openai.com/v1/`
- **Used by:** AI Chatbot Builder (embeddings), Creative Direction Agent (DALL-E mockups)
- **What it does:** Image generation for mockups, text embeddings for semantic search, function calling
- **Setup:** platform.openai.com → API Keys → Create key
- **Cost:** Paid per use — varies by model

### Hunter.io API
- **Endpoint:** `https://api.hunter.io/v2/`
- **Used by:** Lead Hunter Agent, Prospect Research Agent
- **What it does:** Find professional email addresses for outreach targeting
- **Setup:** hunter.io → Create account → API → Get key
- **Cost:** Free tier (25 searches/mo) / Paid from $49/mo
- **Key endpoint:** `/domain-search?domain=company.com&api_key=KEY`

### Google Trends via SerpAPI
- **Endpoint:** `https://serpapi.com/search.json?engine=google_trends`
- **Used by:** Market Intelligence Agent
- **What it does:** Track search trend data in Tanzania, Kenya, Uganda — identify growing service demand
- **Setup:** serpapi.com → Create account → API key
- **Cost:** From $50/mo (100 searches)
- **Example:** `?engine=google_trends&q=website+design&geo=TZ&date=today+3-m`

---

## SETUP PRIORITY ORDER

| Priority | API | Why First |
|----------|-----|-----------|
| 1 | Airtable | Central CRM — everything logs here |
| 2 | WhatsApp Business API | Primary EA communication channel |
| 3 | Gmail API | Email outreach and client comms |
| 4 | Anthropic Claude API | Core AI engine |
| 5 | Pesapal | Accept EA payments immediately |
| 6 | Meta Marketing API | Run ads for SEYNATION and clients |
| 7 | GA4 API | Track everything |
| 8 | Make.com | Automate connections between all above |

---

*Total estimated monthly API cost at full scale: $300–$450/mo*
*This scales proportionally — Tier 1 costs ~$30-50/mo*
