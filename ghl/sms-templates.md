# SMS & Email Templates
## mrceesai Sub-Account — Build #5: Review Generation Machine

All message templates for the automated review request sequence. These are pre-loaded into GHL and fired via n8n automation. Customize the tone to match the firm's voice if needed.

---

## Message Sequence Overview

| Message | Type | Send Time | Trigger |
|---------|------|-----------|---------|
| SMS #1 | SMS | ~3 hours after Settled/Won | n8n automation |
| SMS #2 | SMS | 48 hours after SMS #1 (if no review) | n8n automation |
| Email #1 | Email | 24 hours after SMS #2 (if no review) | n8n automation |

---

## SMS #1 — Congratulations + Review Request

**Trigger:** Case marked Settled/Won → Wait 3 hours → Auto-send
**GHL Template Name:** `PI - Review Request #1`
**Character Count:** ~280 characters (fits in 2 SMS segments)

### Template (Copy-Paste Ready)
```
Hi {{contact.first_name}}, this is {{user.first_name}} from {{location.name}}. 

Congratulations on your settlement — it was truly an honor to fight for you! 🎉

If you have 60 seconds, we'd be incredibly grateful if you'd share your experience on Google. It helps other families find trusted representation when they need it most.

👉 {{custom_values.review_link}}

Thank you so much! 🙏
```

### Personalization Variables
| Variable | Pulls From | Example |
|----------|-----------|---------|
| `{{contact.first_name}}` | GHL Contact | "Maria" |
| `{{user.first_name}}` | Assigned staff member | "James" |
| `{{location.name}}` | Sub-account name | "Smith & Associates" |
| `{{custom_values.review_link}}` | GHL Custom Value | "g.page/smithlaw/review" |

### Tone Notes
- Warm and celebratory — this is their big win
- Personal — uses their first name AND the staff member's name
- Low pressure — frame as a favor, not a requirement
- Emoji usage: celebratory 🎉 and grateful 🙏 are appropriate

---

## SMS #2 — 48-Hour Follow-Up

**Trigger:** 48 hours after SMS #1 fires, if no Google review detected
**GHL Template Name:** `PI - Review Follow-Up #2`
**Character Count:** ~200 characters (fits in 1–2 SMS segments)

### Template (Copy-Paste Ready)
```
Hi {{contact.first_name}}, just a quick follow-up from {{location.name}}! 

Your case outcome is something we're so proud of, and a quick Google review from you would help so many other families in similar situations find us.

It only takes 60 seconds: {{custom_values.review_link}}

No pressure at all — we're just grateful to have served you. 😊
```

### Tone Notes
- Softer follow-up — acknowledge they're busy
- Emphasize community impact ("help other families")
- Close with zero-pressure language
- No guilt, just genuine appreciation

---

## Email #1 — Final Ask (72-Hour)

**Trigger:** 24 hours after SMS #2, if still no review
**GHL Template Name:** `PI - Review Email Final Ask`

### Subject Lines (A/B Test Options)
- **Option A:** One Small Favor After Your Big Win 🏆
- **Option B:** We're So Proud of Your Outcome — Can We Ask One Thing?
- **Option C:** {{contact.first_name}}, would you do us a small favor?

### Email Body (HTML-ready)

```html
<p>Hi {{contact.first_name}},</p>

<p>Your settlement was a victory we're incredibly proud to have helped you achieve.</p>

<p>I know life gets busy after a case closes, so I'll keep this brief — would you be willing to leave us a quick Google review? Honest feedback from clients like you is how other injured families find us when they need help most.</p>

<p>It takes under 60 seconds:<br>
<a href="{{custom_values.review_link}}" style="background-color:#1a73e8; color:white; padding:12px 24px; border-radius:4px; text-decoration:none; display:inline-block; margin:16px 0;">⭐ Leave a Google Review</a></p>

<p>No pressure at all — we're simply grateful to have been in your corner.</p>

<p>With gratitude,<br>
{{user.first_name}} {{user.last_name}}<br>
{{location.name}}<br>
{{location.phone}}<br>
{{location.address}}</p>

<p><small>You're receiving this because you recently worked with our firm. 
To opt out of future messages, reply STOP.</small></p>
```

### Plain Text Version (Fallback)
```
Hi {{contact.first_name}},

Your settlement was a victory we're incredibly proud to have helped you achieve.

Would you be willing to leave us a quick Google review? It takes under 60 seconds and helps other injured families find trusted legal help when they need it most.

Leave your review here: {{custom_values.review_link}}

With gratitude,
{{user.first_name}}
{{location.name}}
{{location.phone}}
```

---

## Customization Guide

### Adapting Tone for Different Firm Personalities

**Formal / Professional Firm:**
> "Dear {{contact.first_name}}, on behalf of everyone at {{location.name}}, we extend our congratulations on the successful resolution of your case..."

**Warm / Family-Focused Firm:**
> "Hi {{contact.first_name}}! We are SO thrilled for you and your family — what a journey it's been together! ✨"

**High-Volume / Efficient Firm:**
> "Hi {{contact.first_name}}, great news on your settlement! Quick favor — can you drop us a Google review? It only takes a minute: [link]"

### When to Shorten the Message
If the firm has a very high case volume and wants minimal SMS costs:
- SMS #1 (short): "Hi {{contact.first_name}}, congrats on your settlement from {{location.name}}! Would you mind leaving us a quick Google review? 👉 {{custom_values.review_link}} Thanks!"
- SMS #2 (short): "Hi {{contact.first_name}}, following up on the review request. Even a sentence helps! {{custom_values.review_link}}"

---

## TCPA Compliance Notes

- All recipients are **existing clients** with a prior business relationship
- This qualifies as transactional/relationship messaging under TCPA
- Messages are sent through GHL's **10DLC registered** numbers
- Each message includes implicit opt-out (or explicit in email)
- Do NOT send more than 3 messages total in this sequence
- Do NOT re-send to clients who have opted out in GHL (`Do Not Disturb` tag)
- Recommended send windows: **9 AM – 8 PM** recipient's local time

---

*Part of mrceesai Build #5: Review Generation Machine | PI Law Firm Automation Suite*
