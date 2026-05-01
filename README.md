# 🏆 Build #5: Review Generation Machine
## PI Law Firm Automation Suite | mrceesai Sub-Account

> **Powered by:** GoHighLevel (GHL) + n8n + Google Business API
> **Target:** Mid-size PI Firms (3–15 attorneys) | $500K–$5M Annual Revenue
> **Pricing:** $800 setup + $297/month

---

## 🚨 The Problem

**Settled clients never leave Google reviews.**

PI law firms win cases every week — but those wins quietly disappear without becoming public social proof. Attorneys work hard for settlements, but the firm's Google rating sits stagnant while competitors with inferior results pull ahead on reviews. The result: lost leads, lower trust, and missed referrals.

---

## 💡 The Solution

The **Review Generation Machine** is a fully automated post-settlement review capture system built inside your GHL sub-account and powered by n8n workflows. The moment a case is marked **Settled/Won** in your pipeline, the system springs into action — congratulating your client, sending a warm review request at the optimal time, and following up automatically if no action is taken within 48 hours.

---

## ⚙️ How It Works

```
[GHL Pipeline Trigger]
         │
         ▼
Case Stage = "Settled/Won"
         │
         ▼
[n8n Workflow Fires]
         │
         ├─► Wait 2–4 hours (optimal send window)
         │
         ▼
[SMS #1] Congratulations Message + Google Review Link
         │
         ▼
[48-Hour Timer Check]
         │
         ├─► Review Left? ──► Tag Contact "Review Left" → Close Loop
         │
         └─► No Review?  ──► [SMS #2] Friendly Follow-Up
                                       │
                                       ▼
                              [24-Hour Final Check]
                                       │
                              └─► Still No Review? ──► [Email Final Ask]
         │
         ▼
[GHL Dashboard] Review Conversion Tracking Updated
```

---

## 🔧 Tech Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| CRM & Pipeline | GoHighLevel (GHL) | Trigger source, contact management, dashboard |
| Automation Engine | n8n | Workflow orchestration, timing logic, branching |
| Review Platform | Google Business API | Review link generation, status monitoring |
| Messaging | GHL SMS | Client-facing congratulations & follow-up texts |
| Email Backup | GHL Email | Final follow-up if SMS goes unanswered |
| Tracking | GHL Custom Fields | Review conversion rate dashboard |

---

## 📋 GHL Pipeline Setup (mrceesai Sub-Account)

### Pipeline Stage Trigger
- **Pipeline:** Personal Injury Cases
- **Trigger Stage:** `Settled / Won`
- **Automation Tag Applied:** `review-requested`
- **Custom Field Tracked:** `review_status` (Pending / Left / Declined)

### Contact Tags Used
| Tag | Meaning |
|-----|---------|
| `review-requested` | SMS #1 has been sent |
| `review-follow-up` | 48-hour follow-up triggered |
| `review-left` | Client completed Google review |
| `review-no-response` | No review after full sequence |

---

## 📱 SMS & Email Sequence Scripts

### SMS #1 — Congratulations + Review Request (Sent ~3 hours post-settlement)

> Hi {{contact.first_name}}, this is {{user.first_name}} from {{location.name}}. Congratulations on your settlement — it was truly an honor to fight for you! If you have 60 seconds, we'd be incredibly grateful if you'd share your experience on Google. It helps other families find trusted representation when they need it most. 👉 {{review_link}} Thank you so much! 🙏

### SMS #2 — 48-Hour Follow-Up (If no review detected)

> Hi {{contact.first_name}}, just wanted to follow up — your case outcome is something we're so proud of, and a quick Google review would help so many other families. It only takes 60 seconds: {{review_link}} No pressure at all — we're grateful to have served you. 😊

### Email Final Ask (If SMS sequence ignored after 24 hours)

**Subject:** One Small Favor After Your Big Win 🏆

> Hi {{contact.first_name}}, your settlement was a victory we're proud to have achieved together. Would you be willing to leave us a quick Google review? Honest feedback from clients like you helps other injured families find us when they need help most. Click here (takes under 60 seconds): {{review_link}}

