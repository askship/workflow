# askship-workflow

The n8n workflow template that powers [AskShip](https://github.com/askship): turning an end-user request into a drafted change, gated by a PM and a tech lead, before it ships.

Part of the [AskShip](https://github.com/askship) pattern. See the [`askship-widget`](https://github.com/askship/askship-widget) repo for the front-end piece that triggers this workflow.

## What it does

```
Webhook (user request)
   │
   ▼
Guardrail check (LLM)  ── fails ──▶  Auto-reject, notify user
   │ passes
   ▼
Draft generation (LLM)
   │
   ▼
Store request + draft (DB)
   │
   ▼
Notify PM (Slack, approve/reject buttons)
   │
   ├── rejected ──▶ notify user, end
   │
   ▼ approved
Notify tech lead (Slack, approve/reject buttons)
   │
   ├── rejected ──▶ notify user, end
   │
   ▼ approved
Ship (open PR, or write directly to config/data table)
   │
   ▼
Notify original requester — "your request shipped"
```

## Requirements

- An n8n instance (cloud or self-hosted)
- An LLM API key (Anthropic, OpenAI, or your provider of choice)
- Slack workspace with an app configured for interactive messages
- A datastore for tracking requests (Postgres, Supabase, or Airtable all work with the included nodes)
- Optional: GitHub access if your extensible slot is a code change rather than a data entry

## Setup

1. Import `workflow.json` into your n8n instance
2. Set credentials for your LLM provider, Slack app, and datastore
3. Configure the two LLM nodes:
   - **Guardrail node** — edit the prompt in `/prompts/guardrail.md` to reflect what's out of bounds for your product
   - **Draft node** — edit `/prompts/draft.md` to reflect your product's design system / data schema, so drafts actually fit
4. Set your PM's and tech lead's Slack user/channel IDs in the notify nodes
5. Point the incoming webhook URL at your [`askship-widget`](https://github.com/askship/askship-widget) instance (or any custom front end)

## Configuring extensible slots

Each "slot" (e.g. an insert menu, a picklist) is defined by:
- what fields a valid entry needs (name, icon, category, etc.)
- what "duplicate" means for that slot
- who the PM and tech lead are for that slot (can differ per slot)

This config lives in `/config/slots.json` — see `/config/slots.example.json` for the reference floor-plan and job-title examples.

## Status

Early / experimental — built as a reference implementation, not a hosted product. Fork it, adapt the prompts, swap the datastore.

## License

MIT
