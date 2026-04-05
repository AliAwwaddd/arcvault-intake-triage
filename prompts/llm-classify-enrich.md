# LLM prompts — Classify & Enrich (OpenAI node)

## Instructions for your submission

Paste your **exact** system and user text from the n8n **Classify & Enrich** node below (replace the placeholders). Add **one short paragraph per prompt** in your own words: why you structured it that way, tradeoffs, and what you would refine with more time (per the brief).

---

## System prompt

*(Paste from n8n.)*

> _Example outline (replace with yours):_ You are a support triage assistant for ArcVault. Output **only** valid JSON matching the configured schema. Categories must be one of: Bug Report, Feature Request, Billing Issue, Technical Question, Incident/Outage. Priorities: Low, Medium, High. Confidence is 0–1. Extract identifiers (URLs, invoice numbers, error codes). Write a 2–3 sentence human_summary for the team receiving the ticket.

**Why I wrote it this way (template — replace with your paragraph):**

- _[Constraint-first vs role-first; schema alignment; handling ambiguous SSO vs feature requests; etc.]_

---

## User prompt

*(Paste from n8n. Include how you inject `source` and `raw_message` — e.g. `{{ $json.body.source }}` / `{{ $json.body.raw_message }}`.)*

> _Example:_ Source: … Raw message: …

**Why I wrote it this way (template — replace with your paragraph):**

- _[What you put in the user message vs system; few-shot vs zero-shot; length limits.]_

---

## JSON schema (n8n / OpenAI structured output)

If you use a schema in the node, paste it here or refer to `workflow-exmaple` / your export. The schema should require at least: `category`, `priority`, `confidence`, `core_issue_one_sentence`, `identifiers`, `urgency_signal`, `human_summary`.

---

## Notes

- If sample **#4 (SSO/Okta)** sometimes classifies as **Feature Request** instead of **Technical Question**, call that out in the write-up: prompt tweak (emphasize “how-to / integration” vs “product idea”) or post-processing keyword routing for auth vendors.