---

## 🔄 n8n Workflow: `review-generation-machine`

### Node Flow

```
GHL Webhook → Filter Stage → Wait 3h → Send SMS #1 → Tag Contact
     → Wait 48h → Check Google API → [Review Found?]
          Yes → Tag review-left → Update GHL Dashboard → END
          No  → Send SMS #2 → Wait 24h → Final Google Check
                    → [Review Found?]
                         Yes → Tag review-left → END
                         No  → Send Email Final Ask → Tag review-no-response → END
```

### Key n8n Nodes

| Node | Type | Description |
|------|------|-------------|
| GHL Webhook Trigger | Webhook | Receives stage change from GHL |
| Filter: Settled/Won | IF | Only processes Settled/Won pipeline changes |
| Wait 3 Hours | Wait | Optimal send delay post-settlement |
| Send SMS #1 | HTTP Request | POST to GHL /conversations/messages |
| Tag: review-requested | HTTP Request | PUT to GHL /contacts/{id}/tags |
| Wait 48 Hours | Wait | 48-hour review window |
| Check Google Reviews | HTTP Request | GET from Google Business API |
| Review Found? | IF | Branches based on review detection |
| Send SMS #2 | HTTP Request | 48-hour follow-up SMS |
| Send Final Email | HTTP Request | POST to GHL /conversations/messages (email) |
| Update review_status | HTTP Request | PUT custom field value in GHL contact |

---

## 📊 GHL Dashboard — Review Conversion Tracking

### Custom Fields to Create in GHL (mrceesai Sub-Account)

| Field Name | Type | Values |
|-----------|------|--------|
| `review_status` | Dropdown | Pending, Left, No Response |
| `review_requested_date` | Date | Auto-set when SMS #1 fires |
| `review_left_date` | Date | Auto-set when review detected |
| `review_sequence_step` | Number | 1, 2, 3 |

### KPIs to Track on GHL Dashboard
- **Review Request Rate:** % of Settled/Won cases triggering sequence
- **SMS #1 Conversion:** % who review after first SMS
- **Follow-Up Conversion:** % who review after SMS #2
- **Overall Review Rate:** Total reviews / total settled cases
- **Avg Time to Review:** Days from settlement to review submission

---

## 🔌 API Credentials Needed

### GHL API (LeadConnector) — mrceesai Sub-Account
```
Base URL: https://services.leadconnectorhq.com
Scopes: contacts.write, conversations/messages.write, locations/customFields.write
Auth: Bearer Token → Sub-Account Settings → API Keys
```

### Google Business Profile API
```
Service: Google My Business API v4
Auth: OAuth 2.0 (Service Account or User OAuth)
Scopes: https://www.googleapis.com/auth/business.manage
Endpoints: 
  GET /v4/accounts/{accountId}/locations/{locationId}/reviews
  GET /v4/accounts/{accountId}/locations/{locationId}
```

---

## 🚀 Deployment Checklist

### GHL Sub-Account Setup (mrceesai)
- [ ] Navigate to mrceesai sub-account in GHL Agency Dashboard
- [ ] Create/verify "Settled / Won" stage in PI Cases pipeline
- [ ] Add custom fields: review_status, review_requested_date, review_left_date, review_sequence_step
- [ ] Create automation trigger: Stage → Settled/Won → Webhook to n8n
- [ ] Build SMS templates in GHL using scripts above
- [ ] Add custom value: review_link = [Google Review URL from GMB]
- [ ] Set up reporting dashboard with review conversion metrics

### Google Business API
- [ ] Create Google Cloud project
- [ ] Enable Google My Business API
- [ ] Generate OAuth 2.0 credentials
- [ ] Copy Google Review shortlink from GMB dashboard
- [ ] Store as GHL custom value: {{review_link}}

### n8n Workflow
- [ ] Import /workflows/review-generation-machine.json
- [ ] Set GHL API key credential
- [ ] Set Google OAuth2 credential
- [ ] Copy webhook URL → paste into GHL automation trigger
- [ ] Test with a dummy contact in Settled/Won stage
- [ ] Activate workflow

