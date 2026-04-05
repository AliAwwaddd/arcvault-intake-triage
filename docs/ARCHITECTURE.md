# ArcVault intake — architecture (Valsoft take-home)

## System design

**Orchestration:** n8n Cloud (`ArcVault-intake` workflow).

**Flow (linear):**

1. **Webhook (POST)** — Ingestion. Accepts JSON: `id`, `source`, `raw_message` (same shape as `fixtures/sample_messages.json`).
2. **OpenAI (classify & enrich)** — Single structured call with JSON schema: category, priority, confidence, one-line issue, identifiers, urgency, human summary. **Model name (fill in):** _e.g. `gpt-4o-mini`_ — state the exact model configured in n8n (brief §7 asks which model and why).
3. **Code — Route & Escalate** — Deterministic rules (no second LLM): maps category → destination queue; computes `requires_human_escalation` and may override queue to **Escalation**.
4. **Respond to Webhook** — Returns one JSON object per request (HTTP response to the caller).

**State:** Stateless per request. No database; the “persistence” deliverable is the JSON file in `outputs/` produced by calling the production webhook.

**Production URL:** `https://eloquentechoo.app.n8n.cloud/webhook/arcvault-intake`

---

## Routing logic

| Category | Default queue |
|----------|----------------|
| Bug Report, Incident/Outage | Engineering |
| Billing Issue | Billing |
| Feature Request | Product |
| Technical Question | IT/Security if message suggests SSO/auth/security (keywords); else Engineering |
| Unknown / edge | Fallback |

Escalation (below) can replace the default with **Escalation** regardless of category.

---

## Escalation logic

`requires_human_escalation` is **true** if **any** of:

- **Confidence &lt; 0.70**
- **Outage / multi-user** phrases in `raw_message` (case-insensitive), e.g. outage wording, “multiple users affected”, “dashboard stopped”
- **Billing:** category **Billing Issue** and **largest gap between any two dollar amounts** parsed from the text **&gt; $500** (numeric rule; avoids hardcoding sample invoice strings)

When true, `destination_queue` is set to **Escalation**.

**Example:** Sample #5 (dashboard / multiple users) escalates. Sample #3 ($1,240 vs $980) has gap 260 → does **not** meet the &gt;$500 gap rule; stays **Billing** unless other rules fire.

---

## Production scale (what would change)

- **Idempotency & deduplication** — Keys on `(source, external_id)` or message hash.
- **Queues** — Real systems (Jira, Salesforce, ServiceNow) via authenticated APIs, not only JSON.
- **Observability** — Structured logs, metrics (latency, OpenAI errors, escalation rate).
- **Cost** — Cache embeddings for similar tickets; smaller model for triage + larger for edge cases; batch where possible.
- **Reliability** — Retries on OpenAI, DLQ for failed parses, schema validation before routing.
- **Security** — PII redaction in logs, secrets in vault, webhook auth (HMAC or API key).

---

## Phase 2 (another week)

- Second-pass LLM only for **Escalation** or **confidence &lt; 0.7**.
- Human-in-the-loop UI for the escalation queue.
- A/B evaluation of prompts on a labeled set.
- Optional: Google Sheets or warehouse sync for analytics.

---

## Tradeoffs (brief)

- **One LLM call** keeps latency and cost down; misclassification (e.g. SSO question labeled Feature Request) is fixed in Phase 2 with rules or a second model.
- **Code-based routing** is explainable and testable; prompts stay focused on extraction, not business routing.
