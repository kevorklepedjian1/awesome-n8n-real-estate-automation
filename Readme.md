# 🏠 awesome-n8n-real-estate-automation

> Plug-and-play n8n workflow suite that auto-qualifies, routes, and nurtures real estate leads — with HubSpot, Gmail, and Telegram. No code. Just import and go.

![Workflow Diagram](n8n-real-estate-automation.png)

---

## ⚡ What It Does

Most real estate agents lose deals because they respond too slow or treat every lead the same. This fixes that.

**3 automated workflows in one JSON file:**

| Workflow | Trigger | What Happens |
|---|---|---|
| 🎯 Lead Intake & Scoring | Webhook (form submit) | Scores lead 0–100, routes to HOT / WARM / COLD path |
| 🔁 Warm Lead Nurture | Every 3 days | Sends rotating educational emails with booking CTA |
| 📊 Weekly Report | Every Monday | Pushes HOT/WARM/COLD breakdown to agent via Telegram |

---

## 🔥 Lead Scoring Logic

| Signal | Points |
|---|---|
| Budget ≥ $500k | +40 |
| Budget ≥ $250k | +25 |
| Pre-approval confirmed | +30 |
| Timeframe: 1–3 months | +20 |
| Phone number provided | +10 |

- **70–100 → HOT** — instant email + CRM + Telegram agent alert
- **40–69 → WARM** — nurture sequence + CRM
- **0–39 → COLD** — resource email only

---

## 🛠 Stack

- **[n8n](https://n8n.io)** — workflow automation
- **HubSpot** — CRM (contacts + lead tracking)
- **Gmail** — transactional emails
- **Telegram Bot** — agent alerts & weekly reports
- **Calendly** — embedded booking links in emails

---

## 🚀 Setup

### 1. Import the workflow
In n8n: `Settings → Import Workflow` → upload `real_estate_automation.json`

### 2. Connect credentials
| Service | Type |
|---|---|
| Gmail | OAuth2 |
| HubSpot | API Key |
| Telegram | Bot Token |

### 3. Set your n8n variable
```
AGENT_TELEGRAM_CHAT_ID = your_telegram_chat_id
```
Get your chat ID by messaging [@userinfobot](https://t.me/userinfobot) on Telegram.

### 4. Update Calendly links
In the email nodes, replace:
```
https://calendly.com/your-agent/15min
```
with your actual Calendly URL.

### 5. Activate all 3 workflows
Toggle each workflow to **Active** in n8n.

---

## 📬 Webhook Payload

Point your website lead form to:
```
POST https://your-n8n-instance.com/webhook/real-estate-lead
```

Expected JSON body:
```json
{
  "name": "Jane Smith",
  "email": "jane@example.com",
  "phone": "+1 555 000 0000",
  "budget": "450000",
  "property_type": "Single Family",
  "timeframe": "1-3 months",
  "preapproval": "yes"
}
```

Response:
```json
{
  "status": "success",
  "lead_id": "LD-1712345678901",
  "tier": "HOT"
}
```

---

## 📁 File Structure

```
awesome-n8n-real-estate-automation/
├── real_estate_automation.json   ← import this into n8n
├── n8n-real-estate-automation.png
└── README.md
```

---

## 🙌 Contributing

PRs welcome. Ideas for next versions:
- [ ] SMS via Twilio for HOT leads
- [ ] Zillow / Realtor.com webhook integration
- [ ] AI property matching with OpenAI
- [ ] Slack notifications alternative

---

## 📄 License

MIT — free to use, modify, and deploy commercially.

---

> Built to help real estate agents stop losing leads to slow follow-up. Star ⭐ if this saved you time.