# Valsoft AI Engineer — Technical Assessment (Take-Home)

**Estimated time:** 3–5 hours · **Due:** within 2 business days (ask recruiting if you need flexibility)

This repo is for the **ArcVault** intake-and-triage exercise: build an **end-to-end agentic workflow** using **free / open-source tools** that processes unstructured inbound customer messages and produces structured, routed outputs.

---

## What you’re building (in one paragraph)

**ArcVault** is a fictional B2B software company. Customers send messy requests (email, web form, support portal): bugs, features, billing, general questions. Your job is to **automate intake → classification → enrichment → routing → structured output**, with **escalation** when confidence is low or certain risk phrases appear—so humans review edge cases.

---

## Sample inputs (your test data)

Use these **five** messages as minimum test cases (you may add more):

| # | Source        | Raw message |
|---|---------------|-------------|
| 1 | Email         | Hi, I tried logging in this morning and keep getting a 403 error. My account is arcvault.io/user/jsmith. This started after your update last Tuesday. |
| 2 | Web form      | We'd love to see a bulk export feature for our audit logs. We're a compliance-heavy org and this would save us hours every month. |
| 3 | Support portal| Invoice #8821 shows a charge of $1,240 but our contract rate is $980/month. Can someone look into this? |
| 4 | Email         | I'm not sure if this is the right place to ask, but is there a way to set up SSO with Okta? We're evaluating switching our auth provider. |
| 5 | Web form      | Your dashboard stopped loading for us around 2pm EST. Checked our end — it's definitely on yours. Multiple users affected. |

---

## Required workflow steps (must all be reflected in the build)

