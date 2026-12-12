# AI Lead Qualifier (n8n + Gemini)

> Every inbound lead gets scored, logged and answered by AI within seconds, and hot leads ping you right away.

An n8n workflow that turns a simple lead form into an AI sales assistant. When a prospect submits the form, Google Gemini scores the lead from 0 to 100, sorts it into **Hot / Warm / Cold**, explains the score and writes a personal reply email. Every lead is logged to Google Sheets. Hot leads trigger an instant Telegram alert, and reply drafts land in Gmail so you can review them before sending.

Built by **Zefa Studio** as a ready-to-use template.

## Demo video

<a href="demo/demo.mp4"><img src="demo/poster.jpg" width="300" alt="AI Lead Qualifier demo video"></a>

▶️ [Watch the 40-second demo](demo/demo.mp4)

---

## How it works

```mermaid
flowchart LR
    A[Lead form] --> B[Clean data]
    B --> C[Gemini scores lead<br/>+ writes reply]
    C --> D[Google Sheets log]
    C --> E{Tier}
    E -->|Hot 70+| F[Telegram alert] --> G[Gmail reply draft]
    E -->|Warm 40-69| G
    E -->|Cold below 40| H[Gmail nurture draft]
    C -->|AI error| I[Telegram: manual review]
```

1. **Lead form**: name, work email, company, website, request, budget and timeline (built-in n8n form, no website needed).
2. **Clean data**: trims input, creates a lead ID and checks whether the email uses a business domain.
3. **AI scoring**: Gemini applies a fixed rubric and returns structured JSON: score, tier, reasoning, one-line summary, recommended service, next action, email subject and email body.
4. **CRM log**: every lead is appended to a Google Sheet with all AI notes.
5. **Routing**:
   - **Hot**: Telegram alert with the full lead card, plus a Gmail reply draft
   - **Warm**: Gmail reply draft
   - **Cold**: friendly nurture email draft with one useful tip
   - **AI failure**: Telegram alert asking for manual review, so no lead gets lost

## Scoring rubric

| Signal | Points |
|---|---|
| Budget | $20k+ = 30 · $5k–20k = 25 · $1k–5k = 18 · Not sure = 8 · Under $1k = 5 |
| Timeline | ASAP = 25 · 1–3 months = 18 · 3+ months = 8 · Just exploring = 3 |
| Fit with your services | up to 25 (vague or off-topic = 0–8) |
| Signals | business email +8 · company or website given +7 · specific numbers or tools +5 |

**Hot** = 70+, **Warm** = 40–69, **Cold** = below 40. Spam or empty requests score under 10. The prompt also tells the AI to ignore instructions hidden inside the lead's message.

The rubric lives in the system prompt of the `AI Qualify Lead` node, so you can edit it in plain English.

## Example results (test runs)

**Hot lead · score 75 🔥**
A dental group with 4 clinics, about 300 website inquiries a month, budget $5k–20k, timeline ASAP.
- *AI reasoning:* strong budget, urgent timeline and a clear problem that fits automation and AI agents.
- *Next action:* send a short written plan and demo video within 24 hours, and ask about their calendar and HubSpot setup.
- Telegram alert sent, Gmail draft created, row added to the sheet.

**Cold lead · score 21 🧊**
"Just curious what AI can do for my small online shop", budget under $1k, just exploring.
- *AI reasoning:* low budget, exploratory timeline, free email address, no company details.
- Gets a friendly nurture email with one practical tip and an invitation to reply later.

## Google Sheet columns

`Lead ID · Received · Tier · Score · Name · Email · Company · Website · Budget · Timeline · Request · AI Summary · Why this score · Recommended Service · Next Action · Status`

Create a sheet with a tab named **Leads** and these headers in row 1.

## Setup

1. In n8n, go to **Workflows → Import from File** and select [`workflow/ai-lead-qualifier.json`](workflow/ai-lead-qualifier.json).
2. Add your credentials:
   - **Google Gemini API** (free tier works) on the `Gemini` node
   - **Google Sheets** on `Log Lead to CRM Sheet`
   - **Gmail** on both draft nodes
   - **Telegram Bot** on both alert nodes
3. Replace the placeholders:
   - `YOUR_GOOGLE_SHEET_ID` in `Log Lead to CRM Sheet`
   - `YOUR_TELEGRAM_CHAT_ID` in `Hot Lead Alert` and `Manual Review Alert`
4. Edit the company description, services and email signature in `AI Qualify Lead` and `Prepare Lead Record`.
5. Activate the workflow and share the form URL, or embed it on your website.

## Easy swaps

| Default | Swap for |
|---|---|
| Telegram | Slack, Discord, WhatsApp, email |
| Google Sheets | HubSpot, Pipedrive, Airtable, Notion |
| Gmail drafts | Auto-send, Outlook |
| n8n form | Typeform, Webflow, website webhook, Facebook Lead Ads |
| Gemini | OpenAI, Claude, any chat model |

## Tech stack

n8n · Google Gemini · Google Sheets · Gmail · Telegram

---

**Need this set up for your business, or a custom version (CRM sync, calendar booking, follow-up sequences)?**
Contact Zefa Studio on Upwork (Taufiqur Rafi) or visit https://lynk.id/zefa_studio
