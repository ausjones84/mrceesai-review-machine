# GHL Pipeline Setup Guide
## mrceesai Sub-Account — Review Generation Machine (Build #5)

---

## Overview

This document provides step-by-step instructions for configuring the GoHighLevel (GHL) pipeline and automations for the Review Generation Machine inside the **mrceesai sub-account**.

---

## Step 1: Access the mrceesai Sub-Account

1. Log into GHL Agency Dashboard at **app.gohighlevel.com**
2. Click **Switch to Sub-Account** in the top navigation
3. Select **mrceesai** from the sub-account list
4. You are now inside the mrceesai client environment

---

## Step 2: Set Up the Personal Injury Pipeline

### Navigate to Pipelines
1. From mrceesai sub-account dashboard, go to **CRM → Pipelines**
2. Click **+ Create Pipeline** or open an existing PI pipeline

### Pipeline Name
- **Pipeline Name:** `Personal Injury Cases`

### Required Pipeline Stages (in order)
| Stage # | Stage Name | Description |
|---------|-----------|-------------|
| 1 | New Lead | Fresh inquiry, not yet qualified |
| 2 | Intake Scheduled | Consultation appointment set |
| 3 | Retained | Client signed retainer agreement |
| 4 | Investigation | Case under active investigation |
| 5 | Demand Sent | Settlement demand submitted to insurance |
| 6 | Negotiating | Active settlement negotiations |
| **7** | **Settled / Won** | **← REVIEW TRIGGER FIRES HERE** |
| 8 | Case Closed | Post-settlement admin complete |
| 9 | Lost / Closed | Case closed without settlement |

> ⚠️ **Important:** The stage name must be exactly `Settled / Won` (with spaces around the slash) for the n8n filter to match correctly. Adjust the n8n IF node if you use a different name.

---

## Step 3: Create the Automation Trigger

### Navigate to Automations
1. Go to **Automation → Workflows** in the mrceesai sub-account
2. Click **+ Create Workflow**
3. Name it: `Build #5 — Review Machine Trigger`
4. Set workflow to **Draft** first while configuring

### Trigger Configuration
- **Trigger Type:** Pipeline Stage Changed
- **Pipeline:** Personal Injury Cases
- **Stage:** Settled / Won
- **Condition:** Contact moves INTO this stage (not out of)

### Action: Fire Webhook to n8n
1. Add action: **Send Webhook**
2. **URL:** [Your n8n webhook URL — copy from n8n webhook node]
3. **Method:** POST
4. **Content Type:** application/json
5. **Body (JSON):**

```json
{
  "contactId": "{{contact.id}}",
  "firstName": "{{contact.first_name}}",
  "lastName": "{{contact.last_name}}",
  "phone": "{{contact.phone}}",
  "email": "{{contact.email}}",
  "pipelineStage": "Settled/Won",
  "pipelineName": "Personal Injury Cases",
  "assignedUser": "{{assigned_user.full_name}}",
  "firmName": "{{location.name}}",
  "firmPhone": "{{location.phone}}",
  "reviewLink": "{{custom_values.review_link}}",
  "settledDate": "{{contact.date_updated}}"
}
```

6. Save the action
7. **Publish** the workflow (toggle from Draft to Published)

---

## Step 4: Add Required Custom Values

### Navigate to Custom Values
1. Go to **Settings → Custom Values** in mrceesai sub-account
2. Click **+ Add Custom Value**

### Custom Values to Create
| Custom Value Name | Key | Value |
|------------------|-----|-------|
| Google Review Link | `review_link` | [Your Google Review URL from GMB] |
| Firm Google Place ID | `google_place_id` | [From Google My Business] |

### How to Get Your Google Review Link
1. Go to **Google Business Profile Manager** (business.google.com)
2. Select your firm's location
3. Click **Get more reviews** 
4. Copy the short review URL (format: g.page/[yourfirmname]/review)
5. Paste this URL as the value for `review_link`

---

## Step 5: Add Custom Contact Fields

### Navigate to Custom Fields
1. Go to **Settings → Custom Fields** in mrceesai sub-account
2. Select **Contacts** tab
3. Create the following fields:

### Fields to Create
| Field Label | Field Key | Field Type | Options |
|------------|-----------|-----------|---------|
| Review Status | `review_status` | Dropdown | Pending, Left, No Response |
| Review Requested Date | `review_requested_date` | Date | — |
| Review Left Date | `review_left_date` | Date | — |
| Review Sequence Step | `review_sequence_step` | Number | — |

---

## Step 6: Set Up SMS Templates (Optional — for Manual Sending)

### Navigate to Templates
1. Go to **Marketing → Templates** (or Conversations → SMS Templates)
2. Create the following templates for staff reference:

### Template 1: Review Request (Day 1)
**Name:** `PI - Review Request #1`
```
Hi {{contact.first_name}}, this is {{user.first_name}} from {{location.name}}. Congratulations on your settlement — it was truly an honor to fight for you! If you have 60 seconds, we'd love if you'd share your experience on Google: {{custom_values.review_link}} Thank you! 🙏
```

### Template 2: Follow-Up (48h)
**Name:** `PI - Review Follow-Up #2`
```
Hi {{contact.first_name}}, just following up on our request — your quick Google review would help other families find trusted legal help. Just 60 seconds: {{custom_values.review_link}} We appreciate you! 😊
```

---

## Step 7: Verify Pipeline Stage Change Fires Webhook

### Test the Trigger
1. Create a test contact in GHL (use a real phone number you can receive texts on)
2. Add the contact to the Personal Injury Cases pipeline in any stage
3. Move the contact to **Settled / Won** stage
4. Check your n8n execution log — you should see a new execution within 60 seconds
5. The execution should show the contact's data in the webhook payload

### Troubleshooting
- **Webhook not firing:** Check that the automation is Published (not Draft)
- **Wrong stage name:** Ensure the stage name in the GHL automation matches exactly what n8n filters for
- **Missing data fields:** Ensure all custom values are set in GHL settings

---

## Step 8: Set Up the Review Conversion Dashboard

### Navigate to Reporting
1. Go to **Reporting → Dashboard** in mrceesai sub-account
2. Click **+ Add Widget**

### Recommended Dashboard Widgets

**Widget 1: Review Status Overview**
- Type: Pie Chart
- Data: Custom field `review_status` breakdown
- Shows: % Left, % Pending, % No Response

**Widget 2: Monthly Reviews Captured**
- Type: Bar Chart
- Data: Contacts tagged `review-left` per month
- Tracks: Review generation rate over time

**Widget 3: Settled Cases This Month**
- Type: Number
- Data: Contacts in Settled/Won stage (current month)
- Tracks: Total settlement volume

**Widget 4: Review Conversion Rate**
- Type: Number  
- Formula: (review-left contacts / settled contacts) × 100
- Goal: ≥ 30% conversion rate

---

## Verification Checklist

- [ ] mrceesai sub-account accessed
- [ ] Personal Injury Cases pipeline created with all 9 stages
- [ ] Settled/Won stage exists with exact name match
- [ ] Automation workflow created and PUBLISHED
- [ ] Webhook URL from n8n pasted into GHL automation
- [ ] JSON payload configured with all required fields
- [ ] Custom value `review_link` set with actual Google Review URL
- [ ] Custom fields created: review_status, review_requested_date, review_left_date, review_sequence_step
- [ ] Test contact successfully triggered webhook to n8n
- [ ] Dashboard widgets configured for tracking

---

*Part of mrceesai Build #5: Review Generation Machine — PI Law Firm Automation Suite*