### QA Testing
- [ ] Move test contact to Settled/Won → confirm webhook fires
- [ ] Confirm 3-hour wait initiates
- [ ] Confirm SMS #1 delivers
- [ ] Confirm tag `review-requested` applied to contact
- [ ] Confirm 48-hour follow-up fires
- [ ] Confirm Google API review check works
- [ ] Confirm dashboard custom fields update correctly

---

## 💰 Pricing

### Build #5: Review Generation Machine (Standalone)

| Item | Cost |
|------|------|
| ✅ One-Time Setup Fee | **$800** |
| ✅ Monthly Retainer | **$297/month** |

*Includes: GHL pipeline automation, n8n workflow build, SMS templates, Google Business API integration, review dashboard, and 30-day support*

---

## 📦 PI Law Firm Package Pricing

| Package | Builds Included | Setup Fee | Monthly |
|---------|----------------|-----------|---------|
| 🚀 **Starter** | Voice Intake + SMS Bot | **$5,000** | **$1,500/mo** |
| 💎 **Pro** | All 5 Builds (Full Suite) | **$9,000** | **$2,500/mo** |

### Starter Package — $5,000 setup + $1,500/month
- Build #1: AI Voice Intake System
- Build #2: SMS Follow-Up Bot
- GHL sub-account full configuration
- 30-day onboarding support

### Pro Package — $9,000 setup + $2,500/month
- Build #1: AI Voice Intake System
- Build #2: SMS Follow-Up Bot
- Build #3: Case Status Automation
- Build #4: Referral Tracking System
- **Build #5: Review Generation Machine** ← *this build*
- Complete GHL sub-account buildout (mrceesai)
- Full n8n workflow automation suite
- Custom reporting & conversion dashboard
- 60-day onboarding + priority support
- Quarterly strategy sessions

### 🎯 Ideal Client Profile
- **Firm Size:** 3–15 attorneys
- **Annual Revenue:** $500K–$5M
- **Pain Points:** Manual intake, poor follow-up, no review strategy, tracking blind spots
- **Decision Maker:** Managing Partner or Operations Director

---

## 🔐 Compliance & Security

- All SMS sent through GHL's 10DLC-compliant messaging infrastructure
- Client data stored exclusively within GHL CRM — no third-party data leakage
- Google Business API uses minimal-scope OAuth 2.0
- n8n can be self-hosted for full data sovereignty
- TCPA-compliant: all recipients are existing settled clients (prior relationship established)

---

## 📁 Repository Structure

```
mrceesai-review-machine/
├── README.md                           ← This file
├── workflows/
│   └── review-generation-machine.json  ← n8n workflow export (import-ready)
├── ghl/
│   ├── pipeline-setup.md               ← GHL pipeline configuration
│   ├── custom-fields.md                ← Custom field setup
│   ├── sms-templates.md                ← All SMS/email scripts
│   └── dashboard-setup.md              ← Reporting dashboard config
├── google-api/
│   ├── oauth-setup.md                  ← Google OAuth2 setup guide
│   └── review-check-logic.md           ← Review detection documentation
└── docs/
    ├── onboarding-checklist.md          ← Full client onboarding steps
    └── pricing-sheet.md                 ← Complete pricing breakdown
```

---

## 🧩 Full mrceesai PI Law Firm Automation Suite

| # | Build | Description | Standalone Price |
|---|-------|-------------|-----------------|
| 1 | AI Voice Intake System | 24/7 AI phone intake for new PI leads | $1,500 setup + $497/mo |
| 2 | SMS Follow-Up Bot | Automated nurture sequences for leads | $1,200 setup + $397/mo |
| 3 | Case Status Automation | Client case status updates via SMS/email | $1,000 setup + $297/mo |
| 4 | Referral Tracking System | Track & automate referral source attribution | $1,500 setup + $397/mo |
| **5** | **Review Generation Machine** | **Post-settlement review capture automation** | **$800 setup + $297/mo** |

---

*Built for PI Law Firms by mrceesai | Stack: GoHighLevel + n8n + Google Business API*
