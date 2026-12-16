# Reliable AI Agents Cookbook

**What breaks. Why it breaks. How to fix it.**

Runnable examples of how AI agents fail — a double-booked patient,
money moved from a frozen account, a forecast that misses the festival
— with the deterministic control for each failure, and measurements
before and after. Mock data by default; a live model is optional where
a recipe supports one.

These are small, readable reference implementations of individual
controls, not a production system. Numbers below are from the stated
mock/benchmark runs, not guarantees for other workloads.

## Quick start

```bash
git clone https://github.com/balasaikunapareddi/ai-agent-cookbook.git
cd ai-agent-cookbook/advanced/deja-vu-agent
python3 demo.py
```

No dependencies, no key, no network for this demo. It shows a retry
after a lost response double-booking and double-charging without
idempotency keys, then replaying the stored result with them.
Other recipes in this repo follow the same `python3 demo.py` pattern;
standalone linked repos have their own setup in their READMEs.

## Start here

1. **Prevent duplicate actions** — retries, idempotency, replay:
   [advanced/deja-vu-agent](advanced/deja-vu-agent) in this repo, and
   [agent-idempotency-kit](https://github.com/balasaikunapareddi/agent-idempotency-kit).
   Scope: deduplication for calls carrying the same idempotency key
   against the included ledger — not a general exactly-once guarantee
   across external systems.
2. **Control what agents can do** — authorization and policy:
   [agent-identity-lab](https://github.com/balasaikunapareddi/agent-identity-lab)
   (scoped agent identity vs. a borrowed human token) and
   [agent-tool-firewall](https://github.com/balasaikunapareddi/agent-tool-firewall)
   (least-privilege tool scopes and approval gates).
3. **Test agent behavior** — evaluation and regression:
   [agent-eval-harness](https://github.com/balasaikunapareddi/agent-eval-harness)
   and [voice-agent-eval-lab](https://github.com/balasaikunapareddi/voice-agent-eval-lab).

## Latest production edge cases

| Edge case | What breaks | Solution & evidence |
| :--- | :--- | :--- |
| The scanner finds it. Nobody can prove the fix was safe. | AI fixers patch eagerly and leave no audit trail; unsafe fixes ship silently. | [vulnerability-remediation-harness](https://github.com/balasaikunapareddi/vulnerability-remediation-harness) — open-source harness: Python + JavaScript/TypeScript + Java, 27 rules, auto-fixes only the narrow exact-context findings it is designed to handle, abstains with a reason on the rest; guided fixes go to one model and are graded by a different model (GPT/Claude/Gemini), deterministic gate decides, evidence receipt for every decision. **94/94** tests, **56/56** benchmark. |
| The transcript looks perfect. The call doesn't. | Text-only evaluation misses problems in the actual conversation. | [voice-agent-eval-lab](https://github.com/balasaikunapareddi/voice-agent-eval-lab) — transcript grading caught **0/5** defects in every category; hearing the call caught the timing failures. |
| An agent inherits someone else's permissions. | An unsafe instruction becomes an authorized action. | [agent-identity-lab](https://github.com/balasaikunapareddi/agent-identity-lab) — in its 36-case benchmark, borrowed human token: **36/36** attacks succeeded; agent identity with scoped grants: **0/36**, and the benchmark's legitimate tasks completed. |
| An agent keeps spending while it works. | Budget checks come too late — checking is not reserving. | [agent-budget-controller](https://github.com/balasaikunapareddi/agent-budget-controller) — three workers on a shared $5 spent **$6.00**; reservation held at **$4.90** with no overspend in the reported 225 runs. |
| The forecast knows the past but misses what's coming. | History alone misses external events. | [context-aware-forecasting](https://github.com/balasaikunapareddi/context-aware-forecasting) — realistic context notes cut error; wrong notes made it worse. Context is data, and bad context is poison. |
| A claim is denied by a math error nobody checked. | A $25 copay defect flows straight into a denial. | [agent-eligibility-claims](https://github.com/balasaikunapareddi/agent-eligibility-claims) — deterministic tools, idempotent submissions, every figure traceable. |
| An agent calls a tool it shouldn't. | Model instructions alone cannot enforce access boundaries. | [agent-tool-firewall](https://github.com/balasaikunapareddi/agent-tool-firewall) — least-privilege scopes, approval gates, full audit trail. Featured in QA Weekly. |


## 🌐 Local web UI

Recipes in this repo also run in a local web UI with mock data:

```bash
pip install -r web/requirements.txt
uvicorn web.app:app --reload        # http://127.0.0.1:8000
```

## 📂 Browse all recipes

### 🌱 Starter

*Small, single-purpose recipes. The fastest way to see a pattern work.*

- [starter/mcp-vs-utcp](starter/mcp-vs-utcp) — Do you need a server in front of every API? One orders API, two paths: direct calls let a $10,000 refund sail through, a thin policy gateway stops it.
- [starter/ask-your-csv](starter/ask-your-csv) — Plain-English questions over a spreadsheet: totals, averages, top N, filters — answered by a deterministic planner, no model required.
- [starter/linkedin-post-to-code](starter/linkedin-post-to-code) — Paste a LinkedIn-style AI post, get back a runnable code sketch and a test outline. The post-to-code loop in miniature.
- [starter/meeting-brief-agent](starter/meeting-brief-agent) — Paste a meeting invite, walk in prepared: purpose, who's there, agenda, questions to ask — and what's missing, flagged honestly instead of invented.

### 🚀 Advanced

*Larger patterns. Some live here in the cookbook; the rest are
standalone repos linked below — the cookbook never duplicates one
of those. Treat them as reference implementations to adapt and
test in your own environment, not drop-in production systems.*

**In the cookbook:**

- [advanced/prior-auth-agent](advanced/prior-auth-agent) — A prior
  authorization request tracker: a deterministic state machine that
  holds state across days of waiting and resumes exactly where it
  left off, designed to avoid re-asking for a document or guessing at
  a clinical detail. 4 mock cases, 13 tests.
- [advanced/deja-vu-agent](advanced/deja-vu-agent) — Deja Vu Agent:
  idempotent tool execution for keyed calls — idempotency keys plus a
  replayable ledger, so a retry with the same key after a lost
  response replays the stored result instead of re-running the tool
  in this demo. Includes the broken path for contrast. 11 tests.

**Standalone repos:**

Healthcare:

- [agent-appointment-scheduler](https://github.com/balasaikunapareddi/agent-appointment-scheduler) — Scheduling agent example: live CMS NPI Registry search, FastAPI system of record, policy-as-code guardrails, deterministic crisis screen.
- [agent-eligibility-claims](https://github.com/balasaikunapareddi/agent-eligibility-claims) — Healthcare eligibility and claims agent: four deterministic MCP tools, idempotent submissions, cost estimates from pure Python.
- [agent-clinical-inference](https://github.com/balasaikunapareddi/agent-clinical-inference) — Seven-agent clinical data pipeline (arXiv:2507.18115): deterministic state machine, local PII anonymizer, interpretable predictions on synthetic data. Research demo, not for clinical use.
- [agent-pubmed-research](https://github.com/balasaikunapareddi/agent-pubmed-research) — Healthcare research agent (LangGraph + LiteLLM): answers research questions from PubMed abstracts under a code-enforced budget of 3 searches per question, then verifies its own summary two ways — a deterministic provenance check that flags any cited PMID whose abstract was never retrieved in the run, and a claim-level grounding check that labels each claim in the summary supported, weak, or unsupported against the abstract it cites.
- [agent-differential-diagnosis](https://github.com/balasaikunapareddi/agent-differential-diagnosis) — Adaptive clinical interview agent (Pydantic AI): asks follow-up questions one at a time, each chosen by expected information gain over a deterministic naive-Bayes engine, until it can report the most likely condition with honest confidence, a triage level, and the medical specialty that handles it. Two selectable knowledge bases, never merged: DDXPlus (49 conditions; measured on 200 held-out patients: top-1 84.5%, specialty-routing 84.5%, avg 2.3 questions) and SymCat (801 conditions, all specialty-mapped; synthetic benchmark: top-1 22.6%, specialty-routing 44.0%). A deterministic crisis layer, scope lock and prompt-injection defense sit in front of the LLM.

Agent patterns:

- [agent-support-resolution](https://github.com/balasaikunapareddi/agent-support-resolution) — Support tickets resolved behind policy-as-code: classify → retrieve → draft → confidence gate → human approval queue, with a full audit trail. Risky replies are routed to human approval instead of auto-sending in this design.
- [agent-research-pipeline](https://github.com/balasaikunapareddi/agent-research-pipeline) — Multi-agent research with a fact-check gate: a planner fans out to parallel researchers, every claim is verified against its source before the writer cites it. Checkpointed, resumable, cost-ledgered.
- [agent-code-review](https://github.com/balasaikunapareddi/agent-code-review) — PR review that is measured, not vibed: deterministic static checks plus structured LLM review with severity and confidence, scored on seeded bugs (recall/precision).
- [agent-policy-gateway](https://github.com/balasaikunapareddi/agent-policy-gateway) — The MCP vs UTCP gateway, generalized: declarative rules, money-transfer caps, deny-lists, role checks, full audit log.
- [agent-idempotency-kit](https://github.com/balasaikunapareddi/agent-idempotency-kit) — Idempotent tool execution: a repeat call with the same key replays the stored result instead of re-running, with a replayable ledger.
- [agent-model-router](https://github.com/balasaikunapareddi/agent-model-router) — Routes each task to a lower-cost model from its configured tiers, escalates when the quality gate fails, and ledgers the cost against an always-big-model baseline.
- [agent-prompt-versioning](https://github.com/balasaikunapareddi/agent-prompt-versioning) — System prompts under version control: every change is eval-scored before promotion, and regressions roll back automatically with a changelog entry.
- [agent-memory](https://github.com/balasaikunapareddi/agent-memory) — Agent memory end to end: session and long-term memory across restarts, learned preferences, and context compaction that keeps the facts.
- [agent-email-triage](https://github.com/balasaikunapareddi/agent-email-triage) — Inbox triage with a deadline-aware priority queue and draft replies that the agent does not send — a human sends.
- [agent-red-team-tester](https://github.com/balasaikunapareddi/agent-red-team-tester) — Attacker/target/judge red-teaming: prompt injections and jailbreaks scored per category, with a hardening checklist.
- [agent-interview-prep](https://github.com/balasaikunapareddi/agent-interview-prep) — Resume plus job description → gap analysis backed by resume evidence, mapped questions, a scored mock interview, and a study plan.
- [agent-data-simulator](https://github.com/balasaikunapareddi/agent-data-simulator) — Generates messy, realistic enterprise data (retry duplicates, unit changes, NULLs, legacy keys) plus a benchmark with gold answers, so you can test agents against data that fights back. Live Gemini: 9/10, zero traps.
- [agent-eval-harness](https://github.com/balasaikunapareddi/agent-eval-harness) — Regression tests for agent configs: declarative YAML scenarios, every run fingerprinted (prompt + tool schemas), a command diffs two runs and lists the regressions it detects. CI gate included.
- [agent-tool-firewall](https://github.com/balasaikunapareddi/agent-tool-firewall) — Tool-permission firewall for agents: least-privilege scopes, credential isolation, approval gates, sandboxed execution, and a full audit trail. Demo blocks 5/5 prompt-injected attacks that succeed without it.
- [agent-bug-hunter](https://github.com/balasaikunapareddi/agent-bug-hunter) — Security-audit agent for your own web apps: ten deterministic, passive OWASP/CWE checks (headers, cookie flags, CORS, TLS, exposed files by status only, version disclosure) plus 24 original defensive detection/remediation skills; an LLM only triages findings into a prioritized fix list, validated against the scanner's finding IDs. Refuses to run without an explicit --authorized ownership attestation.
- [agent-self-learning](https://github.com/balasaikunapareddi/agent-self-learning) — Self-improving support agent: grades its own replies, extracts lessons into a store with helped/hurt accounting, and retrieves them next time. Memory-only learning — no self-modifying code.
- [agent-mcp-apps](https://github.com/balasaikunapareddi/agent-mcp-apps) — Clinic booking agent delivered as an MCP server with MCP Apps interactive UI: slot picker, intake form, approval card, patient details bound server-side so they are not passed to the model in this design.
- [mcp-2-vs-1](https://github.com/balasaikunapareddi/mcp-2-vs-1) — A measured comparison of MCP Python SDK 1.x and 2.x across four configurations (legacy stateful, legacy stateless, modern SDK on the legacy protocol, modern 2026-07-28 protocol): the same tool server benchmarked for handshake overhead, session and restart behavior, cross-instance interactive refund continuation, list caching, header-based gateway routing, and mixed-version clients — including the finding that legacy stateless mode's interactive elicitation never delivers its result.
- [agent-app-verifier](https://github.com/balasaikunapareddi/agent-app-verifier) — Agent-native app verification in the spirit of Expo Exact: an LLM agent builds a todo app from a declarative spec, then drives it through ten operations (tree, screenshot, tap, type, state, layout, logs, clock, prefer, perf) — seeing it and running scripted tests, including a virtual-clock jump, until it passes.
- [agent-fast-decider](https://github.com/balasaikunapareddi/agent-fast-decider) — System-1/System-2 ticket triage in the spirit of Strands Decider v2: a fast decision layer routes, flags urgency, and scores frustration in ~0.04 ms per decision with calibrated confidence; only decisions under 0.9 escalate to the big LLM.
- [agent-voice-pipeline](https://github.com/balasaikunapareddi/agent-voice-pipeline) — Modular voice-agent pipeline in the spirit of HuggingFace speech-to-speech: swappable VAD, speech-to-text, LLM, and text-to-speech stages in their own threads connected by queues, with an OpenAI Realtime-compatible server. The STT stage stands alone — see its README for how to run it.
- [agent-resolution-workflow](https://github.com/balasaikunapareddi/agent-resolution-workflow) — Customer resolution agent in the spirit of the n8n demo: a Google ADK multi-agent (coordinator + order and policy sub-agents) checks policies and orders, then a deterministic Process Resolution Request workflow validates the resolution and writes a pending_review record — it does not issue refunds or ship replacements.
- [agentic-ai-training](https://github.com/balasaikunapareddi/agentic-ai-training) — Hands-on Agentic AI training built as a 3-day course from real portfolio agents: day-wise labs from a basic tool-using agent and RAG, through multi-agent research and planning, to a FastAPI deployment example — see each lab's README for its run command.
- [agent-eval-levels](https://github.com/balasaikunapareddi/agent-eval-levels) — Three-level agent evaluation that explains why a session failed: outcome, response, and tool scores with a diagnosis naming the failing level — the wrong tool with a plausible result can no longer hide behind a polite reply.
- [agent-assistant-memory](https://github.com/balasaikunapareddi/agent-assistant-memory) — How an AI assistant maintains memory and sessions: a durable memory store with provenance and corrections, multi-session continuity, and LLM compaction that keeps long conversations inside a token budget.
- [agent-governance](https://github.com/balasaikunapareddi/agent-governance) — Governed agent with five controls enforced in code — trusted data with provenance, least-privilege access, output guardrails, human approval for high-impact actions, and a full audit log — plus runtime checks, escalation, and rollback.
- [prior-auth-api](https://github.com/balasaikunapareddi/prior-auth-api) — Prior authorization API in the spirit of Oxbridge Health's hiring take-home: FastAPI + SQLAlchemy + PostgreSQL; offices submit requests with full validation (every error at once, each with a fix), reviewers claim and decide procedure-by-procedure from a queue, members see approvals only, and every step lands in an immutable audit trail.
- [agent-rag-ingestion](https://github.com/balasaikunapareddi/agent-rag-ingestion) — Local, open mirror of Google's Agent Retrieval: one-call RAG ingestion (parse, segment, embed, store) and one-call hybrid search returning cited answers — page ranges for documents, timestamps for video — with every knob the managed service hides (chunk size, segmentation, embedding model, hybrid weights, reranking) visible and configurable, plus an eval that shows what the knobs do.
- [agent-prior-auth](https://github.com/balasaikunapareddi/agent-prior-auth) — The agentic layer over prior-auth-api: a Google ADK multi-agent team (intake, coverage, review assistant, member explainer, audit) around the deterministic API. Agents turn messy faxes into submissions and prepare recommendations; humans decide — no agent can approve or deny — and every agent step lands in a hash-chained activity log.
- [agent-evo-ontology](https://github.com/balasaikunapareddi/agent-evo-ontology) — A versioned, evolving ontology layer over MCP for text-to-SQL, mirroring EvoOntology: the agent never sees the raw schema, and ontology edits ship only when a paired McNemar-gated evaluation beats the parent version, with newly-won questions flagged for gold-query review.
- [agent-graph-rag](https://github.com/balasaikunapareddi/agent-graph-rag) — GraphRAG in the spirit of Docling Graph: documents become validated Pydantic entities in a directed knowledge graph with provenance to chunk and page, so multi-hop questions are answered by traversal — with a plain chunk-RAG baseline on the same questions to show the difference (stub demo 5/5 vs 0/5).
- [agent-a2ui](https://github.com/balasaikunapareddi/agent-a2ui) — A clinic booking agent on A2UI 1.0 (Google's Agent-to-UI protocol): instead of chat text it emits catalog-constrained interactive surfaces (slot picker, intake form, approval card), rendered server-side, with patient PII bound at render time so it is not passed to the model in this design — booking waits for patient confirmation.
- [agent-persistent](https://github.com/balasaikunapareddi/agent-persistent) — A local, always-on persistent agent (LangGraph + LiteLLM): goals live in SQLite and survive restarts, a heartbeat tick works the most due goal and the agent schedules its own next check-in, markdown playbooks guide the work, a nightly "dreaming" pass consolidates memory (dedupe + supersede, nothing deleted), and watch mode speaks up only when it can help — notifications go to a local outbox rather than being sent.
- [agent-cache-lab](https://github.com/balasaikunapareddi/agent-cache-lab) — A hands-on lab for the six places to cache in an AI agent system — exact response, semantic, embedding/retrieval, tool-result, prompt-prefix and KV prefix cache. Every layer ships its failure mode (wrong, stale, or another tenant's answer) as a runnable test plus the guard that prevents it, wrapped around a small LiteLLM support agent with a savings ledger that shows what each layer actually skipped.
- *State-machine booking (pattern, no link)* — A booking agent where the flow lives in a deterministic state machine, not in the prompt: typed tools, an adapter layer for chained legacy APIs, and a structured UI envelope. The private reference build stays private; the pattern is what the starter recipes teach.

## 📚 Go deeper — the foundations underneath the recipes

The cookbook teaches agents by building them. The curriculum below
teaches the foundations underneath them, from scratch. It is not a
cookbook recipe, and it is not copied in here — it lives in its own
fork, so the credit stays with its author and his updates can be
pulled in.

- [ai-engineering-from-scratch](https://github.com/balasaikunapareddi/ai-engineering-from-scratch) — My fork of Rohit Ghumare's [ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) (MIT licensed, 542 lessons across 20 phases, ~80K stars): math foundations through transformers, RAG, agents, and MCP, in Python/TypeScript/Rust/Julia/Go. Every lesson follows "here's the problem → build the small version from scratch → here's where production tools do the same thing."

Two pairings worth reading side by side:

- Their **Project 03 · Tool Call Firewall** (Rust: role checks and approval receipts) ↔ my applied version, [agent-tool-firewall](https://github.com/balasaikunapareddi/agent-tool-firewall) — the from-scratch lesson next to the applied pattern.
- Their **Project 01 · Retrieval Evaluation Lab** (ranking metrics and regression checks) ↔ my [agent-eval-harness](https://github.com/balasaikunapareddi/agent-eval-harness) — the same evaluation problem, built from scratch vs. built as a regression-test harness.

For the applied, lab-based counterpart, see [agentic-ai-training](https://github.com/balasaikunapareddi/agentic-ai-training) above — day-wise labs built from real portfolio agents, rather than fundamentals.

### Coming soon

`always-on/` · `mcp/` · `rag/` · `voice/` · `agent-skills/` — folders
are open, new edge cases land as they are measured.

## How a recipe is built

Every recipe in this cookbook meets the same bar:

1. **Simple to run.** Recipes in this repo use `python3 demo.py` from the recipe folder; standalone repos document their own setup.
2. **Mock data, no paid key.** The demo works offline. A live model
   is always optional, via `GEMINI_API_KEY` and `--live`.
3. **Tests cover the stated behavior.** `python3 -m pytest -q` in the recipe
   folder (needs pytest: `pip install pytest`).
4. **Small and readable.** One idea per recipe, dependency-light,
   Python 3.10+.

Run the whole suite from the repo root:

```bash
make test        # every recipe's tests
make demo-mcp    # MCP vs UTCP side-by-side
make demo-csv    # ask-your-CSV
make demo-post   # LinkedIn post → code
make demo-brief  # meeting brief agent
make demo-prior-auth  # prior-auth tracker
make demo-deja-vu     # Deja Vu Agent (idempotent tools)
make web              # cookbook web UI on http://127.0.0.1:8000
```

## Why this cookbook

Most agent collections show you a demo. This one shows you the
decision: where the logic lives (in code, not the prompt), what the
model may and may not decide, and what breaks when the guardrail is
missing. The starter recipes teach one pattern each; the advanced
repos show the same patterns in larger examples.

## License

Apache-2.0.
