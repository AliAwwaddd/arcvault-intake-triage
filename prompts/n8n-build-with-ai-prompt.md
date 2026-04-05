# n8n — Build with AI (paste into n8n’s AI builder)

Use the block below as **one message** in n8n’s **Build with AI** flow. Edit only if you add Google Sheets, a different URL, or extra nodes later.

---

Build an end-to-end workflow named **ArcVault intake & triage** for a B2B SaaS support scenario.

**Trigger:** Use a **Webhook** (POST) as the entry point. The body is JSON with: `id` (number), `source` (string: e.g. Email, Web Form, Support Portal), and `raw_message` (string). The workflow must return a JSON response to the caller with the final structured record.

**LLM:** Use **OpenAI** (chat completion / OpenAI node) with credentials. Prefer a small fast model like **gpt-4o-mini**. The model must perform **classification**, **enrichment**, and a **human-readable summary** in as few calls as practical (one structured call is fine).

**Classification (required):** From `raw_message`, output:

- `category` — exactly one of: `Bug Report`, `Feature Request`, `Billing Issue`, `Technical Question`, `Incident/Outage`
- `priority` — one of: `Low`, `Medium`, `High`
- `confidence` — number from 0 to 1 (how sure the model is)

**Enrichment (required):**

- `core_issue_one_sentence` — single sentence
- `identifiers` — array of strings (account URLs, invoice numbers, error codes, etc., empty array if none)
- `urgency_signal` — short string describing urgency inferred from the message

**Routing (required):** After the LLM step, use **Code** or **IF/Switch** nodes (not the LLM) to set `destination_queue` using at least **four** queues: **Engineering**, **Billing**, **Product**, **IT/Security**, plus a **Fallback** queue when classification confidence is low or ambiguous. Map categories to queues in a clear way (e.g. bugs/incidents → Engineering; billing → Billing; features → Product; auth/SSO/security questions → IT/Security) and document the mapping in comments or node notes.

**Escalation (required):** Set boolean `requires_human_escalation` to **true** if ANY of:

- `confidence` is **below 0.70** (70%), OR
- the raw message (case-insensitive) suggests **outage / widespread impact** (e.g. contains words like “outage”, “down for all users”, “multiple users affected”, “dashboard stopped” for everyone), OR
- **billing discrepancy over $500** (e.g. compare stated charge vs contract if both numbers appear in the text; if only one number, use conservative escalation when clearly a large billing dispute).

When `requires_human_escalation` is true, route to a dedicated **Escalation** queue (e.g. `destination_queue` = `Escalation` or a clearly named queue) instead of the normal team queue.

**Structured output:** Merge everything into **one JSON object** per request including: all fields above, plus `human_summary` (2–3 sentences for the receiving team), `source`, `id`, and the final `destination_queue` and `requires_human_escalation`. Return this JSON in the **Respond to Webhook** node.

**Error handling:** If the LLM returns invalid JSON, add a simple path that returns a clear error JSON instead of failing silently.

**Test data:** The workflow should work when POSTing bodies like these (examples):

1. Email / login 403 / arcvault.io/user/jsmith
2. Bulk export feature for audit logs
3. Invoice #8821 charge $1,240 vs contract $980/month
4. SSO with Okta question
5. Dashboard stopped loading, multiple users affected

Do **not** hard-code answers for those five; always compute from the webhook body.

---

## Notes (not part of the n8n paste)

- If the builder hits limits, paste in two parts: first “Trigger + OpenAI structured JSON + Respond to Webhook”, then “Add Code node for routing + escalation rules.”
- After generation, **activate** the workflow and set **OpenAI credentials** manually if the AI didn’t wire them.
- Rename nodes so Loom/screenshots read clearly for submission.
