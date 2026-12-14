# 📞 AI Call Analysis: Zadarma → Deepgram → Claude → Zoho CRM

An n8n workflow that turns every recorded sales call into structured CRM data, with no manual work from the manager.

When a call ends, the workflow downloads the recording, transcribes it, has an LLM analyse the conversation, writes the results to the matching lead in Zoho CRM and sends a short summary to the manager in Telegram.

## Problem

Managers make dozens of calls a day and rarely log what was said. The CRM ends up with empty notes, lead quality is a guess, and follow-ups are missed.

## Solution

```mermaid
flowchart LR
    A[Zadarma<br/>call-end webhook] --> B{Answered,<br/>recorded, ≥5 s?}
    B -- yes --> C[Get recording link<br/>signed API request]
    C --> D[Deepgram<br/>transcription + diarization]
    D --> E{Has speech?}
    E -- yes --> F[Find lead by phone<br/>or create new lead]
    F --> G[Claude via OpenRouter<br/>structured JSON analysis]
    G --> H[Zoho CRM<br/>AI fields on the lead]
    G --> I[Zoho CRM<br/>note with transcript]
    G --> J[Telegram<br/>summary for manager]
```

**For every call, the AI returns:**

| Field | Meaning |
|---|---|
| `score` | Lead potential, 0–100 (interest, budget, timing, decision power) |
| `sentiment` | Client mood: positive / neutral / negative |
| `summary` | Who the client is, what they want, what was agreed |
| `next_action` | One concrete next step for the manager |
| `objections` | Client doubts and objections |

## Technical highlights

- **Two webhooks on one path**: the GET webhook answers Zadarma's `zd_echo` URL check, the POST webhook receives call events
- **Zadarma API signing** (HMAC-SHA1 + MD5) is implemented in a Code node with no external libraries
- **Zoho OAuth token caching** in workflow static data: the token is refreshed only when less than 5 minutes remain, which saves API calls
- **Lead matching by phone**: compares the last 9 digits, so `+39…`, `0039…` and local formats all match. If no lead is found, a new one is created
- **Structured output parser** with a JSON schema, so the CRM always gets valid data
- **Fault tolerance**: retries on external APIs, and CRM/Telegram steps use `continueRegularOutput` so one failure does not lose the analysis
- Filters out short, unanswered and silent calls before spending money on transcription and LLM calls

## Tech stack

n8n · Zadarma API · Deepgram (nova-2, Ukrainian, diarization) · Claude Sonnet via OpenRouter · Zoho CRM REST API v8 · Telegram Bot API

## How to use

1. Import `workflow.json` into n8n (**Workflows → Import from File**)
2. Create credentials: Deepgram, OpenRouter, Telegram, and an HTTP Custom Auth for Zoho Self Client (refresh token)
3. Fill `zadarma_key` / `zadarma_secret` in the **Zadarma Config** node (better: move them to credentials)
4. Set the Telegram `chatId` in **Notify Manager In Telegram** and your Zoho API domain (`.eu`, `.com`…) in **Normalize Call**
5. In Zoho CRM, create the custom lead fields: `AI_Lead_Score`, `AI_Summary`, `AI_Next_Action`, `AI_Objections`, `AI_Last_Analysis_Date`
6. In the Zadarma dashboard, set the webhook URL to `https://<your-n8n>/webhook/zadarma-call`

> All API keys, IDs and personal data in this export have been replaced with placeholders (`YOUR_VALUE`, `YOUR_ID`).

---

Built by [Hryhorii Hutkovskyi](https://github.com/hutkovskyi-ai) · AI Automation Specialist