| Step | Name | What to implement |
|------|------|-------------------|
| **1** | **Ingestion** | Accept each raw message; workflow **starts automatically** when a new message arrives (webhook, watched folder, form, etc.). |
| **2** | **Classification** | Use an **LLM** to output at least: **Category** (one of: Bug Report, Feature Request, Billing Issue, Technical Question, Incident/Outage), **Priority** (Low / Medium / High), **Confidence score** (how sure the model is). |
| **3** | **Enrichment** | Extract: **core issue in one sentence**, **identifiers** (account IDs, invoice #s, error codes, etc.), **urgency signal** from the text. |
| **4** | **Routing** | Define **≥ 3 destination queues** (e.g. Engineering, Billing, Product, IT/Security). Map classifications → queue. **Fallback** for low-confidence cases. |
| **5** | **Structured output** | Per message: JSON (or equivalent) with **all fields from steps 2–4** plus a **2–3 sentence human-readable summary** for the receiving team. **Persist** somewhere visible (file, Google Sheet, mock webhook, etc.). |
| **6** | **Human escalation** | If **confidence is below 70%** **or** the message matches **escalation rules** (e.g. words like “outage”, “down for all users”, **billing error over $500**), **flag for human review** and route to a **separate escalation queue** (not the normal destination). |

**Constraints:** **Free / open-source tooling only** for the workflow itself (APIs may be free tier or low cost—document what you use).

---

## Suggested stack (pick what fits; not all required)

| Role | Examples |
|------|----------|
| Orchestration | **n8n** (self-hosted or cloud free tier), Zapier / Make free tier |
| LLM | OpenAI API, Gemini, **Groq**, **Ollama** (local), etc. |
| Storage / output | JSON file, **Google Sheets**, Airtable free tier |
| Downstream mock | **Webhook.site** |
| Email trigger | Gmail, Mailhog |

State **which model** you used and **why** in the architecture write-up.

---

## Deliverables (Section 4 — what to submit)

1. **Working workflow (one of):** Loom-style **screen recording** end-to-end on all five inputs; **OR** shareable **n8n export (JSON)** + **screenshots** per step; **OR** **live demo** in the interview (note this in submission).
2. **Structured output file:** JSON or Google Sheet with **all five** records—fields must include category, priority, confidence, extracted entities, routing destination, escalation flag, human-readable summary.
3. **Prompt documentation:** Every LLM prompt + **one paragraph each** on structure, tradeoffs, and what you’d refine with more time.
4. **Architecture write-up (1–2 pages):** System design (how pieces connect, triggers, state), routing logic (mapping + rationale), escalation rules + rationale, what you’d change at **production scale**, **Phase 2** if you had another week.

**Email subject:** `AI Engineer Assessment — [Your Name]` to your recruiting contact.

---

## How you’ll be evaluated (weights)

| Dimension | Weight |
|-----------|--------|
| Workflow runs end-to-end; five inputs; correct outputs per step | 25% |
| Classification quality + prompt design | 25% |
| System design, routing, edge cases (low confidence, escalation) | 20% |
| Structured output completeness and usability | 15% |
| Documentation and communication (tradeoffs, “why”) | 15% |

They care about **thinking and clarity**—a **clean 4-step** flow with strong reasoning can beat a **fragile 6-step** one.

---

## Recommended build order (checklist)

Use this as your implementation path in n8n.

1. **Choose orchestration + LLM** — n8n + **OpenAI**; confirm you can call the model from a node and parse JSON.
2. **Define the output schema** — single JSON object per message with: category, priority, confidence, enrichment fields, chosen queue, escalation flag, summary (and any source metadata you need).
3. **Implement ingestion trigger** — simplest path first: manual “run once” or webhook with payload; then automate so “new item” drives the flow.
4. **Write classification + enrichment prompts** — ask for **structured JSON** (or strict format) to simplify routing; iterate on the five samples.
5. **Implement routing table** — map (category ± priority ± confidence) → Engineering / Billing / Product / IT-Security (or your labels); **fallback queue** when confidence is low *before* escalation branch if your design separates them (align with spec: escalation may override normal route).
6. **Add escalation rules** — `confidence < 0.70` OR keyword / billing heuristics; route to **escalation queue** and set flag.
7. **Persist outputs** — append JSON lines to a file, or rows to a sheet; export final artifact for submission.
8. **Record demo or export workflow** — capture screenshots / Loom / n8n JSON.
9. **Write prompts doc + architecture** — honest limits, Phase 2, production concerns (cost, latency, reliability).

---

## Tips from the brief

- **Don’t over-engineer**—timebox; submit with “what’s next” notes if needed.
- **Output destination** can be simple (JSON file, sheet, webhook capture)—as long as reviewers can see the records.
- **AI coding assistants are allowed**—be ready to explain **your** decisions and what you had to fix.

---

## Tech stack (this repo)

**Decision:** This project uses **n8n + OpenAI** for the take-home — visual workflow, exportable JSON, and a straightforward screen recording for the brief.

| Layer | Choice | Why |
|--------|--------|-----|
| **Orchestration** | **[n8n](https://n8n.io)** Cloud | Visual workflow, exportable JSON, production webhook (see below). |
| **LLM** | **OpenAI** | Use n8n’s **OpenAI** node (or **HTTP Request** to `https://api.openai.com/v1/chat/completions`). Store the key in **n8n Credentials**; `OPENAI_API_KEY` in `.env` is for reference or scripts. Pick a model in your write-up (e.g. **gpt-4o-mini** for cost/speed balance). |
| **Ingestion** | **Webhook** (or Manual / Schedule feeding `fixtures/sample_messages.json`) | Meets “starts when a message arrives”; webhook is easy to show in a recording. |
| **Output** | **`outputs/` JSON** (and optionally Google Sheet / Webhook.site later) | Simple deliverable; reviewers can open the file. |

**Repo layout**

| Path | Purpose |
|------|---------|
| `docker-compose.yml` | Runs n8n locally on port **5678**. |
| `.env.example` | Copy to `.env` — encryption key + API keys. |
| `fixtures/sample_messages.json` | The five ArcVault test messages as JSON. |
| `workflows/` | Drop **exported n8n workflow JSON** here for version control / submission. |
| `prompts/` | Prompt text + your one-paragraph notes per deliverable. |
| `outputs/` | Final structured records — see **`outputs/arcvault_results.json`**. |
| `docs/ARCHITECTURE.md` | Architecture write-up for the brief. |
| `docs/ASSIGNMENT_COMPLIANCE.md` | Maps the official `.docx` (Sections 3–4) to repo files + pre-submit checklist. |

---

## Production webhook (live)

**Base URL:** `https://eloquentechoo.app.n8n.cloud/webhook/arcvault-intake`

**Method:** `POST` · **Content-Type:** `application/json`  
**Body:** `{ "id": number, "source": string, "raw_message": string }` (see `fixtures/sample_messages.json`).

Example:

```bash
curl -sS -X POST 'https://eloquentechoo.app.n8n.cloud/webhook/arcvault-intake' \
  -H 'Content-Type: application/json' \
  -d '{"id":3,"source":"Support Portal","raw_message":"Invoice #8821 shows a charge of $1,240 but our contract rate is $980/month."}'
```

---

## Submission checklist (finalize)

| Deliverable | Where |
|-------------|--------|
| Structured output (all 5 samples) | **`outputs/arcvault_results.json`** (captured from production) |
| Architecture write-up | **`docs/ARCHITECTURE.md`** (edit if your design differs) |
| Prompt documentation | **`prompts/llm-classify-enrich.md`** — paste real prompts + your paragraphs |
| n8n workflow JSON | Export from Cloud → **`workflows/`** (see **`workflows/README.md`**) |
| Demo | Loom or screenshots of the canvas + 1–2 requests |
| Email | Subject: `AI Engineer Assessment — [Your Name]` |

---

## Local setup

1. **Install** [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine + Compose v2).

2. **Environment**
   ```bash
   cp .env.example .env
   ```
   Set `N8N_ENCRYPTION_KEY` to a long random string (e.g. `openssl rand -hex 32`).  
   Add **`OPENAI_API_KEY`** (used when you paste into n8n credentials or call the API from a script). Get a key from [OpenAI API keys](https://platform.openai.com/api-keys).

3. **Start n8n**
   ```bash
   docker compose up -d
   ```
   Open **http://localhost:5678**, create an owner account on first launch.

4. **Next build steps in n8n** — Create a workflow: trigger → HTTP Request (or OpenAI node) to your LLM → **Code** or **Set** node for routing + escalation rules → **Write Binary File** / Respond to Webhook / Google Sheets for `outputs/`.

---

## Files in this repo

| File | Purpose |
|------|---------|
| `AI_Engineer_Technical_Intermediate-Senior.docx` | Original assignment (source of truth for wording) |
| `README.md` | This summary, production URL, submission checklist |
| `outputs/arcvault_results.json` | Five production responses for the brief |
| `docs/ARCHITECTURE.md` | Architecture / routing / escalation / Phase 2 |
| `prompts/llm-classify-enrich.md` | Paste your real LLM prompts + reflection paragraphs |
| `workflow-exmaple/route-and-escalate-code.js` | Route & Escalate Code node reference |

**Before you submit:** Export the workflow JSON into `workflows/`, paste your actual prompts into `prompts/llm-classify-enrich.md`, record your demo, then email recruiting with attachments or links.

**Official brief alignment:** See **`docs/ASSIGNMENT_COMPLIANCE.md`** for a section-by-section check against `AI_Engineer_Technical_Intermediate-Senior.docx` (Sections 3–4) and a short pre-submit checklist.
