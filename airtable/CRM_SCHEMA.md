# SEYNATION — Airtable CRM Schema

> Build this Airtable base as the central nervous system of SEYNATION's AI OS.
> Every agent reads from and writes to this base.

---

## BASE STRUCTURE — 5 Tables

### TABLE 1: LEADS

| Field | Type | Options / Notes |
|-------|------|-----------------|
| Business Name | Single line text | Primary field |
| Status | Single select | New Lead / Researched / Outreach Sent / Responded / Call Booked / Proposal Sent / Negotiating / Won / Lost / Nurture |
| Contact Name | Single line text | |
| Contact Phone | Phone | WhatsApp-compatible |
| Contact Email | Email | |
| Platform Found | Single select | Instagram / Google Maps / Referral / Inbound / LinkedIn / Cold Email / WhatsApp |
| Digital Weakness | Long text | From Prospect Research Agent |
| Recommended Service | Multiple select | Website / Landing Page / Social Media / Branding / SEO / Paid Ads / App / AI Chatbot |
| Priority | Single select | High / Medium / Low |
| EA Market | Checkbox | Tick if East African client |
| Deal Value (USD) | Currency | Estimated project value |
| Outreach Channel | Single select | Instagram DM / WhatsApp / Email / LinkedIn / Phone |
| Last Contact Date | Date | |
| Next Action | Single line text | |
| Next Action Date | Date | |
| Prospect Brief | Long text | Paste from Prospect Research Agent |
| Notes | Long text | |
| Assigned Agent | Single select | Lead Hunter / Outreach / Proposal / Operations |
| Created Date | Created time | Auto |

### TABLE 2: PROJECTS

| Field | Type | Options / Notes |
|-------|------|-----------------|
| Project Name | Single line text | Primary field |
| Client | Link to CLIENTS | |
| Service | Single select | Website / Landing Page / Social Media / Branding / SEO / Paid Ads / App / AI Chatbot / Full Digital |
| Status | Single select | Planning / Strategy / Design / Development / Review / Revisions / Delivered / Complete / On Hold / Cancelled |
| Stage | Single select | Kickoff / Strategy / Wireframes / Design / Development / Content / Testing / Launch / Post-Launch |
| Start Date | Date | |
| Deadline | Date | |
| Completion % | Number | 0-100 |
| Total Value (USD) | Currency | |
| Deposit Paid | Currency | |
| Balance Due | Formula | {Total Value} - {Deposit Paid} |
| Payment Status | Single select | Unpaid / Deposit Received / Partially Paid / Fully Paid |
| Payment Method | Single select | M-Pesa / Pesapal / Stripe / Bank Transfer / Cash |
| Project Manager | Single line text | |
| Notion Folder URL | URL | Link to client folder |
| Blockers | Long text | Current blockers |
| Notes | Long text | |
| Created Date | Created time | Auto |

### TABLE 3: CLIENTS

| Field | Type | Options / Notes |
|-------|------|-----------------|
| Business Name | Single line text | Primary field |
| Contact Name | Single line text | |
| Email | Email | |
| Phone | Phone | |
| WhatsApp | Phone | Often same as phone |
| Country | Single select | Tanzania / Kenya / Uganda / Rwanda / Other |
| City | Single line text | |
| Industry | Single select | Safari/Tourism / Restaurant/Hospitality / Logistics / NGO/INGO / E-commerce / Tech / Energy / Education / Healthcare / Finance / Other |
| Client Since | Date | |
| Total Revenue (USD) | Currency | |
| Active Projects | Link to PROJECTS | |
| Status | Single select | Active / Inactive / Churned / Prospect |
| NPS Score | Number | 1-10 — satisfaction rating |
| Preferred Channel | Single select | WhatsApp / Email / Phone / In-Person |
| Language Preference | Single select | English / Swahili / Both |
| Notes | Long text | |

### TABLE 4: CONTENT

| Field | Type | Options / Notes |
|-------|------|-----------------|
| Title | Single line text | Primary field |
| Client | Link to CLIENTS | (blank = SEYNATION own content) |
| Platform | Single select | Instagram / Facebook / LinkedIn / TikTok / Twitter/X / Email / Blog / WhatsApp Status |
| Format | Single select | Reel / Carousel / Static Image / Story / Text Post / Video / Blog Article / Email Campaign |
| Status | Single select | Idea / In Progress / Ready for Review / Approved / Scheduled / Published / Archived |
| Due Date | Date | |
| Publish Date | Date | |
| Caption | Long text | Final approved copy |
| Hashtags | Long text | |
| Visual Brief | Long text | From Creative Direction Agent |
| Goal | Single select | Brand Awareness / Lead Generation / Engagement / Education / Sales |
| Boosted | Checkbox | |
| Ad Budget | Currency | If boosted |
| Performance Notes | Long text | Post-publish data |

### TABLE 5: INVOICES

| Field | Type | Options / Notes |
|-------|------|-----------------|
| Invoice # | Single line text | Primary field (auto: SEY-2025-001) |
| Project | Link to PROJECTS | |
| Client | Link to CLIENTS | |
| Amount (USD) | Currency | |
| Amount (TZS) | Currency | For local clients |
| Type | Single select | Deposit / Balance / Full Payment / Retainer |
| Status | Single select | Draft / Sent / Viewed / Overdue / Paid / Cancelled |
| Issue Date | Date | |
| Due Date | Date | |
| Paid Date | Date | |
| Payment Method | Single select | M-Pesa / Pesapal / Stripe / Bank Transfer / Cash |
| PandaDoc ID | Single line text | For tracking |
| Notes | Long text | |

---

## AUTOMATIONS (build in Airtable or Make.com)

| Trigger | Action |
|---------|--------|
| Lead status → "Won" | Create project record + trigger Client Onboarding Agent |
| Invoice status → "Overdue" | Send WhatsApp payment reminder via WhatsApp Business API |
| Project Completion % → 100 | Change status to "Delivered" + trigger Client Support Agent |
| New lead created | Notify via Slack #new-leads |
| Invoice status → "Paid" | Update project payment status + send receipt |
| Project deadline - 3 days | Alert Operations Manager Agent |

---

## VIEWS TO CREATE

**Leads table:**
- `Pipeline View` — grouped by Status, sorted by Priority
- `Today's Actions` — filtered by Next Action Date = today
- `High Priority` — filtered by Priority = High

**Projects table:**
- `Active Projects` — filtered by Status ≠ Complete/Cancelled
- `At Risk` — filtered by Deadline < today + 3 days
- `Payments Due` — filtered by Payment Status ≠ Fully Paid

**Content table:**
- `This Week` — filtered by Due Date = this week
- `SEYNATION Content` — filtered by Client = blank
- `Awaiting Approval` — filtered by Status = Ready for Review

---

*Connect Airtable to all agents via Make.com for automatic logging.*
