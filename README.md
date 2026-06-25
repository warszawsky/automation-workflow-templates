# ⚙️ Automation Workflow Templates (n8n · Make · Zapier)

Ready-to-import automation workflows that connect the tools businesses actually
use — webhooks, Google Sheets, Telegram, email, CRMs and AI. Import, plug in
your credentials, and go live.

![n8n](https://img.shields.io/badge/n8n-importable-EA4B71?logo=n8n&logoColor=white)
![Make](https://img.shields.io/badge/Make.com-blueprint-6D00CC)
![API](https://img.shields.io/badge/API-Integration-blue)
![AI](https://img.shields.io/badge/AI-Claude%20%2F%20GPT-8A2BE2)

---

## 📦 What's inside

### 1. Lead Intake → Google Sheets + Telegram Alert  (`n8n/01-...`)
A webhook receives a lead, validates the email, logs it to Google Sheets, and
instantly notifies the sales team on Telegram.

```mermaid
flowchart LR
    A[Webhook: new lead] --> B[Normalize & validate]
    B --> C{Valid email?}
    C -- yes --> D[Append to Google Sheets]
    D --> E[Telegram alert]
    C -- no --> X[Discard]
```

### 2. Daily RSS → AI Summary → Telegram Digest  (`n8n/02-...`)
Every morning it pulls an RSS feed, takes the top 5 items, asks **Claude** to
write a 5-bullet digest, and posts it to Telegram. (Swap the feed for any source.)

```mermaid
flowchart LR
    A[Schedule: every 24h] --> B[Read RSS feed]
    B --> C[Top 5 items]
    C --> D[Bundle articles]
    D --> E[Summarize with Claude API]
    E --> F[Send Telegram digest]
```

### 3. Contact Form → Auto-Reply + CRM  (`n8n/03-...`)
Validates a form submission (spam + completeness), emails the visitor an instant
auto-reply, and creates a contact in the CRM (HubSpot example, easily swapped).

```mermaid
flowchart LR
    A[Webhook: contact form] --> B[Spam filter]
    B --> C{Legit?}
    C -- yes --> D[Send auto-reply email]
    D --> E[Create CRM contact]
    C -- no --> X[Drop]
```

### 4. Make.com blueprint  (`make/lead-to-sheets-and-email.blueprint.json`)
The same lead-routing idea built as a **Make.com** scenario — demonstrating the
workflow translates across platforms (Make / Zapier / n8n).

---

## 🚀 How to use

### n8n
1. Open n8n → **Workflows → Import from File**
2. Select a JSON from the `n8n/` folder
3. Open each credentialed node (Google Sheets, Telegram, Email) and link your account
4. Replace placeholders: `YOUR_GOOGLE_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`, and env vars (`ANTHROPIC_API_KEY`, `HUBSPOT_TOKEN`)
5. Activate the workflow

### Make.com
**Create scenario → ⋯ menu → Import Blueprint** → choose the file in `make/`, then
re-link connections.

### Test a webhook
```bash
curl -X POST https://YOUR-N8N-HOST/webhook/new-lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","message":"I need a quote","source":"website"}'
```

---

## 🧰 Skills demonstrated
**Automation · Automated Workflow · n8n · Make.com · Zapier · API Integration ·
Telegram · Web/AI integration (Claude / ChatGPT) · Google Sheets · CRM · Email**

> 💡 Every workflow uses generic HTTP/webhook nodes where possible, so the same
> patterns port cleanly to Zapier and Make.com — not just n8n.

## 📄 License
MIT
