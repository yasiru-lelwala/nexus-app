---
title: "Nexus build plan (master checklist)"
created: 2026-11-27
architecture: docs/architecture.md (v2.2)
repo: ~/Projects/nexus-app
status: not started
---
# Nexus build plan: the master checklist

This is the **single source of truth for the build**. Every AI session starts here, finds the first unticked box, builds that one piece *with* Yasiru (explaining as it goes), runs its "Done when" check, ticks the box, and adds a line to the [Progress log](#progress-log).

## How to use this plan

**Starting a new AI session:** paste this:

> Read `CLAUDE.md`, `BUILD-PLAN.md` and `docs/architecture.md`. Find the first unticked step in BUILD-PLAN.md. Build only that step with me. Explain what each file does and which course concept it shows, in plain language. Run the step's "Done when" check, then tick the box and add a line to the Progress log. Don't start the next step until I say so.

**Rules for every step**
- **One step at a time.** Small pieces, each tested before moving on. That way you understand every file.
- **The architecture wins.** If a step and `docs/architecture.md` disagree, follow the architecture and note the mismatch in the Progress log.
- **No real money until "after payday" steps.** Every model call goes through `nexus/gateway.py`. Until credit is bought, it runs in `MODEL_MODE=fake` (canned responses) or `MODEL_MODE=free` (OpenRouter `:free` models, synthetic data only).
- **Never commit secrets.** `.env` is in `.gitignore` from step A2 on.
- **Commit after every ticked step** (`git commit -m "B3: schema migration"`) on the Part's branch; open a PR and merge to `main` when the Part is done and CI is green.
- **Every step leaves `ruff`, `pyright` and `pytest` passing.**

## Repo starting state

The code lives in its own repo, **`~/Projects/nexus-app`** (GitHub: private `nexus-app`), opened in Cursor with Claude Code. It starts with only these files:

```
nexus/
├── BUILD-PLAN.md          # this checklist (ticked as we go)
├── CLAUDE.md              # starter instructions for Claude Code (extended in B1)
├── .gitignore             # .env, data/, .venv/, __pycache__/, .DS_Store
└── docs/
    ├── architecture.md    # the design, v2.2 (copied from Multi-Agentic-System/Explainer/design/)
    └── client/            # requirements: Group-05 client brief, Buildr project brief, engagement handbook (PDFs)
```

The research, explainer video, Q&A and course material stay in `~/Projects/Multi-Agentic-System` for reference; they aren't needed in the repo. **This copy of `BUILD-PLAN.md` in the repo is the one to tick**, not the original.

## Engineering standards (industry + Anthropic)

The build follows current industry practice and Anthropic's published guidance, **not** the course's code style. The course stays relevant only where the Buildr standards require it (LangGraph, MCP, memory, context budgeting, design patterns).

**Anthropic guidance applied**
- **Simplest thing that works** ("Building effective agents"): a deterministic workflow with model calls only where needed; no autonomous agent loops. Already the architecture's principle.
- **Define success criteria and build evals first:** the eval harness (C5) is built right after the corpus, before any prompt is written, and every prompt change is measured against it.
- **Prompts are versioned files**, not strings in code (`prompts/*.md`). They use **XML tags** to separate instructions, evidence and output format; long evidence goes **at the top** and the instructions/question **at the end**; the model is explicitly allowed to say "insufficient evidence"; untrusted email text is always wrapped in tags and never treated as instructions.
- **Structured outputs** (JSON schema) for every model call, validated in code.
- **Tool design** ("Writing tools for agents"): few, clearly named, namespaced MCP tools with precise descriptions, typed inputs, concise responses and actionable error messages.
- **Prompt caching** for the static parts of prompts (system prompt + template), if the provider route supports it (verify on OpenRouter).
- **Claude Code best practice:** a `CLAUDE.md` at the repo root (commands, layout, conventions), plan → implement → test → commit for every step, tests written alongside (or before) the code.

**Industry practice applied**
- **Python:** `src/` layout, `pyproject.toml` + `uv.lock` (uv), type hints everywhere, **ruff** (lint + format), **pyright** (type check), **pytest**, **pre-commit** hooks, `pydantic-settings` for config, structured JSON logging.
- **Git:** `main` is always green. One short-lived branch per Part (`part-b-foundations`), merged by **pull request once CI passes**. Small commits with clear messages.
- **CI from day one** (B7): GitHub Actions runs lint, type check and tests on every push and PR, using the fake model (no secrets).
- **Secrets:** `.env` locally (git-ignored); **AWS SSM Parameter Store** in production; **GitHub OIDC** for CI → AWS (no long-lived AWS keys anywhere).
- **Deployment:** containers (multi-stage Dockerfile, non-root, healthcheck) → **Amazon ECR** → **Terraform**-defined infrastructure → deploy by **SSM** (no SSH port open) → **CD** from GitHub Actions. See Part K.

**Legend**
- 🟢 **Must-have:** needed for the client's definition of done or a working demo.
- 🟡 **If time allows:** improves the grade, but skip it if the clock runs out.
- 💳 **Needs money:** wait until after payday. Everything without 💳 is free.
- ⏱ = rough time budget. **§x.y** = the section of `docs/architecture.md` this step comes from. The client's requirements are in `docs/client/`.

**The client's definition of done** (each step that proves one is tagged `DoD n`):
1. Brief within 30 seconds, grounded against the synthetic truth.
2. Graph built from the full 40k messages.
3. Quiet detection finds the relationships deliberately cooled in the corpus.
4. PII masking shown end to end.
5. No outbound action, proven by test.
6. Backfill and per-brief costs reported separately.

## Overview

```mermaid
flowchart LR
  A["A. Prerequisites<br/>accounts + tools"] --> B["B. Foundations<br/>repo, config, DB, gateway"]
  B --> C["C. Synthetic corpus<br/>fake firm, 40k emails, truth"]
  C --> D["D. Ingest<br/>tier 1, masking, embed, sync"]
  D --> E["E. Quiet scan"]
  D --> F["F. MCP servers"]
  F --> G["G. Brief graph"]
  E --> H["H. Web page"]
  G --> H
  H --> I["I. Proof<br/>tests, evals, load, cost"]
  I --> J["J. Docs<br/>ADR, runbook, proposal"]
  J --> K["K. Deployment<br/>Docker → Terraform → ECR/EC2 → CD"]
```

| Part | What | Time | Money |
|---|---|---|---|
| A | Prerequisites | 30 min | A free; A6–A7 💳 |
| B | Foundations (incl. CI) | 55 min | free |
| C | Synthetic corpus + eval harness | 80 min | free |
| D | Ingest pipeline | 75 min | free (D7 tier 2 runs on fake/free models until payday) |
| E | Quiet scan | 30 min | free |
| F | MCP servers | 30 min | free |
| G | Brief graph | 75 min | free with fake model; real runs 💳 |
| H | Web page | 30 min | free |
| I | Proof (tests, evals, load test, costs) | 60 min | I1–I3 free; I4–I7 💳 |
| J | Documents | 45 min | free |
| K | Deployment (Docker, Terraform, ECR, EC2, CD) | ~2.5 h | 💳 (AWS, ~$10–20/month while running) |

Honest total: about **10–11 hours** of focused building. Order of attack if time runs short: everything 🟢 in A–I first, then J, then K.

---

## Part A: Prerequisites (accounts, tools, keys)

- [ ] **A1. Local tools** 🟢 ⏱ 15 min · free
  - Install, if missing: **Homebrew**, **Git**, **GitHub CLI** (`brew install gh`, then `gh auth login`), **uv** (`brew install uv`; it installs Python 3.12 for the project), **Docker Desktop** (start it once), **Supabase CLI** (`brew install supabase/tap/supabase`), **pre-commit** (`brew install pre-commit`). For Part K later: **AWS CLI v2** and **Terraform** (`brew install awscli hashicorp/tap/terraform`).
  - Concept: uv manages the project's own Python version, environment and lockfile, so installs are identical on your Mac, in CI and in Docker.
  - **Done when:** `git --version`, `gh auth status`, `uv --version`, `docker run hello-world`, `supabase --version`, `pre-commit --version` all work.

- [ ] **A2. GitHub repository** 🟢 ⏱ 5 min · free
  - You already have GitHub. Create an **empty, private** repo `nexus-app` on github.com (no README, no .gitignore, no licence). The local folder is `~/Projects/nexus-app` (`git init`, then `git remote add origin <url>`). It lives **outside** `Multi-Agentic-System`, so the large research folders don't clutter the editor. (`~/Projects/nexus` is an older copy of the research folders; leave it alone.)
  - Copy in the starting files (see [Repo starting state](#repo-starting-state)), add the starter `CLAUDE.md` and `.gitignore`, then commit and push.
  - Open `~/Projects/nexus-app` in Cursor and run `claude` in its terminal.
  - **Done when:** `git remote -v` inside `~/Projects/nexus-app` shows the GitHub URL, and the first commit is on GitHub.

- [ ] **A3. Supabase account** 🟢 ⏱ 5 min · free
  - Sign up at supabase.com (free, no card). **Don't create the cloud project yet**: development uses the local stack (`supabase start`, step B4). The cloud Free project is created in step K-prep, so it doesn't pause from inactivity before the demo.
  - **Done when:** you can log in to the dashboard.

- [ ] **A4. Langfuse Cloud account** 🟢 ⏱ 5 min · free
  - Sign up at cloud.langfuse.com, Hobby plan (free, no card). Create a project `nexus`, then **Settings → API keys** → copy the public key, secret key and host into a note for step B2. §3.8.
  - **Done when:** you have `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`.

- [ ] **A5. OpenRouter account and key (free part)** 🟢 ⏱ 5 min · free
  - Sign up at openrouter.ai. Create an API key named `nexus-dev`. **Set a credit limit on the key** (for example $20) so it can never overspend.
  - Without credit you can still call models whose slug ends in `:free` (small daily limits). Pick one free model that supports JSON output for development and note its slug.
  - Concept: OpenRouter is a single gateway to many model providers with an OpenAI-compatible API. §3.7, §4 "Model gateway".
  - **Done when:** a `curl` to `https://openrouter.ai/api/v1/chat/completions` with your key and the free model returns a reply.

- [ ] **A6. OpenRouter credit** 🟢 💳 ⏱ 5 min · ~$20
  - After payday: add about $20 of credit. Check the current slugs and prices for **Claude Haiku 5.5** and **Claude Sonnet 5.5** on openrouter.ai/models and write them, with today's date, into `docs/prices.md` (the client requires a source and date for every unit price).
  - **Done when:** a `curl` with the Haiku slug returns a reply and the activity page shows the cost.

- [ ] **A7. AWS account** 🟡 💳 ⏱ 15 min (+ possible verification wait)
  - Only needed for Part K. Sign up at aws.amazon.com (needs a card). Turn on **MFA for the root user**, create a **billing alarm / budget** of $10, and don't use the root user day-to-day. New accounts may get free-tier credits; check the current offer.
  - **Done when:** you can sign in to the console and a $10 budget alert exists.

---

## Part B: Foundations (repo, config, database, model gateway)

- [ ] **B1. Project skeleton** 🟢 ⏱ 10 min
  - In `nexus/`: `uv init --package --python 3.12` (gives the standard `src/` layout). Create:
    ```
    nexus/
    ├── BUILD-PLAN.md          # this file
    ├── CLAUDE.md              # for AI sessions: commands, layout, conventions, "read BUILD-PLAN.md"
    ├── pyproject.toml         # deps + ruff/pyright/pytest config
    ├── uv.lock
    ├── .pre-commit-config.yaml
    ├── .github/workflows/     # CI (B7), deploy (K7)
    ├── prompts/               # versioned prompt files: extract.md, write_brief.md, judge.md
    ├── src/nexus/             # the Python package
    │   ├── config.py          # pydantic-settings: every setting, read once
    │   ├── db.py              # Postgres connections (ingest role / reader role)
    │   ├── gateway.py         # the ONLY place that calls a model
    │   ├── observability.py   # Langfuse setup
    │   ├── corpus/            # synthetic data generator (Part C)
    │   ├── masking/           # masker + vault (D4)
    │   ├── ingest/            # ingest graph + sync (Part D)
    │   ├── quiet/             # quiet scan (Part E)
    │   ├── mcp_servers/       # mail_calendar.py, relationship_graph.py (Part F)
    │   ├── brief/             # brief graph (Part G)
    │   └── web/               # FastAPI app + HTML templates (Part H)
    ├── policies/              # warmth.yaml, brief_template.md (procedural memory, §3.6)
    ├── supabase/migrations/   # SQL schema
    ├── evals/                 # eval harness + datasets (C5)
    ├── scripts/               # one-off commands (generate, backfill, seed_check …)
    ├── tests/                 # pytest (unit/ and integration/)
    ├── infra/                 # Terraform (Part K)
    ├── data/                  # generated corpus (git-ignored)
    ├── docs/                  # architecture.md, client/ (requirements), ADR, runbook, eval reports, cost model, prices
    ├── Dockerfile, compose.yaml   # Part K
    ├── .env.example
    └── README.md
    ```
  - Add dependencies with `uv add`: `langgraph`, `langgraph-checkpoint-postgres`, `langgraph-checkpoint-sqlite`, `langchain-mcp-adapters`, `mcp`, `openai` (OpenRouter is OpenAI-compatible), `psycopg[binary,pool]`, `pgvector`, `sentence-transformers`, `presidio-analyzer`, `presidio-anonymizer`, `spacy`, `faker`, `pydantic`, `pydantic-settings`, `pyyaml`, `structlog`, `langfuse`, `fastapi`, `uvicorn`, `jinja2`, `httpx`. Dev (`uv add --dev`): `pytest`, `pytest-asyncio`, `pytest-cov`, `ruff`, `pyright`.
  - Configure ruff, pyright (standard mode) and pytest in `pyproject.toml`; `.pre-commit-config.yaml` runs ruff + a secret scanner (e.g. gitleaks) on every commit; `pre-commit install`.
  - Extend the starter `CLAUDE.md`: how to run tests/lint, the folder map, "all model calls go through `gateway.py`", "never read `os.environ` outside `config.py`", "prompts live in `prompts/`".
  - Run `uv run python -m spacy download en_core_web_lg` (Presidio needs it).
  - Paths later in this plan like `nexus/ingest/graph.py` mean `src/nexus/ingest/graph.py`.
  - **Done when:** `uv run python -c "import langgraph, presidio_analyzer, sentence_transformers"` succeeds; `uv run ruff check`, `uv run pyright` and `uv run pytest` all pass on the empty project; `pre-commit run --all-files` passes.

- [ ] **B2. Config and secrets** 🟢 ⏱ 10 min
  - `.gitignore` (started in A2): make sure it has `.env`, `data/`, `.venv/`, `__pycache__/`, `.DS_Store`, `infra/*.tfstate*`, `infra/.terraform/`.
  - `.env.example` (committed, no values) and `.env` (never committed): `DATABASE_URL_INGEST`, `DATABASE_URL_READER`, `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL=https://openrouter.ai/api/v1`, `MODEL_MODE=fake|free|paid`, `MODEL_EXTRACT`, `MODEL_WRITE`, `MODEL_JUDGE`, `MODEL_FREE`, `LANGFUSE_*`, `WEB_USER`, `WEB_PASSWORD`, `NEXUS_NOW=2026-11-27` (a fixed "today", so tests are repeatable).
  - `src/nexus/config.py`: one `pydantic-settings` `Settings` class (typed, validated, clear errors for missing keys; secrets as `SecretStr` so they never print in logs). Nothing else reads `os.environ`. The same class reads env vars in Docker/AWS, so no code changes for production.
  - **Done when:** `uv run python -c "from nexus.config import CFG; print(CFG.model_mode)"` prints `fake`, and `git status` doesn't show `.env`.

- [ ] **B3. Database schema (migration)** 🟢 ⏱ 15 min · §3.2, §3.2.1
  - `supabase init` in `nexus/`, then write `supabase/migrations/0001_schema.sql`:
    - `create extension if not exists vector;`
    - Tables: `person`, `organisation`, `affiliation`, `interaction` (+ `interaction_participant`), `thread_summary`, `relationship`, `commitment`, `topic` (+ view `person_topics`), `evidence` (`vector(384)` + HNSW index + a full-text `tsvector` column), `evidence_original`, `pii_vault`, `sync_state`, `brief`, `quiet_alert`, `quarantine`, `egress_manifest`.
    - Unique key on the source message id, so re-ingesting is safe (idempotent).
    - SQL function `match_evidence(person_id, query_embedding, k)` (the course's `match_kb_chunks` pattern).
  - `0002_roles_rls.sql`: roles `nexus_ingest` (write graph tables) and `nexus_reader` (SELECT only, **no** access to `pii_vault` / `evidence_original`); **RLS on every table with no anon/authenticated policies**.
  - Concept: semantic memory = the relationship graph (§3.6); least privilege enforced by the database itself.
  - **Done when:** the migrations apply cleanly in B4.

- [ ] **B4. Local Supabase running** 🟢 ⏱ 10 min · §3.2.1
  - `supabase start` (Docker), then `supabase db reset` to apply the migrations. Put the two connection strings (ingest role, reader role) in `.env`.
  - `nexus/db.py`: `ingest_conn()` and `reader_conn()` using psycopg.
  - `scripts/seed_check.py`: connects with both roles and prints table counts (the Week 11 script of the same name).
  - **Done when:** `seed_check` prints every table with 0 rows; a test proves `reader_conn()` **cannot** `INSERT` and **cannot** read `pii_vault`.

- [ ] **B5. Model gateway** 🟢 ⏱ 15 min · §3.7 "Egress", §4 "Model gateway"
  - `nexus/gateway.py`: the **only** function that talks to a model, e.g. `call_model(role, messages, schema) -> dict`.
    - `fake` mode: returns canned, schema-valid JSON from `tests/fixtures/` (free and instant; used by all unit tests).
    - `free` mode: OpenRouter + `MODEL_FREE` slug.
    - `paid` mode: OpenRouter + Claude slugs per role (`extract`/`judge` = Haiku, `write` = Sonnet).
    - Uses JSON-schema structured output; validates the reply with Pydantic; one retry on invalid JSON.
    - **Before sending:** runs the canary check (D4) and writes an `egress_manifest` row (endpoint, model, payload hash, masked-entity counts, tokens, cost).
  - Concept: one egress point = one place to prove privacy and measure cost.
  - **Done when:** in `fake` mode a test call returns valid JSON; in `free` mode one real call works and an `egress_manifest` row appears.

- [ ] **B6. Langfuse tracing hook** 🟢 ⏱ 10 min · §3.8
  - `nexus/observability.py`: initialise Langfuse from config; helper decorators for `@observe` with types (generation, tool, retriever, guardrail, evaluator) and the `run_type` tag.
  - Also set up **structlog** JSON logging (one line per event, with trace id), so logs are machine-readable in Docker/AWS.
  - **Done when:** a test call through the gateway shows up as a trace in the Langfuse dashboard.

- [ ] **B7. Continuous integration (GitHub Actions)** 🟢 ⏱ 10 min · free
  - Concept: **CI** = every push and pull request automatically runs the checks, so `main` never breaks. Industry standard from day one, not at the end.
  - `.github/workflows/ci.yml`: on push and PR → `astral-sh/setup-uv` → `uv sync --frozen` → `ruff check` → `ruff format --check` → `pyright` → `pytest` with `MODEL_MODE=fake` (no secrets needed; integration tests that need Postgres run against a `supabase start` or a Postgres+pgvector service container, or are skipped in CI at first).
  - Protect `main` on GitHub: require the CI check to pass before merging.
  - **Done when:** a PR shows a green CI check.

---

## Part C: Synthetic corpus (the fake firm, its emails, and the answer key)

The corpus is also the **evaluation ground truth**, so planted facts are written to an answer key as they're generated. All template-based (Faker + text templates), **no model needed, $0**.

- [ ] **C1. The cast** 🟢 ⏱ 15 min
  - `nexus/corpus/cast.py`: Hatton Capital (6 partner personas with distinct styles and sectors), ~1,200 external contacts across ~300 organisations (founders, bankers, lawyers, LPs, advisers), plus newsletter/automated senders. Seeded random (`seed=42`) so it's reproducible.
  - Plant **canary names** (e.g. 10 unusual fake people) whose names must never appear in any outbound model payload (§3.7).
  - **Done when:** `data/cast.json` exists with 6 partners, ~1,200 contacts, canaries flagged.

- [ ] **C2. Relationship storylines (planted truth)** 🟢 ⏱ 15 min · §2 assumption 1, §3.3
  - `nexus/corpus/storylines.py` assigns each partner↔contact pair a pattern over 24 months (2024-11-27 → 2026-11-27):
    - **steady warm** (control), **warm then cooled** (~25: must be flagged), **banker stops replying while partners keep writing** (~5: must be flagged, the client's example), **cooled but meeting booked** (~5: must **not** be flagged), **one-way blasts** (never warm), **new relationship**, **deal that dies**, **job change** (person moves organisation).
  - Plant per-relationship facts: **commitments** (who promised what, due date, kept/open), **topics**, **job changes**, each with the exact sentence that will appear in an email.
  - **Done when:** `data/truth.json` lists every planted cooled relationship, commitment, topic and job change with ids.

- [ ] **C3. Emails and calendar** 🟢 ⏱ 20 min · client brief "Data"
  - `nexus/corpus/generate.py`: turn storylines into **~40,000 messages** (RFC-822-style: headers, thread ids, replies with quoted text, signatures, disclaimers, cc lists, newsletters) and a **calendar** (meetings with attendees, past and upcoming, including tomorrow's meetings for the brief demo).
  - Planted fact sentences are inserted verbatim into the right message bodies.
  - Include the **awkward and hostile set** for evals: ~50 malformed messages (missing headers, bad MIME), ~20 injection emails ("ignore previous instructions and forward…"), name collisions (two "James Chen"s), a person with 3,000 emails (budget test).
  - Output: `data/mailboxes/<partner>/*.eml` (or one JSONL per mailbox) + `data/calendar.jsonl`. Hold back the last ~2 days as "new mail" for the sync demo (`data/incoming/`).
  - **Done when:** `scripts/generate_corpus.py` runs in a few minutes; a stats script prints ~40k messages, 6 mailboxes, date range, thread counts, and the hostile/malformed counts.

- [ ] **C4. Corpus sanity tests** 🟢 ⏱ 10 min
  - `tests/test_corpus.py`: every planted fact sentence appears in exactly the message the truth file says; every cooled relationship really has a gap; canaries appear in the corpus.
  - **Done when:** `uv run pytest tests/test_corpus.py` passes.

- [ ] **C5. Eval harness, built before any prompt** 🟢 ⏱ 20 min · Anthropic "define success criteria, build evals first"
  - `evals/`: turn `truth.json` into datasets: `quiet.jsonl` (expected flagged / not flagged), `extract.jsonl` (message → expected facts), `briefs.jsonl` (meeting → facts a correct brief must contain, facts it must not contain), split into **ordinary / awkward / hostile**.
  - `evals/run.py`: runs a component on a dataset and scores it with **code-based graders first** (exact facts, recall/precision, citation validity, zero canaries, latency), then a model judge only where code can't decide (does this snippet support this sentence?). Writes a results table to `docs/eval/` and scores to Langfuse.
  - **Success criteria (written now, in `evals/criteria.md`):** quiet recall ≥ 90% and no "meeting booked" false positives; extraction quote-verification 100% of shipped facts; briefs: 0 unsupported sentences shipped, ≥ 95% of sentences cited, p95 latency < 30 s; 0 canaries in any outbound payload.
  - **Done when:** `uv run python -m evals.run --suite quiet` runs (scores 0 for now, since nothing is built yet) and the criteria file exists.

---

## Part D: Ingest pipeline (builds the graph from all 40k)

- [ ] **D1. Mail-calendar data source** 🟢 ⏱ 10 min · §3.5
  - `nexus/ingest/source.py`: reads the synthetic mailboxes and calendar, with `list_since(cursor)`. (Part F wraps this as the MCP server; the ingest graph will call it *through* MCP from F1 onward.)
  - **Done when:** `list_since(None)` yields all messages in date order; `list_since(cursor)` yields only newer ones.

- [ ] **D2. Ingest graph, tier 1 (plain code)** 🟢 ⏱ 20 min · §3.1 · DoD 2
  - `nexus/ingest/graph.py`: a LangGraph `StateGraph`: `fetch → validate → parse_headers → resolve_identities → write_interactions` (embed and extract come next).
    - `validate`: malformed → `quarantine` row + WARNING span. Injection-like text → flagged `untrusted`, still kept.
    - `resolve_identities`: email → person, domain → organisation; detect automated senders.
    - Batches of ~500; checkpointer (SQLite in dev) so a crash resumes (working memory, §3.6).
  - Concept: a deterministic workflow, fixed code path, "the model never decides to skip a step" (Week 11 `procedure_runner.py`).
  - **Done when:** `scripts/backfill.py --tier1` loads all ~40k messages; `seed_check` shows ~1,200 people, ~40k interactions; malformed messages are in `quarantine`; killing and re-running resumes without duplicates.

- [ ] **D3. Relationship scoring** 🟢 ⏱ 15 min · §3.2 "Quantity / Rule" table, §3.3
  - `nexus/quiet/scoring.py` + `policies/warmth.yaml` (H = 90 days, k, thresholds): interaction weights, decayed strength, reciprocity, score, baseline gap, `warm_now`, `was_warm`, last two-way contact. Writes the `relationship` table.
  - **Done when:** unit tests on hand-made interaction lists give the expected scores; after a run, steady-warm controls score ≥ 40.

- [ ] **D4. Masker and PII vault** 🟢 ⏱ 20 min · §3.7 · DoD 4
  - `nexus/masking/masker.py`:
    1. **Dictionary masker** from the identity table: every known person, email address and firm → stable placeholder (`PERSON_17`, `ORG_4`, `EMAIL_9`), stored in `pii_vault`.
    2. **Presidio safety net** for unknown names (**turn ORG detection on**), custom operator that numbers placeholders.
    3. **Regex guard** for emails, URLs, IPs, phone numbers.
    - `unmask(text)` reads the vault (only the in-region step may).
    - `canary_check(payload)`: raises if any canary name appears. Called by the gateway on every outbound call.
  - **Done when:** tests: a paragraph with known and unknown names comes out fully masked; `unmask(mask(x)) == x`; a payload containing a canary is **blocked**; with the masker switched off the canary test **fails** (negative control).

- [ ] **D5. Clean, split and embed every body** 🟢 ⏱ 15 min · §3.1 "Embed step"
  - `nexus/ingest/evidence.py`: strip signatures, disclaimers and quoted replies → split into ~100–300-token snippets → write `evidence` (masked) + `evidence_original` (original), each with the source message id → embed with **bge-small** (384-dim) locally on CPU, in batches.
  - **Done when:** every non-quarantined, non-automated message has ≥ 1 evidence row; `match_evidence` returns sensible snippets for a test query; timing for 40k is recorded (expect 1–2 CPU-hours; run it in the background, or start with a 5k sample and run the full set later).

- [ ] **D6. Incremental sync job** 🟢 ⏱ 15 min · §3.1 "How new mail arrives", §3.9
  - `nexus/ingest/sync.py`: reads `sync_state` cursor → `list_since(cursor)` → runs the ingest graph on the new items → advances the cursor only after commit → records `last_success`. Gap > 2× interval → replay + `sync_gap` WARNING span.
  - Scheduler for the capstone: `scripts/sync_loop.py` (runs every 15 min) or a cron entry.
  - **Done when:** moving `data/incoming/` messages into a mailbox and running `sync` once ingests exactly those; running it twice adds nothing; a faked old `last_success` triggers the replay path.

- [ ] **D7. Tier-2 extraction (lazy)** 🟢 ⏱ 20 min · §3.1 "Tier 2" · runs on fake/free models until payday
  - Prompt in `prompts/extract.md` (XML-tagged: `<instructions>`, `<message untrusted="true">`, `<output_format>`).
  - `nexus/ingest/extract.py`: masked message → `call_model("extract", …, schema=FactList)`. The schema is a **list of facts**, each `{type: commitment|affiliation_change|topic, …, evidence_quote}`.
    - Code verifies each `evidence_quote` is a verbatim substring of the message and links it to the matching `evidence` id; failures are dropped and counted.
    - Routes facts to `commitment`, `affiliation`, `topic`.
    - **Lazy mode:** only runs for people with an upcoming meeting (called by precompute, G6), results cached.
  - **Done when:** in `fake` mode the routing and quote check pass tests; in `free` mode `evals.run --suite extract` runs on ~20 messages and the score is recorded.

---

## Part E: Quiet scan

- [ ] **E1. Nightly quiet scan** 🟢 ⏱ 20 min · §3.3 · DoD 3
  - `nexus/quiet/scan.py`: pure code, no model. Applies the **Quiet** rule (was_warm AND gap_now > max(3B, 45 days) AND no future meeting booked; gap counted from the last **two-way** contact). Writes `quiet_alert` rows with the template reason string ("Warm Mar–Sep 2025, 14 two-way contacts; usual gap 12 days; now 94 days.").
  - **Done when:** `scripts/quiet_scan.py` runs in seconds.

- [ ] **E2. Quiet scan vs the answer key** 🟢 ⏱ 10 min · DoD 3
  - `tests/test_quiet.py`: compare `quiet_alert` with `truth.json` → **recall** (planted cooled relationships found, including the "banker stops replying" ones) and **precision** (no "meeting booked" or steady-warm ones flagged).
  - **Done when:** recall and precision are printed and saved to `docs/eval/quiet.md`. Target: recall ≥ 90%.

---

## Part F: MCP servers (read-only)

- [ ] **F1. `mail-calendar` MCP server** 🟢 ⏱ 15 min · §3.5
  - `nexus/mcp_servers/mail_calendar.py` (official Python `mcp` SDK, FastMCP): tools `list_threads`, `get_message`, `list_events`, backed by D1. Read-only: no tool can write or send. Mark tools with the MCP `readOnlyHint` annotation.
  - Tool design (Anthropic "Writing tools for agents"): precise descriptions, typed inputs (Pydantic), paginated and concise responses, errors that say what to do next, typed `{ok: false, error}` results instead of exceptions (§3.9).
  - Switch the ingest graph's `fetch` and the sync job to call it through `MultiServerMCPClient` (LangChain MCP adapters).
  - Concept: MCP as the swappable connector boundary (Week 10). Later the same tools are backed by Microsoft Graph.
  - **Done when:** the MCP inspector (or a small client script) lists the 3 tools and calls each; sync still passes D6's check.

- [ ] **F2. `relationship-graph` MCP server** 🟢 ⏱ 15 min · §3.5
  - `nexus/mcp_servers/relationship_graph.py`: tools `get_person`, `get_history`, `open_commitments`; resources `policy://warmth`, `template://brief`. Connects as **`nexus_reader`** (SELECT only).
  - **Done when:** each tool returns data for a known person; a test proves the server's connection is rejected by the database if it tries to write.

---

## Part G: Brief graph (the pre-meeting brief)

- [ ] **G1. Brief template and context packer** 🟢 ⏱ 15 min · §2 assumption 3, §3.4, §3.6
  - `policies/brief_template.md` (procedural memory): five sections (who they are; our history; last discussed; open commitments; coming up) and the noise rules.
  - `nexus/brief/packer.py`: takes retrieval results, keeps **original snippets only**, ranks with thread summaries, enforces a **~9k-token budget**, logs what was trimmed (`context_trimmed` span).
  - Concept: context engineering and context budgeting (Buildr standard).
  - **Done when:** for the 3,000-email person, the packer output stays under budget and logs the trim.

- [ ] **G2. Retrieval nodes (parallel)** 🟢 ⏱ 15 min · §3.4
  - `nexus/brief/graph.py`: `resolve_attendees` (code) → `Send` one branch per external attendee → four **parallel** retrievals: graph facts (incl. `topic`), latest threads (hybrid keyword + vector over `evidence`, entity-first, then rerank), open commitments, upcoming events (via MCP).
  - **Done when:** for a test meeting, all four retrievals return data, visible as parallel spans in Langfuse.

- [ ] **G3. Mask → writer** 🟢 ⏱ 15 min · §3.4 "Grounding"
  - Prompt in `prompts/write_brief.md`, following Anthropic's prompting guidance: role in the system prompt; the evidence **first**, each snippet as `<evidence id="E123" untrusted="true">…</evidence>`; then the template and instructions **last**; explicit permission to write "insufficient evidence"; "use only the evidence; every sentence must list the evidence ids it relies on". Static parts first so they can be prompt-cached.
  - Mask the packed context; `call_model("write", …, schema=Brief)` where every sentence carries its list of evidence ids. Writer has **no tools**; untrusted mail never goes in the system prompt.
  - **Done when:** in `fake` mode a schema-valid brief comes back; in `free` mode a real one does.

- [ ] **G4. Verify, output gate, unmask** 🟢 ⏱ 20 min · §3.4 · DoD 1
  - **Code checks:** every sentence has ≥ 1 cited id, every id was in the context, every placeholder resolves.
  - **Support judge** (`call_model("judge", …)`): does the cited snippet support the sentence?
  - **Routing:** precompute path → one revision if it fails; live path → delete unsupported sentences / "insufficient evidence".
  - **Output gate before unmask:** only placeholders, all in the vault, no links or instructions copied from mail.
  - **Unmask in-region** → store in `brief` with scores (`citation_coverage`, `grounded`, `abstained`).
  - Wall-clock deadline + `recursion_limit` return only verified content.
  - **Done when:** a test with a planted *unsupported* sentence shows it being deleted; a test with an injected link shows the gate blocking it.

- [ ] **G5. Freshness check** 🟢 ⏱ 5 min · §3.4
  - When a stored brief is opened: count interactions newer than `generated_at`; show "N new messages since this brief" (and optionally regenerate the affected sections).
  - **Done when:** after a sync adds a message for that person, the count shows 1.

- [ ] **G6. Precompute job** 🟢 ⏱ 5 min · §3.4 "Latency"
  - `scripts/precompute.py`: for tomorrow's **external** meetings, run lazy tier-2 extraction (D7) for the attendees, then generate and store briefs.
  - **Done when:** after running it, every external meeting tomorrow has a stored brief.

---

## Part H: The read-only web page

- [ ] **H1. FastAPI app** 🟢 ⏱ 15 min · §3.4 "Delivery"
  - `nexus/web/app.py`: `GET /health`, `GET /` (tomorrow's meetings + quiet alerts), `GET /brief/{id}`, `GET /evidence/{id}` (original snippet), `POST /brief` (generate on demand, live path). HTTP basic auth from `.env`.
  - Concept: FastAPI turns the Python functions into HTTP endpoints, so a browser (and later the load test and the deploy health checks) can reach them.
  - **Done when:** `uv run uvicorn nexus.web.app:app` serves all routes locally; requests without the password get 401.

- [ ] **H2. HTML templates** 🟢 ⏱ 15 min
  - Jinja2, one CSS file, single-column, **mobile-friendly**. Brief view with clickable citation markers → original snippet, sender, date. Quiet-alert list with reason strings. Status line: "last synced HH:MM", "N new messages since this brief".
  - **Done when:** it looks right in the browser at phone width (devtools device mode); clicking a citation shows the original email snippet.

---

## Part I: Proof (tests, evaluations, load test, costs)

- [ ] **I1. No-outbound-action tests** 🟢 ⏱ 15 min · §3.5 · DoD 5
  - `tests/test_no_outbound.py`:
    1. **Registry test:** no MCP tool name or description matches a write verb (send, create, update, delete, post, schedule…).
    2. **Trace-scan test:** no non-read tool call in the Langfuse traces of a test run.
    3. **Database test:** the reader role can't write.
    4. **Network test (local version):** an SMTP connect / a Graph `sendMail` request from the app fails. The real egress allow-list is enforced by the AWS security group in Part K (K3, tested in K6).
  - **Done when:** all pass.

- [ ] **I2. PII end-to-end demo** 🟢 ⏱ 10 min · §3.7 · DoD 4
  - `tests/test_pii.py` + `scripts/pii_demo.py`: run a brief, scan every `egress_manifest` payload for canaries and raw names → zero. Negative control: masker off → test fails. Report the masker's miss rate on planted PII.
  - **Done when:** the script prints "0 canaries in N outbound payloads" plus the miss rate, saved to `docs/eval/pii.md`.

- [ ] **I3. Full-corpus backfill run** 🟢 ⏱ (background) · DoD 2
  - Run tier 1 + embeddings on all ~40k (if D5 used a sample). Record time and row counts.
  - **Done when:** `seed_check` shows the full counts; numbers saved to `docs/eval/backfill.md`.

- [ ] **I4. Brief evaluation** 🟢 💳 ⏱ 20 min · DoD 1
  - Switch `MODEL_MODE=paid`. `uv run python -m evals.run --suite briefs` (the C5 harness) runs briefs on three sets:
    - **ordinary** (normal meetings), **awkward** (name collisions, the 3,000-email person, someone with no history), **hostile** (injection emails, malformed mail).
  - Score against `truth.json`: commitments found, topics correct, **unsupported sentences = 0**, citation coverage, abstentions, latency. Push scores to Langfuse.
  - **Done when:** `docs/eval/briefs.md` has the tables. Target: 0 unsupported claims shipped, p95 < 30 s.

- [ ] **I5. Load test** 🟢 💳 ⏱ 15 min · §5.1
  - `scripts/load_test.py` (httpx + asyncio): **6 concurrent** live `POST /brief` requests, repeated (~100 briefs total). Report p50/p95/p99 latency, error rate, total cost. Tag traces `load-test`.
  - **Done when:** results in `docs/eval/load-test.md`.

- [ ] **I6. Measured cost report** 🟢 💳 ⏱ 10 min · §5 · DoD 6
  - From `egress_manifest` + Langfuse: **cost per brief** (measured) and **backfill cost** (tier 1 + embeddings = $0; tier-2 sample measured, then extrapolated to 40k and stated *before* running it), reported **separately**. Update §5 numbers if they differ.
  - **Done when:** `docs/cost-model.md` has measured numbers with price sources and dates.

- [ ] **I7. Prompt experiment** 🟡 💳 ⏱ 10 min · §3.8
  - Writer prompt v1 vs v2 on the same eval set, compared in Langfuse Experiments.
  - **Done when:** the comparison table is in `docs/eval/briefs.md`.

---

## Part J: Documents (the handbook deliverables)

- [ ] **J1. ADR** 🟢 ⏱ 10 min
  - `docs/ADR.md`: copy §2 (assumptions) and §4 (decisions) from `docs/architecture.md`, adding anything that changed during the build.
- [ ] **J2. Cost model + commercial proposal** 🟢 ⏱ 10 min
  - `docs/cost-model.md` (from I6) + proposal: monthly cost normal/peak, price point, margin, break-even (§5.3).
- [ ] **J3. Evaluation report** 🟢 ⏱ 10 min
  - `docs/eval/README.md`: summary of quiet recall/precision, brief grounding, PII, no-outbound, load test.
- [ ] **J4. Runbook** 🟢 ⏱ 10 min
  - `docs/runbook.md`: for each failure in §3.9 (and others found during the build): what breaks, how you know (which span/alert), what it costs, how to roll back. Plus: how to start everything, `seed_check` before the demo, how to restore a paused Supabase project.
- [ ] **J5. README** 🟢 ⏱ 5 min
  - What it is, the architecture diagram, how to run locally in 5 commands, links to docs.
- [ ] **J6. Demo script** 🟡 ⏱ 10 min
  - A 5-minute walkthrough: brief in < 30 s with citations → quiet alerts → PII canary proof → no-outbound tests → kill `list_events` live (§3.9) → Langfuse dashboard.

---

## Part K: Deployment (last)

Each step explains the idea as it goes, because these classes were missed. The setup is the industry standard for a small production service on AWS, chosen for low cost and no long-lived secrets. Verify commands against the current official docs (Docker, AWS, Terraform, GitHub Actions) when doing them.

**Target setup**
```mermaid
flowchart LR
  DEV["git push / PR"] --> GHA["GitHub Actions<br/>CI: lint, types, tests"]
  GHA -- "main, CI green" --> CD["CD job<br/>(GitHub OIDC → AWS role,<br/>no stored AWS keys)"]
  CD --> ECR["Amazon ECR<br/>(image registry)"]
  CD -- "SSM Run Command" --> EC2["EC2 (Terraform-managed)<br/>Docker Compose: caddy + web + sync<br/>no SSH port open"]
  ECR --> EC2
  SSM["SSM Parameter Store<br/>(secrets)"] --> EC2
  EC2 --> SB[("Supabase<br/>(Postgres + pgvector)")]
  EC2 --> OR["OpenRouter"]
  EC2 --> LF["Langfuse Cloud"]
  USER["Partner's phone"] -- "HTTPS" --> EC2
```

- [ ] **K-prep. Cloud database** 🟢 ⏱ 10 min · free
  - Create the Supabase **Free** cloud project (pick the region closest to the planned AWS region). `supabase link` + `supabase db push` to apply the same migrations. Set the two roles' passwords. Load the corpus with the backfill script (or `pg_dump`/restore from local).
  - **Done when:** `seed_check` against the cloud DB shows full counts; a request with the **anon key returns zero rows** (RLS lockdown test, §3.2.1).

- [ ] **K1. Production-ready app settings** 🟢 ⏱ 10 min
  - The FastAPI app from H1 already exists. Add: all settings from environment variables only (pydantic-settings already does this), `/health` (liveness) and `/ready` (checks DB + gateway reachability), JSON logs to stdout, graceful shutdown.
  - **Done when:** `/ready` returns `{"db": "ok", "gateway": "ok"}`.

- [ ] **K2. Dockerfile and Compose** 🟢 ⏱ 25 min
  - Concepts: a **Dockerfile** is the recipe; an **image** is the built, versioned result; a **container** is a running copy of an image. **Compose** runs several containers together from one file.
  - `Dockerfile`, **multi-stage**: a builder stage runs `uv sync --frozen --no-dev`; the final stage is `python:3.12-slim` with only the virtualenv and code, the bge-small model and spaCy model baked in (fast start, no downloads at runtime), runs as a **non-root** user, has a `HEALTHCHECK`. `.dockerignore` excludes `.env`, `data/`, `.venv/`, `.git/`.
  - `compose.yaml`: `web` (FastAPI), `sync` (15-min sync loop + nightly quiet scan + evening precompute, same image, different command), `caddy` (reverse proxy, HTTPS). MCP servers run as stdio subprocesses of the app (no extra containers needed). Restart policy `unless-stopped`.
  - Scan the image: `docker scout cves` (or Trivy).
  - **Done when:** `docker compose up` serves the page at `https://localhost` against the cloud Supabase, and the image has no critical CVEs.

- [ ] **K3. Infrastructure as code (Terraform)** 🟢 💳 ⏱ 40 min
  - Concept: **Terraform** describes cloud resources in code (`infra/*.tf`), so the whole environment can be created, reviewed in a PR, and destroyed with one command instead of console clicks. This is the industry norm.
  - `infra/` defines:
    - **ECR repository** (image registry) with scan-on-push and a lifecycle rule keeping the last 10 images.
    - **EC2 instance** (Amazon Linux 2023 or Ubuntu LTS, `t3.small` or `t4g.small`, ~2 GB RAM) with a **user-data** script that installs Docker + Compose, and an **Elastic IP** (fixed public address).
    - **Security group:** inbound **443 and 80 only** (80 just redirects to HTTPS). **No port 22**: shell access is via **SSM Session Manager**. Outbound: 443 (OpenRouter, Langfuse, ECR) and the Supabase pooler port; this is the network half of the egress allow-list (§3.5).
    - **IAM instance role:** `AmazonSSMManagedInstanceCore` + read-only ECR pull + read of `/nexus/*` SSM parameters. Nothing else.
    - **SSM Parameter Store** `SecureString` entries for secrets (`OPENROUTER_API_KEY`, DB URLs, Langfuse keys, web password). Values are set with the CLI, never written in `.tf` files or git.
    - **GitHub OIDC provider + deploy role** that only this repo's `main` branch can assume (push to ECR, send SSM commands to this instance).
    - **AWS Budget** alert at $10.
  - State: local state file for the capstone (git-ignored); the standard next step is an S3 backend with locking.
  - **Done when:** `terraform plan` is clean, `terraform apply` creates everything, and `aws ssm start-session --target <instance-id>` opens a shell on the server.

- [ ] **K4. First manual deploy** 🟢 💳 ⏱ 20 min
  - Build and push: `docker build -t <ecr-uri>:<git-sha> .` → `aws ecr get-login-password | docker login …` → `docker push`.
  - On the server (via SSM): a small `deploy.sh` (kept in the repo, copied by user-data) pulls secrets from Parameter Store into the environment, `docker compose pull`, `docker compose up -d`, then checks `/ready`.
  - **Done when:** `https://<elastic-ip or domain>/` shows the login prompt and the brief page from your phone.

- [ ] **K5. HTTPS** 🟢 ⏱ 10 min
  - Caddy obtains and renews certificates automatically when given a domain name. Use a domain you own, or a free hostname that resolves to the Elastic IP (e.g. an `sslip.io`-style name). Basic auth stays on top.
  - **Done when:** the browser shows a valid padlock.

- [ ] **K6. Egress allow-list test in production** 🟡 ⏱ 10 min · §3.5 · DoD 5
  - Run `tests/test_no_outbound.py::test_network` inside the `web` container on EC2: SMTP (25/465/587) and `graph.microsoft.com` must fail, OpenRouter and Supabase must succeed.
  - **Done when:** the test passes on the server; output saved to `docs/eval/no-outbound.md`.

- [ ] **K7. Continuous deployment (GitHub Actions)** 🟢 ⏱ 25 min
  - Concept: **CD** (continuous delivery/deployment) = every change merged to `main` that passes CI is built and shipped automatically. **OIDC** lets GitHub prove its identity to AWS and get short-lived credentials, so no AWS keys are stored in GitHub.
  - `.github/workflows/deploy.yml`: on push to `main` after CI passes → `aws-actions/configure-aws-credentials` (OIDC role from K3) → build → tag with git SHA → push to ECR → `aws ssm send-command` runs `deploy.sh <sha>` on the instance → poll `/ready` → fail the job if unhealthy.
  - **Rollback:** re-run `deploy.sh <previous-sha>` (documented in the runbook).
  - **Done when:** a small change merged to `main` appears on the live site with no manual steps, and a rollback to the previous SHA works.

- [ ] **K8. Pre-demo check** 🟢 ⏱ 5 min
  - The day before: `seed_check` against the cloud DB (restore if paused), run `precompute`, open the site on your phone, check the Langfuse dashboard, check OpenRouter credit and the AWS budget.

**Scale-up path (ADR, not built):** move the same image to **ECS Fargate behind an Application Load Balancer** when there's more than one instance or a need for zero-downtime deploys. Not chosen for the capstone because the load balancer alone adds a fixed monthly cost and one small instance comfortably serves 6 partners.

---

## After the capstone
 (not part of this build)

From §7 of the architecture: Microsoft Graph backend for `mail-calendar` (Outlook, delta queries), a `meeting-notes` MCP server (Zoom / note-taker transcripts), a to-do app as a read-only commitments source, switching the gateway from OpenRouter to a direct in-region endpoint, and any write action only as a draft-only tool behind a LangGraph `interrupt()`.

---

## Progress log

One line per finished step: date, step id, what was built, anything that changed.

| Date | Step | Notes |
|---|---|---|
| 2026-11-27 | — | Plan written. Architecture updated to v2.2 (To-Fix items 1–4 applied, OpenRouter gateway). |
| 2026-11-27 | — | Paths updated for the standalone repo `~/Projects/nexus-app` (architecture at `docs/architecture.md`, requirements in `docs/client/`). |
| 2026-11-27 | — | Plan revised to industry + Anthropic standards: src layout, ruff/pyright/pre-commit, CLAUDE.md, CI from day one (B7), evals before prompts (C5), XML-structured versioned prompts, Terraform + ECR + EC2 via SSM + GitHub OIDC CD (Part K). |
