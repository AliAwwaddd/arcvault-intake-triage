# Compliance with `AI_Engineer_Technical_Intermediate-Senior.docx`

This matrix maps the **official Valsoft brief** (Sections 3–4) to this repository. Use it before submission to ensure nothing required is missing.

---

## Section 3 — What you must build

### 3.1 Required workflow steps

| Step | Brief requirement | How this project satisfies it |
|------|-------------------|-------------------------------|
| **1 — Ingestion** | Accept each raw message; workflow starts automatically when a new message arrives (webhook, folder, form, etc.). | **Webhook (POST)** with JSON body (`id`, `source`, `raw_message`). Production: `https://eloquentechoo.app.n8n.cloud/webhook/arcvault-intake` |
| **2 — Classification** | LLM assigns **Category** (fixed enum), **Priority** (Low/Medium/High), **Confidence** (certainty). | OpenAI node with structured JSON: `category`, `priority`, `confidence` |
| **3 — Enrichment** | Core issue in one sentence, **identifiers**, **urgency signal**. | Same LLM output: `core_issue_one_sentence`, `identifiers`, `urgency_signal` |
| **4 — Routing** | **≥ 3** destination queues; map classifications → queues; **fallback** for low-confidence. | Code node: Engineering, Billing, Product, IT/Security, **Fallback**, plus **Escalation** for escalation path |
| **5 — Structured output** | JSON with **all fields from steps 2–4** + **2–3 sentence** human summary; persist to file/sheet/mock webhook/etc. | Each response includes all fields + `human_summary`. **Persistence:** `outputs/arcvault_results.json` (all five samples). *Tips in brief also allow JSON file as deliverable.* |
| **6 — Human escalation** | Flag + separate escalation queue if confidence **&lt; 70%** OR escalation criteria (e.g. outage language, **billing error &gt; $500**). | `requires_human_escalation` + `destination_queue: Escalation` when rules fire; billing gap computed from dollar amounts in text |

**Tooling:** Brief requires **free/open-source tooling** for the workflow — **n8n** (incl. cloud free tier per brief §3.2) qualifies; OpenAI API is allowed as LLM (pay-as-you-go / low cost per §7).

---

## Section 4 — What you must deliver

| § | Deliverable | Brief asks for | In this repo |
|---|-------------|----------------|--------------|
| **4.1** | Working workflow (one of) | Loom end-to-end on **all five** inputs; **or** n8n **exported JSON** + **screenshots** each step; **or** live demo (tell them in submission). | **You must add:** exported workflow JSON → `workflows/` · **Loom** or **screenshots** (not stored in repo). See `workflows/README.md`. |
| **4.2** | Structured output file | JSON or Google Sheet; **all five** records; visible: **category, priority, confidence, extracted entities, routing destination, escalation flag, human-readable summary**. | **`outputs/arcvault_results.json`** — maps as: extracted entities → `identifiers` (+ enrichment fields); routing → `destination_queue`; escalation → `requires_human_escalation`; summary → `human_summary`. |
| **4.3** | Prompt documentation | Every **LLM** prompt + **one paragraph** each (why, tradeoffs, what you’d change). | **`prompts/llm-classify-enrich.md`** — **you must paste** your real prompts from n8n and complete the paragraphs. |
| **4.4** | Architecture write-up (1–2 pages) | System design (connections, triggers, state); routing mapping + why; escalation criteria + why; production scale; Phase 2 in a week. | **`docs/ARCHITECTURE.md`** — replace model name with your **exact** OpenAI model from n8n if different from the example. |

**Submission (§6):** Email recruiting · subject **`AI Engineer Assessment — [Your Name]`** · attach or link deliverables (Drive, Notion, GitHub, Loom, etc.).

---

## Optional quality checks (brief §5)

| Dimension | Check |
|-----------|--------|
| Workflow functionality | All five fixtures in `outputs/arcvault_results.json` produced by the live workflow |
| Edge cases | Low confidence & escalation paths documented in `ARCHITECTURE.md` + implemented in `workflow-exmaple/route-and-escalate-code.js` |
| Honesty | Architecture mentions tradeoffs (e.g. SSO sample classification) — align with interview |

---

## Action items before send

- [ ] **4.1** — Export n8n workflow JSON into `workflows/` + Loom **or** screenshots of each step with output  
- [ ] **4.3** — Real prompts pasted into `prompts/llm-classify-enrich.md` with your paragraphs  
- [ ] **4.4** — Confirm `docs/ARCHITECTURE.md` lists your **actual model name**  
- [ ] Regenerate `outputs/arcvault_results.json` if you change prompts or routing (optional)  
- [ ] Email with subject line exactly as in §6  

If anything above is unchecked, the submission is **not yet complete** per the `.docx` brief.
