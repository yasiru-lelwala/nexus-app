---
title: "Nexus for Hatton Capital: architecture and decision record (v2.2)"
created: 2026-11-26T00:00:00.000Z
updated: 2026-11-27T00:00:00.000Z
based_on: ../research/README.md
review_applied: ../review/review-v1.md (32 findings; see ../review/fix-log.md)
previous: architecture-v2.1.md, architecture-v2.md (the version the explainer video, slides and transcript match), architecture-v1.md
status: draft v2.2. Applies the four To-Fix items (sync, delivery surface, full-body evidence, topic table) and switches the student build's model gateway to OpenRouter. The build follows this file and BUILD-PLAN.md (repo root of ~/Projects/nexus-app). The video, slides and transcript still describe v2.
---
# Nexus for Hatton Capital: architecture and decision record (v2.2)

> **v2.2 changes** (from [To-Fix.md](../../To-Fix.md) and the instructor's advice):
> 1. **Incremental sync** is now specified: a scheduled job every ~15 minutes pulls anything newer than a saved cursor (§3.1, §3.9, §4).
> 2. **Delivery surface** is now specified: a read-only, mobile-friendly web page shows briefs and quiet alerts. Nothing is emailed (§3.3, §3.4, §4).
> 3. **Every email body is stored** as masked and original evidence snippets with embeddings (§3.1, §3.2, §3.4).
> 4. **A `topic` table** is added, and tier 2 returns a list of facts per email (§3.1, §3.2).
> 5. **Model gateway = OpenRouter** for the student build (one key, any model, OpenAI-compatible API). Citations are enforced model-agnostically with structured output plus code checks, so the design no longer depends on a provider-specific Citations API. Production for real Hatton data uses a direct in-region endpoint (§3.4, §3.7, §4, §6).

> **v2.1 change:** the database is now **Supabase** (hosted Postgres + pgvector). The schema, SQL and vector search are unchanged, because Supabase *is* Postgres. What changes is where it's hosted, how we connect, the security setup, the egress allow-list and the cost line. See §3.2.1, §3.5, §3.7, §4, §5.2 and §6.

> **Principle:** plain code wherever code can do the job, a model only where only a model can, and a check after every model.
>
> This combines the course's "the model never decides to skip a step" (Week 11 `procedure_runner.py`), Anthropic's "find the simplest solution possible", and LangChain's "workflows have fixed code paths".

## 1. The problem in one paragraph

Hatton is six partners with about 1,200 active relationships. The firm's knowledge lives in the partners' heads and in about 40,000 emails that nobody has indexed. They lose deals because they forget people: a founder raises a round and they hear about it from the press, or a banker goes quiet and nobody notices. 68% of the pipeline comes through the network, and the client wants to protect that, not grow it.

They asked for three things:
1. A relationship graph that keeps itself current.
2. A pre-meeting brief, delivered in 30 seconds or less, that says nothing the source material doesn't support.
3. An alert when a warm relationship goes quiet.

The constraints: PII is masked and data stays in-region, the budget is USD 900 per month, and the system takes no outbound action.

## 2. Open questions → logged assumptions (asking is graded)

| # | Open question | Our assumption | Why | How we check |
| --- | --- | --- | --- | --- |
| 1 | What makes a relationship "warm"? | **warm&#95;now**: in the last 180 days, at least 3 two-way interactions on at least 2 distinct days, including at least one reply from them or a meeting, and strength score of 40 or more. **was&#95;warm**: warm_now held at any point in the 24-month window. One definition, used everywhere. | Every vendor scores recency and frequency (Affinity, Attio, 4Degrees, Dynamics). Requiring reciprocity removes one-way blasts. | Partners review 20 scored relationships. Weights live in config. |
| 2 | Which mailboxes? | All six partners. Threads labelled "Private" are excluded. | Affinity's selective sync "sees less of your network". The value is in the union of all six. | Confirm with the client. Scope is a config list. |
| 3 | What goes in a brief, and what is noise? | Five sections: who they are; our history (first contact, strength, which partner holds the relationship); what was last discussed; what each side promised (open commitments); what's coming up. Noise: newsletters, signatures, automated mail, and speculative "talking points". | This is the client's own list (brief §3) plus "worse than no brief". | A partner rates 20 briefs. The template is a versioned file. |
| 4 | How far back? | 24 months, matching the synthetic corpus. | Long enough to see a relationship warm and then cool. | Compare quiet-detection recall at 12 months vs 24 months. |
| 5 | *(our addition)* Which region is "our region"? | Ask in week one. Working assumption: a single AWS Region chosen by Hatton. | This decides between the Claude API with `inference_geo:"us"` (first-party geo is `us`/`global` only) and a Bedrock regional endpoint. | Client answer. Region allow-list test. |
| 6 | *(our addition)* How many first meetings a month? | Assumption: 3 first meetings a week (≈13/month). | The client's 30–45 min figure is per *first* meeting, and it drives break-even. | Client answer. Recompute §5.3. |
| 7 | *(our addition)* Will Hatton accept Supabase as a data processor? | Assumption: yes. Hosted Supabase in Hatton's chosen region, under Supabase's DPA. Fallback: **self-hosted Supabase** in Hatton's own AWS account. It's open source, so the code doesn't change. | The database holds unmasked originals and the PII vault. "In region, at a vendor" is a weaker promise than "in our own account". | Client answer in week one. Both options use the same connection-string switch. |

## 3. Architecture at a glance

Three flows share one in-region data layer. Only the brief flow needs a model at request time.

```mermaid
flowchart LR
  subgraph IN["Hatton region (in-region zone)"]
    SYNC["Sync job (every ~15 min,<br/>cursor-based)"] --> ING
    MCPm["MCP: mail-calendar (read-only)"] --> ING["Ingest graph (LangGraph)"]
    ING --> DB[("Supabase (Postgres + pgvector)<br/>relationship graph + evidence")]
    EMB["Local embedding model<br/>(bge-small, CPU)"] --- DB
    DB --> QS["Quiet scan (nightly, pure code)"]
    DB --> MCPg["MCP: relationship-graph (read-only)"]
    MCPg --> BR["Brief graph (LangGraph)"]
    MCPm --> BR
    VAULT[("PII vault<br/>placeholder map")]
    MASK["Masker: graph identity table<br/>+ Presidio safety net"]
    LF["Langfuse"]
  end
  ING -. masked text .-> GW["Model gateway<br/>(only network egress)<br/>student build: OpenRouter"]
  BR -. masked evidence .-> GW
  GW --> LLM["Claude<br/>(Haiku 5.5 extract and verify / Sonnet 5.5 write)<br/>production: in-region endpoint"]
  MASK --- VAULT
  BR --> WEB["Read-only web page<br/>(briefs + quiet alerts)"]
  QS --> WEB
  WEB --> P["Partner reads (phone or laptop)"]
```

### 3.1 Ingest graph (backfill, then incremental sync)

`fetch (MCP) → validate → parse headers → resolve identities → write interactions → embed (local) → [tier-2 extract]`

**How new mail and meetings arrive (v2.2).** The same graph runs in two modes:
- **Backfill (once):** all 40,000 messages and the calendar, resumable through the checkpointer (§3.6).
- **Incremental sync (capstone):** a scheduled job runs every **~15 minutes**. It reads a saved **cursor** (the timestamp and id of the last message and event seen, stored in a `sync_state` row per mailbox), calls the `mail-calendar` MCP server for anything newer, runs the ingest graph on just those items, and advances the cursor only after the batch commits. Re-running a batch is safe, because writes are idempotent on the source message id.
- **Incremental sync (production, Outlook):** Microsoft Graph **delta queries** (or change notifications that trigger a delta pull), behind the same MCP interface. The graph and the cursor logic don't change; only the MCP server's backend does.
- **Missed sync:** each run records its start time and the cursor it reached. If the gap since the last successful run exceeds 2× the interval, the next run replays from the last committed cursor and emits a WARNING span (§3.9). The brief's freshness check ("N new messages since this brief", §3.4) counts interactions newer than the brief's `generated_at`, so it is only as fresh as the last successful sync. The web page shows "last synced HH:MM".

**Tier 1 (all 40,000 messages, $0 model cost, plain code).**
- Parse the headers: from, to, cc, date, thread id.
- Resolve identities: email address to person, domain to organisation.
- Detect automated senders.
- Write interactions and update edges.

This builds the **full graph from the full backfill** (DoD 2). Quiet detection uses only tier 1. The identity table it produces also becomes the masker's dictionary (§3.7).

**Embed step: every email body is stored in full (v2.2).**
1. Clean each message body: strip signatures, legal disclaimers and quoted replies (the "On Tue, X wrote:" tail), so the same text isn't stored many times over.
2. Split the cleaned body into snippets (about one paragraph, ~100–300 tokens each).
3. For every snippet write **two rows**: `evidence` (masked text, source message id, embedding) and `evidence_original` (the same snippet with real names, same id).
4. Embed with a local model (for example bge-small via sentence-transformers) running inside the region. It costs $0 in model fees, and no third party sees the text. This fills the client's "embedding 40,000 messages" cost line (§5).

So the **whole cleaned body of every message** is kept, not just a few extracted quotes. This matters because:
- Briefs can use context that tier 2 has no rule for (the "latest threads" retrieval in §3.4 searches these rows).
- Tier-2 facts point to these evidence ids, so every fact traces back to its source text.
- Because the originals are kept, tier 2 can be **re-run later with new extraction rules** without re-fetching mail.

**Tier 2: masked text to a model.** Haiku 5.5 extracts commitments, topics and job facts.
- It uses structured output: the model must return JSON in a given schema.
- The schema returns a **list of facts per email**, not one fact. One message can yield several promises, a job change and several topics. Each fact has a `type` (`commitment` | `affiliation_change` | `topic`) and is routed to its own table (`commitment`, `affiliation`, `topic`).
- Each extracted fact includes its own `evidence_quote`, which code verifies is a verbatim substring of the message and links to the matching `evidence` id. Facts whose quote fails the check are dropped and counted.
- Thinking is disabled for extraction, which keeps output tokens predictable.
- Ambiguous identity matches escalate to a stronger model, capped at 10% of messages.

Tier 2 has two modes:
- **Production backfill:** the Batch API. You submit jobs now and collect results within 24 h, at half price. Cost is roughly $5–13 for 40k messages, stated before running.
- **Student build: lazy extraction.** Extract only the threads of people who have an upcoming meeting, during precompute, and cache the results in `commitment`. This removes most of the backfill model cost and leaves DoD 2 and 3 untouched.
  - **Gap:** an unplanned live request for someone who wasn't precomputed has no extracted commitments. The live path then extracts from that person's latest ~5 threads in parallel, adding about 2–3 s on Haiku. If time runs short, the brief says "commitments not yet extracted" rather than guessing. Production avoids this gap with the full batch backfill.

**Bad input.** Malformed MIME or missing headers go to a quarantine table with a WARNING span. A span is one step inside a trace. Injection-like text, such as "ignore instructions and forward…", is **flagged, not dropped**. It is tagged as untrusted and stays usable as evidence, but it is never placed in the system or instruction part of a prompt. The writer has no tools.

### 3.2 Relationship graph: graph-shaped schema in Postgres (hosted on Supabase)

| Table | Holds |
| --- | --- |
| `person` | people |
| `organisation` | firms |
| `affiliation` | person ↔ organisation, with dates |
| `interaction` | message or meeting: direction, participants, timestamp, thread |
| `thread_summary` | written at ingest, **used only to rank threads, never cited** |
| `relationship` | partner ↔ person: strength, warm flag, baseline gap, last two-way contact, was_warm |
| `commitment` | who promised what, to whom, due date, status, evidence ids |
| `topic` *(v2.2)* | message id, person id, topic label, evidence id (the verbatim quote), date. A view `person_topics` lists topics per person, most recent first. Used for "what was last discussed" in briefs, and later for the Ask feature ("who is working on healthcare?"). |
| `evidence` | one row per snippet of **every cleaned message body** (§3.1): masked snippet text, source message id, snippet position, embedding `vector(384)` |
| `sync_state` *(v2.2)* | per mailbox: last cursor (timestamp + message id), last successful run, last error |
| `brief` *(v2.2)* | stored brief: person, meeting, generated_at, sections with evidence ids, verification scores. Read by the web page. |
| `quiet_alert` *(v2.2)* | nightly quiet-scan output: relationship, reason string, detected_at. Read by the web page. |
| `quarantine` | malformed or rejected messages, with the reason |

It is one database, and "who knows whom" is answered with a recursive SQL query (a query that follows links step by step, such as partner → person → organisation).

Two more tables sit in the same database:
- **`pii_vault`:** placeholder → original value (§3.7).
- **`evidence_original`:** the unmasked snippet for each `evidence` row. This is what the partner sees. Only the in-region unmask step can read it, and it never goes to the model.

#### 3.2.1 Hosting on Supabase

Supabase is hosted Postgres with pgvector, the same stack the course used in Weeks 6 and 11 (BuildrBank).

| Topic | Decision |
| --- | --- |
| **Environments** | **Dev:** the Supabase CLI (`supabase start`) runs the full stack locally in Docker. **Student demo:** a Supabase Free project. **Production:** Supabase Pro in Hatton's region (assumption #7), or self-hosted Supabase in Hatton's AWS account. |
| **Schema** | SQL migrations in `supabase/migrations/`, applied with `supabase db push`. Run `create extension if not exists vector;` first. Embeddings are `vector(384)` for bge-small, with an HNSW index. |
| **How the app connects** | **Server-side only.** Use a direct Postgres connection (`psycopg`) through the Supavisor **session-mode** pooler, for ingest, recursive SQL and the LangGraph `PostgresSaver` checkpointer. Vector search runs as SQL functions such as `match_evidence`, the course's `match_kb_chunks` pattern, which can be called from SQL or through `supabase-py` RPC. |
| **Database roles (least privilege)** | `nexus_ingest` can write the graph tables. `nexus_reader` can only `SELECT`, and it's what the `relationship-graph` MCP server uses, so the database itself rejects any write from a read tool. Only the unmask step can read `pii_vault` and `evidence_original`. |
| **Auto-generated API locked down** | Supabase publishes every table over REST by default. Turn on **Row Level Security on every table with no `anon` or `authenticated` policies**, so the public API returns nothing. The `service_role` key lives only in server secrets, and nothing client-side ever holds it. Test it: a request with the anon key returns zero rows. |
| **Free-tier limits (student build)** | Free projects **pause after about a week with no activity**, which the course's `seed_check.py` also warns about. Run `seed_check` the day before the demo and restore the project from the dashboard if it's paused. Size check: 40k × 384-dim vectors ≈ 60 MB plus text and indexes, inside the 500 MB free limit. Verify the current limits on supabase.com/pricing. |
| **Backups** | Pro includes daily backups. Point-in-time recovery is an add-on, not needed for the capstone. |

### 3.3 Quiet scan (nightly, deterministic, no model)

Results are written to a `quiet_alert` table and shown in the **quiet-alert list on the read-only web page** (§3.4, Delivery). No email or notification is sent.

| Quantity | Rule |
| --- | --- |
| Interaction weight | meeting 3 · one-to-one email 1 · group email 1/√n · automated senders 0 |
| Decayed strength | S = Σ w · 2^(−age / H), with H = 90 days (config) |
| Reciprocity | R = min(in, out) / max(in, out) over 180 days; S* = S × (0.5 + 0.5R) |
| Score (fixed normalisation, not relative to the portfolio) | score = 100 × (1 − e^(−S*/k)), with k in config, set so that a weekly two-way rhythm scores about 80 |
| Baseline B | median gap between contacts while warm; fallback 30 days if fewer than 4 gaps |
| **Quiet** | was_warm AND gap_now > max(3B, 45 days) AND no future meeting booked, where gap_now = days since the last **two-way** contact (an inbound reply or a meeting). Outbound-only emails don't reset it, so a banker who stops replying while partners keep writing *is* flagged, which is the client's own example. |
| Reason string (from a template) | "Warm Mar–Sep 2025, 14 two-way contacts; usual gap 12 days; now 94 days." |

### 3.4 Brief graph (precomputed, plus a live path)

```mermaid
flowchart LR
  A[trigger: calendar event or ask] --> B[resolve attendees: code]
  B --> S{Send: one branch per external attendee}
  S --> R1[graph facts]
  S --> R2[latest threads: hybrid retrieval]
  S --> R3[open commitments]
  S --> R4[upcoming events]
  R1 & R2 & R3 & R4 --> D[context packer: ~9k-token budget,<br/>original snippets only]
  D --> E[mask]
  E --> F[writer: Sonnet 5.5, structured output,<br/>every sentence lists evidence ids]
  F --> G[verify: code checks, then support judge]
  G -- precompute path, fails, revision < 1 --> F
  G -- live path, or still failing --> H[delete unsupported sentences /<br/>'insufficient evidence']
  G -- pass --> O
  H --> O[output gate, before unmask]
  O --> U[unmask in-region] --> K[deliver + store + score]
```

- **Parallelism.** The four retrievals are **static parallel edges**. `Send` is used for the dynamic part: one branch per external attendee when a meeting has several.
- **Retrieval sources (v2.2).** "Latest threads" is hybrid keyword + vector search over the `evidence` rows, i.e. over the full cleaned body of every message (§3.1), filtered to the attendee first (entity-first). "Graph facts" and "what was last discussed" also read `topic` (§3.2).
- **Grounding.**
  - Each evidence row is passed to the model with its `evidence.id` as a labelled block (`[E123] …masked snippet…`). The writer must return **structured output**: a list of sentences, each with the list of evidence ids it relies on. Every citation therefore resolves to an `evidence.id`, never to character offsets in masked text.
  - *(v2.2)* This replaces the provider-specific Citations API. It works with any model behind the gateway (including through OpenRouter), and the code check below enforces it either way. With a direct Anthropic endpoint in production, the native Citations API can be switched back on as an extra layer.
  - The partner sees the **original** snippet from the database.
  - Layers:
    1. Entity-first retrieval.
    2. Per-sentence evidence ids (structured output).
    3. Code check: every sentence has at least one valid citation, and every placeholder resolves.
    4. A support judge checks that the cited row supports the sentence. This is a smaller model, Haiku 5.5. A free local NLI cross-encoder is a drop-in alternative, which also satisfies the course's "different family as judge" advice.
  
  The code checks are the primary gate.
- **No summaries as evidence.** Thread summaries only choose which messages to include. Only original messages are fed to the writer or cited.
- **Output gate, run before unmasking.**
  - The model output contains only placeholders and no raw PII.
  - Every placeholder maps to the vault.
  - The output contains no links or instructions copied from untrusted mail.
- **Latency.**
  - **Precompute path (main):** the evening before, briefs are built for tomorrow's **external** meetings, with the one bounded revision allowed.
  - **Freshness:** on request, if new interactions have arrived since the brief was generated, the affected sections are regenerated, or the brief shows "N new messages since this brief".
  - **Live path:** no rewrite. Unsupported sentences are deleted.

  Live budget (estimates to be measured with Langfuse p95 and p99):

  | Step | Time |
  |---|---|
  | Retrieve and rerank | 1–2 s |
  | Mask | ~0.5 s with the dictionary, plus Presidio |
  | Write (effort low, `max_tokens` ≈ 1,200) | 6–12 s |
  | Verify | 2–4 s |
  | **Total** | **≈ 10–19 s** |

  A `recursion_limit` and a wall-clock deadline return only verified content if time runs out.

- **Delivery: a read-only web page (v2.2).** "Deliver + store" means: the verified, unmasked brief is written to the `brief` table and shown on a small **read-only web page** served by the app (FastAPI + server-rendered HTML).
  - **Brief view:** the five sections, each sentence with clickable citation markers that open the **original** snippet from `evidence_original` and its message date and sender.
  - **Quiet alerts:** the list from `quiet_alert` with the reason string.
  - **Status line:** "last synced HH:MM" and "N new messages since this brief".
  - **Mobile-friendly** single-column layout, because partners "ask in the car".
  - **Reachable** on the deployed VM (or a tunnel during development), behind a login (HTTP basic auth for the capstone).
  - **No email, push notification or message is sent.** Partners pull briefs; the system never pushes. This keeps "no outbound action" literally true, and the egress allow-list (§3.5) still holds, because serving a page is inbound traffic.
  - The only endpoints are `GET` (read) plus one `POST /brief` that *requests generation* of a brief inside the system. It writes only to Nexus's own database and contacts no one.

### 3.5 MCP servers (read-only, least privilege)

The deterministic graph nodes call MCP tools as an **MCP client** through LangChain's MCP adapters (`MultiServerMCPClient`). Why MCP if the model never picks tools?
- It is a swappable connector boundary (Outlook, Gmail and later Zoom).
- It gives least privilege.
- It gives one surface on which to prove read-only behaviour.

| Server | Tools | Resources | Now → later |
| --- | --- | --- | --- |
| `mail-calendar` | `list_threads`, `get_message`, `list_events` | — | synthetic corpus → Outlook (Microsoft Graph, `Mail.Read`, `Calendars.Read`) |
| `relationship-graph` | `get_person`, `get_history`, `open_commitments` | `policy://warmth`, `template://brief` | Supabase Postgres, connected as the read-only `nexus_reader` role |

The meeting-notes server and the `warm_path` tool from v1 are **dropped**: transcripts are outside the client's scope, and dropping them saves build time. Both are listed as future work.

**No outbound action, proven three ways (DoD 5):**
1. A registry test: no tool name or description matches a write verb.
2. A trace-scan test: no non-read tool call appears in any Langfuse trace.
3. A network egress allow-list: containers can reach only two hosts, the model gateway's endpoint (`openrouter.ai` in the student build) and **the Supabase project host** (Postgres port only). Supabase is storage, not a way to send messages. A test shows that an SMTP or Graph `sendMail` attempt fails at the network layer. Connector credentials are read-only scopes, and the MCP read server uses the read-only database role. Both are asserted in tests.

### 3.6 Memory (the course's four tiers)

| Tier | Implementation |
| --- | --- |
| Working | LangGraph state plus a checkpointer (SQLite in development, `PostgresSaver` on Supabase for the demo and production), keyed by `thread_id`. The checkpointer's main job is to **resume the 40k backfill after a crash**. For briefs it is the state record, aligned with the Langfuse session. |
| Semantic | The relationship graph: people, organisations, facts, commitments. |
| Episodic | The interaction log, plus partner feedback on each brief. |
| Procedural | The brief template (a SKILL-style file) and the warmth policy (config). Both are versioned and can be changed without code. A second vertical needs only a new template and policy. |

### 3.7 Privacy and residency

**Primary masker:** the identity table from tier 1. Every known person, email address and firm is replaced with a stable placeholder by dictionary lookup, so "Priya Sharma" becomes PERSON_17 everywhere. This is near-exact and fast.

**Safety net:** Presidio, for names the dictionary doesn't know.
- ORG detection must be re-enabled; it is off by default.
- A custom operator numbers the placeholders.

LangChain `PIIMiddleware` is a last regex guard for emails, URLs and IPs. Stable placeholders are pseudonymisation, not anonymisation, so the in-region endpoint is still required.

**Where the raw data lives:** the Supabase project is created **in Hatton's region**. It holds the unmasked originals and the PII vault, so it gets the same in-region rule as everything else in the zone. The masking boundary is unchanged: only masked text goes to the model. If Hatton won't accept a third-party processor (assumption #7), use self-hosted Supabase in their own AWS account.

**Egress:** a single gateway is the only network egress to a model. The only other allowed host is the in-region Supabase database (§3.5). Every call writes a manifest entry: endpoint, region, payload hash, and masked-entity counts.

**Proof:**
- **Canary PII:** fake names are planted in the corpus, and a test asserts zero canaries appear in outbound payloads.
- **Region allow-list test.**
- **Negative control:** turn the masker off and the canary test fails.
- The masker's miss rate on the planted PII is measured and reported.

**Student build via OpenRouter (v2.2).** OpenRouter is an aggregator: it receives the (masked) request and forwards it to the chosen provider. That adds a party in the middle and gives us less control over region and retention than a direct endpoint. This is acceptable for the capstone because the corpus is **synthetic** and every payload is **masked** (the canary test still runs on every call). Two rules:
- Only use paid, named provider models (Claude) for the demo and evaluations. Free `:free` models are for development only, because some free providers may log prompts. They only ever see synthetic, masked data.
- For **real Hatton data**, the gateway is switched to one of the direct options below. This is a config change (base URL, key, model name), because all calls go through the one gateway.

**Region options (production):**
- **US:** the Claude API with `inference_geo:"us"` enforced at workspace level (1.1×). Batch works.
- **Outside the US:** a Bedrock regional endpoint (+10%). Use Bedrock's own batch inference (50% of on-demand) if Haiku 5.5 is supported in that Region. Otherwise run the backfill non-batch, at about $11–29 (2 × the batch range × 1.1).

Two things to avoid: Anthropic's hosted MCP connector and the Files API. Neither is ZDR-eligible (zero data retention: the provider stores nothing after responding), and neither is on Bedrock. Anthropic's Batch API also keeps results for 29 days, so only masked text ever goes into it.

### 3.8 Observability (Langfuse)

- **Tracing:**
  - Every node is wrapped in `@observe`, typed as generation, tool, retriever, guardrail or evaluator.
  - `mask_otel_spans` masks traces before storage.
  - Ingest is traced **per batch** (sampled), not per message.
- **Tags:** `run_type = backfill | ingest | brief | quiet_scan`, plus `load-test` and `escalated`.
- **Scores:** `citation_coverage`, `grounded`, `pii_leak`, `latency_ms`, `abstained`.
- **Dashboard:** p50, p95 and p99 latency, a histogram, cost per brief, and backfill cost. "p95" means 95 of every 100 briefs were faster than this.
- **Experiments:** prompt v1 vs v2 on the planted truth.
- **Annotation queue:** abstained or flagged briefs go to partner review. This is the human escalation path, demonstrated live.
- **Audit trail:** the traces plus the egress manifest. Langfuse's own audit-log feature is enterprise-licensed and not used.
- **Hosting:** self-hosted in-region in production, which needs about 16 GiB. For the student build, use **Langfuse Cloud Hobby (free, 50k units a month)**. The data is synthetic, so residency is not at stake.

### 3.9 Failure behaviour (the live demo)

| Failure | Behaviour | Visible as |
| --- | --- | --- |
| Kill `mail-calendar.list_events` | Typed `{ok:false}`; the brief ships with "Upcoming events unavailable" | WARNING span |
| Malformed or hostile email | Malformed mail is quarantined. Injection text is flagged as untrusted and never put in instructions. There is no send tool, and the network blocks sending. | Quarantine row, guardrail span |
| Exceed the budget | We enforce a 9k-token budget, far below the 1M window, because cost and focus degrade early. A person with 3,000 emails: the packer keeps the most recent and relevant *original* messages, chosen using stored thread summaries, and logs exactly what it trimmed. | `context_trimmed` span |
| Model endpoint down | Precomputed briefs are still served; live requests get "brief delayed"; nothing is invented | Error span |
| Missed sync (v2.2): the job didn't run, or `mail-calendar` was down | The graph is stale. The next run sees the gap (> 2× the interval since the last success) and replays from the last committed cursor; writes are idempotent, so nothing is duplicated. Until then, briefs and the web page show "last synced HH:MM" so nobody mistakes stale for current. | WARNING span `sync_gap`; `sync_state.last_error` |

## 4. Decisions and rejected alternatives (ADR seed)

| Decision | Chose | Rejected | Because |
| --- | --- | --- | --- |
| Topology | A deterministic LangGraph workflow in the course's **router → parallel specialists → judge shape**, with deterministic specialists | LLM-driven agents handing off to each other (the proposal's five-agent supervisor; a swarm) | Anthropic: multi-agent uses about 15× the tokens of chat and is "not a good fit" when agents share context. The brief has one shared context and a 30 s limit. LangChain: a single agent often matches multi-agent. The client brief's sponsor note: finish the features rather than add more. |
| Warmth | Deterministic formula | An LLM judging warmth | Free, explainable, testable against planted truth, needs no message bodies, cannot hallucinate |
| Store | Postgres graph-shaped tables + pgvector | Neo4j; a vector store alone | One service; 1,200 relationships; exact entity queries |
| Database host (v2.1) | **Supabase**: CLI locally, Free for the demo, Pro in-region (or self-hosted) in production | Self-managed Postgres in Docker; Amazon RDS | Matches the course stack (Weeks 6 and 11), fastest to set up, includes backups and a dashboard, and costs less than RDS at this size. It's still plain Postgres, so leaving it only means changing the connection string. The trade-off is that raw PII sits with a processor (assumption #7), which is handled by the region choice, RLS lockdown and the self-host fallback. |
| Embeddings | Local model in-region | A hosted embedding API | $0, and no third party sees the text |
| Retrieval | Entity-first + hybrid keyword/vector + reranker | Pure vector RAG | Names and dates need exact matches; LangChain: reranking is "usually the largest single quality gain" |
| Grounding | Per-sentence evidence ids via structured output (v2.2) → code check → support judge; live path deletes; one revision only in precompute | Same-model self-review; unbounded loops; citing summaries; depending on a provider-specific Citations API | Reliability, the 30 s limit, and "nothing the source doesn't support". Model-agnostic, so it works through any gateway. |
| Incremental sync (v2.2) | Capstone: scheduled job every ~15 min with a saved cursor, idempotent writes, gap detection and replay. Production: Microsoft Graph delta queries / change notifications behind the same MCP server | Re-running the full backfill; real-time push only (no catch-up path) | Keeps the graph and the freshness check current at near-zero cost; a missed run is detected and repaired automatically |
| Delivery surface (v2.2) | Read-only, mobile-friendly web page (brief view with clickable citations + quiet-alert list), pull-only | Emailing briefs; Slack/Teams messages; push notifications | Emailing would be an outbound action and would need a send capability the design forbids. A pull-only page keeps "no outbound action" literally true. |
| Evidence storage (v2.2) | Full cleaned body of every message as masked + original snippets with embeddings | Storing only extracted quotes | Briefs can use context no extraction rule anticipated; tier 2 can be re-run later with new rules |
| Model gateway (v2.2) | **OpenRouter** for the student build (one key, OpenAI-compatible, any model; recommended by the instructor). Direct in-region endpoint (Claude API with `inference_geo` or Bedrock) for real data | Calling the Claude API directly in the student build; a Claude subscription | One key covers Claude and free dev models; switching to a direct endpoint is config only. Trade-off: a middle party, acceptable only because the data is synthetic and masked. A subscription can't power an app. |
| Masking | Graph-dictionary masker + Presidio net + middleware guard | Presidio alone; `PIIMiddleware` alone | Presidio ignores ORG by default; middleware has no name detection |
| Models | Haiku 5.5 to extract and verify, Sonnet 5.5 to write (effort low), behind a provider interface (OpenRouter in the student build) | Opus for everything; local models only | About 3¢ vs 5.5¢ per brief; small local models follow the evidence-id format and judge support less reliably |
| Observability | Langfuse (self-hosted in production, Cloud Hobby for the student build) | LangSmith | Required by Buildr; MIT core; in-region self-hosting |
| Fine-tuning | None | A stage classifier | No labels; stage tracking is out of scope |
| Human authority | No write tools + read-only scopes + network allow-list, each tested | A human-in-the-loop interrupt before send | You can't send what you can't call or reach |
| Latency | Precompute external meetings with freshness checks, plus a live path with a deadline | Live only | Briefs are "usually the morning before" |
| Tier-2 extraction | Batch backfill (production) / lazy at precompute (student build) | Extract everything live | Cost and build time; DoD is unaffected |
| Deployment (v2.2) | One container image (multi-stage, non-root) in **Amazon ECR**; **Terraform**-managed **EC2** running Docker Compose (Caddy for HTTPS + web + sync worker); secrets in **SSM Parameter Store**; shell and deploys via **SSM** (no SSH port open); **GitHub Actions** CI on every PR and CD on `main` using **OIDC** (no stored AWS keys) | ECS Fargate + ALB (scale-up path); EKS; manual console setup; SSH-based deploys with stored keys | Industry-standard security (no long-lived credentials, no open admin port, infrastructure reviewed as code) at the lowest fixed cost: the ALB alone would add a fixed monthly charge, and one small instance serves 6 partners. The same image moves to Fargate unchanged. |
| Engineering practice (v2.2) | Evals defined before prompts (code graders first, model judge only where needed); versioned XML-structured prompt files; structured outputs validated in code; typed Python (`src/` layout, uv, ruff, pyright, pytest, pre-commit); CI from day one | Prompt strings in code; testing by eye at the end | Anthropic's guidance ("define success criteria and build evals first", prompt structure, tool design) and standard Python practice; every change is measured against the planted truth |

## 5. Cost model, first pass

The unit is one brief, plus a one-off backfill.

- **Model prices:** platform.claude.com/docs/en/about-claude/pricing, looked up 2026-11-26.
- **AWS prices:** third-party trackers, looked up 2026-11-26. **Verify on aws.amazon.com before the pitch.**
- **Token counts:** assumptions (research/08 §4.8), to be replaced with measured Langfuse values.

### 5.1 Volumes (from client brief §4)

| Volume | Formula | Result |
| --- | --- | --- |
| Normal briefs | 12.5 a day (middle of 10–15) × 22 working days | 275 a month |
| Peak briefs | 15 a day × 30 days | 450 a month |
| Load-test concurrency | **Stress assumption:** all six partners ask at once (more than 15 briefs in 30 minutes strictly needs) | 6 concurrent |
| Mail, normal | 400 a day × 30 | 12,000 a month |
| Mail, peak | 2× normal | 24,000 a month |

### 5.2 Line items

| Line item (client §6) | Normal / month | Peak / month | Basis |
| --- | --- | --- | --- |
| **Backfill: embedding 40k messages** (one-off) | **$0 model cost** (local model; about 1–2 CPU-hours, an estimate) | — | bge-small on CPU |
| **Backfill: tier-2 extraction** (one-off) | **$4.90–13.00** (+$15 if 10% escalate) | — | Haiku 5.5 Batch $0.05 / $0.25 per MTok |
| Model: extraction, ongoing | $4.56 | $9.12 | $0.00038 per message × volume |
| Embeddings, ongoing | $0 | $0 | local model |
| Model: brief generation (incl. verifier) | 275 × $0.028 = $7.70 | 450 × $0.028 = $12.60 | Sonnet 5.5 $2 / $10 + Haiku 5.5 verifier |
| Regional premium (1.1×) on tokens | +$1.23 | +$2.17 | Claude pricing page |
| **Tokens subtotal** | **≈ $13.50** | **≈ $23.90** |  |
| Langfuse host (t3.xlarge, 4 vCPU / 16 GiB) | $121.47 | $121.47 | $0.1664/h × 730 h (Holori, DoIT trackers, us-east-1) |
| App, MCP, masker host (t3.large, an inference: half of xlarge) | ≈ $60.74 | ≈ $60.74 | $0.0832/h × 730 *(inference)* |
| Database: **Supabase Pro + Small compute** (2 GB RAM; 8 GB disk and daily backups included) | ≈ $30 | ≈ $30 | $25 plan + ~$15 Small compute − $10 included compute credit. **From memory, not yet checked on supabase.com/pricing.** Step up to Medium (≈ $75 net) if p95 latency needs it. |
| *v2 only, replaced by Supabase:* Postgres (RDS db.t4g.medium) + ~50 GB storage | $47.45 + ≈ $6 | $47.45 + ≈ $6 | $0.065/h (Holori, Sparecores); storage price unverified |
| Disk (Langfuse needs 100 GiB), data transfer, backups for the Langfuse and app hosts | ≈ $15–30 | ≈ $15–30 | estimate *(inference)*; price once Hatton's region is known |
| Masking pipeline | in the app host |  | CPU |
| Observability spans | in the Langfuse host |  | self-hosted |
| **Monthly total (v2.1+, Supabase)** | **≈ $240–255** | **≈ $250–265** | **under a third of the $900 budget** |
| *Monthly total (v2, with RDS instead of Supabase; kept for comparison)* | *≈ $265–280* | *≈ $275–290* | *about a third of the $900 budget* |

All AWS prices are for us-east-1. Re-price them once Hatton's region is known.

v2.1 swapped RDS (≈ $53) for Supabase (≈ $30). The v2 totals were ≈ $265–280 normal and ≈ $275–290 peak, and that's what the video and slides show. The margins below still use the conservative ~$280 / ~$290 basis, so with Supabase the real margins are slightly higher.

### 5.3 Pricing, margin and break-even

| Price point (all-in monthly fee, within the client's $900) | Margin at normal cost (~$280, conservative) | Margin at peak cost (~$290) |
| --- | --- | --- |
| $500 | $220 (44%) | $210 (42%) |
| $700 | $420 (60%) | $410 (59%) |
| $900 | $620 (69%) | $610 (68%) |

The backfill is billed once at cost plus setup (quoted separately).

**Break-even against people (from Hatton's side).** One first-meeting prep is 30–45 minutes of partner time (client §2). The partner hourly cost isn't given, so this is an **assumption to confirm**: at $300 an hour, one prep is worth about $190 (37.5 minutes).

A $700 monthly fee therefore pays for itself once the system replaces about **4 first-meeting preps a month**. (Our own running cost, about $280, is covered by about 2.)

With the assumed 13 first meetings a month, the displaced time is worth about $2,400 a month. The marginal cost per brief is about 3¢, so the system only stops being cheaper than people if Hatton has fewer than about 2–4 first meetings a month.

## 6. Student build (realistic spend: $15–30)

| Item | Cost |
| --- | --- |
| Docker: app; MCP servers | free |
| Supabase: CLI locally (Docker) for development, a Free project for the reachable demo | free |
| Langfuse Cloud Hobby (batch-level ingest traces so the 50k units last) | free |
| Corpus generator (Faker + templates, planted truth, canaries) | free |
| Presidio + spaCy; local embeddings | free |
| Claude via **OpenRouter** (v2.2): demo briefs (~200 × 3¢ ≈ $6), load test (~100 briefs ≈ $3), experiments and judge (~$5), tier 2 on a 5,000-message sample (~$1–2) or lazy extraction | **≈ $15–20** of OpenRouter credit. No Batch API through OpenRouter, so the full 40k tier-2 run would cost about 2× the batch figure (≈ $10–26); the student build uses lazy extraction instead |
| Development before credit is bought | **$0**: a fake model (canned JSON responses) for unit tests, and OpenRouter `:free` models for smoke tests on synthetic data |

Buy a small OpenRouter credit and set a **credit limit on the API key**. Verify the current model slugs and per-token prices on openrouter.ai/models (OpenRouter's pass-through prices should match the providers', but check and record the date). Free models are fine during development, but the **demo, evaluations and load test use Claude**, and the cost report uses the measured Claude numbers.

**Deliverables checklist (handbook):**
- working system, reachable (one small cloud VM or a tunnel)
- ADR
- cost model + commercial proposal
- evaluation report (ordinary / awkward / hostile)
- load test (6 concurrent, p95/p99, error rate, cost)
- runbook (what breaks / how you know / cost / rollback)

## 7. Extension to real work (after the capstone)

Swap the MCP backends:
- Microsoft Graph for Outlook mail and calendar (read scopes).
- A new `meeting-notes` server for Zoom and note-taker transcripts.
- A to-do app as a read-only source of commitments.

The graph, the brief flow and the checks stay as they are.

Any future write action, such as "draft a follow-up", becomes a separate draft-only tool behind a LangGraph `interrupt()` that waits for approval. It is never part of the brief path, and it gets its own egress rule.
