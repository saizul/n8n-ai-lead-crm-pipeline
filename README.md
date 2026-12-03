# AI Lead-to-CRM Pipeline — Lead Qualification, Routing & Follow-up Automation with n8n

Four connected n8n workflows turn a raw lead from a form, Facebook Lead Ad or WhatsApp into a qualified, routed CRM record with a personalised follow-up sequence in seconds. AI scores the lead with BANT, rules assign the owner and SLA, and the CRM step catches duplicates.

**▶ Live demo:** https://n8n.saizul.com/form/demo-lead-crm  
**📄 Case study:** https://saizul.com/project/?id=ai-lead-crm-pipeline

> **Note:** This public demo runs on free AI models (Groq gpt-oss and OpenRouter free models), so accuracy is limited. With paid, better models the output is much better.
>
> **নোট:** এই ডেমোতে ফ্রি AI মডেল ব্যবহার করা হয়েছে, তাই নির্ভুলতা সীমিত। পেইড ও উন্নত মডেল ব্যবহার করলে আউটপুট অনেক ভালো হবে।

## The problem

Most small sales teams answer leads hours or days late. Leads from Facebook, the website and WhatsApp land in different inboxes, nobody scores them, the same person is entered twice, and follow-up stops after one message. Speed and consistency decide who wins the deal, and both are easy to automate.

## Architecture

```mermaid
flowchart LR
  S0["Lead in<br/><small>form · FB Lead Ads · WhatsApp</small>"]
  S1["SW1 · Enrich + score<br/><small>AI · BANT 0-100</small>"]
  S2["SW2 · Route + SLA<br/><small>rules · owner · timer</small>"]
  S3["CRM upsert<br/><small>duplicate check</small>"]
  S4["SW3 · Follow-up writer<br/><small>AI · email, WhatsApp, script</small>"]
  S5["Sequence<br/><small>day 0 / 2 / 5 / 10</small>"]
  S6["Alerts<br/><small>hot lead → rep in 5 min</small>"]
  S0 --> S1
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
```

## Workflows (4)

| Workflow | What it does |
|---|---|
| Main · Lead intake (public form) | Validates input, applies an hourly and daily rate limit, calls the three sub-workflows in order and writes the demo CRM with duplicate detection. |
| SW1 · Enrich + qualify | Free LLM infers industry, company size and persona, scores budget, authority, need and timeline, and returns Hot, Warm or Cold with reasons. |
| SW2 · Route + SLA | Plain rules, no AI: team by company size or country, pipeline stage by tier, SLA timer (5 minutes for hot leads) and the next best action. |
| SW3 · Follow-up sequence | Free LLM writes the first email, a WhatsApp opener, a call script and a four-step sequence in English or Bangla. |

## Try the demo

1. Open the demo and submit a fake lead in English or Bangla.
2. Read the score, the reasons and which sales rep gets it.
3. Submit the same email again: the CRM step merges it instead of creating a duplicate.

## What it changes

- Every lead gets a reply plan within seconds instead of hours
- One scoring rule for every channel, so reps stop cherry-picking
- Duplicates merged automatically, so reporting stays clean
- In production: Meta Lead Ads, website forms and WhatsApp in; HubSpot, Zoho, GoHighLevel or Google Sheets as the CRM

## Run it on your own n8n

1. Create two credentials in n8n: **Groq** (free key from console.groq.com) and **OpenRouter** (free key from openrouter.ai). Only free models are used: `openai/gpt-oss-120b`, `openai/gpt-oss-20b`, `whisper-large-v3-turbo` on Groq and `:free` NVIDIA Nemotron models on OpenRouter as the fallback.
2. Import the JSON files from `workflows/` **in this order** (sub-workflows first, main last):
   - `workflows/sub-1-enrich-qualify-bant.json` — CS1 · Lead pipeline · 1 Enrich + qualify (BANT)
   - `workflows/sub-2-route-sla-rules.json` — CS1 · Lead pipeline · 2 Route + SLA (rules)
   - `workflows/sub-3-personalised-follow-up-sequence.json` — CS1 · Lead pipeline · 3 Personalised follow-up sequence
   - `workflows/main-ai-lead-to-crm-pipeline.json` — CASE 1 · AI Lead-to-CRM Pipeline (public demo · main)
3. Open every HTTP Request / AI node and select your Groq or OpenRouter credential (the files contain placeholders, never keys).
4. In the main workflow, point each *Execute Workflow* node to the imported sub-workflow (n8n gives imported workflows new ids).
5. Publish/activate the sub-workflows, then the main workflow, and open the form URL n8n shows on the trigger node.

Every public entry point keeps an hourly and daily rate limit (`$getWorkflowStaticData`) and validates input. All sample data is fake.

## FAQ

**Can this connect to my CRM?**  
Yes. The demo uses a small built-in CRM; the production version writes to HubSpot, Zoho CRM, GoHighLevel, Pipedrive or Google Sheets through their APIs.

**Does the AI decide who gets the lead?**  
No. AI only enriches and scores. Routing and SLA are plain rules you can read and change, so assignments are predictable.

**Can follow-ups go out on WhatsApp?**  
Yes, through the WhatsApp Business Cloud API with approved templates, and the sequence stops as soon as the lead replies.

**Which leads sources are supported?**  
Facebook and Instagram Lead Ads, website forms, landing pages, WhatsApp, email and any tool that can send a webhook.

## Built by

Saizul Amin — AI agent and automation developer, Dhaka, Bangladesh. Want this connected to your real CRM, courier, payment or accounting systems? See https://saizul.com/ai-automation-services/ or get in touch at https://saizul.com/contact/.

More live demos: https://saizul.com/ai-automation-projects/

License: MIT
