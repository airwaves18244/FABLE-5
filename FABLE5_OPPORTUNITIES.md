# Claude Fable 5 — Top Opportunities

What Anthropic's Claude Fable 5 can offer for **research**, **app development**, **engineering tasks**, and **market trading**.

> **Ready-to-use workflows:** each domain below has a full reusable workflow — spec template, harness config, phased flow, TODO checklist, quality gates, and failure-mode playbook — in [`workflows/`](workflows/README.md). Start with the [universal harness](workflows/00-universal-harness.md).

---

## What Fable 5 is

| Property | Value |
|---|---|
| Model ID | `claude-fable-5` |
| Tier | Mythos-class — Anthropic's most capable widely released model, above the Opus tier (first model of the Claude 5 family) |
| Context window | 1,000,000 tokens (the maximum is also the default) |
| Max output | 128,000 tokens per request |
| Pricing | $10 / $50 per million input/output tokens |
| Thinking | Always on (adaptive) — the model decides when and how deeply to reason; depth is tuned with `output_config.effort` (`low` → `max`) |
| Turn length | Single requests on hard tasks can run **many minutes** of autonomous work |
| Vision | High-resolution (up to 2576 px long edge); trained to handle dense, blurry, rotated, or degraded images using crop/bash tools |
| Safety | Classifiers may decline research-biology and most cybersecurity requests (`stop_reason: "refusal"`); API code should opt into automatic fallback to Claude Opus 4.8 |
| Data retention | Requires 30-day retention — not available under zero-data-retention configurations |

Fable 5's gains are largest on work **above** what prior models could do: long-horizon autonomous runs, first-shot implementations of well-specified systems, end-to-end enterprise deliverables, and navigating ambiguity. Anthropic's guidance: give it your hardest unsolved problems first.

---

## 1. Research

- **Whole-corpus synthesis.** The 1M-token context holds entire literatures, filing sets, or codebases in a single conversation — cross-document comparison and synthesis without chunking pipelines.
- **Deep autonomous investigation.** Many-minute reasoning turns let it gather context, form hypotheses, and self-verify within one request instead of being driven step-by-step.
- **Parallel sub-agent fan-out.** Reliably delegates independent research threads to sub-agents that communicate back asynchronously — survey N sources or test N hypotheses concurrently.
- **Tool-driven pipelines.** Server-side web search/fetch (with dynamic result filtering) plus a code-execution sandbox (pandas, scipy, scikit-learn, matplotlib pre-installed) for data analysis, statistics, and visualization in the loop.
- **Rubric-graded Outcomes (Managed Agents).** Define "done" as a gradeable rubric; an independent grader iterates the work (draft → grade → revise) until it passes — turning open-ended research into checkable deliverables.
- **Persistent memory.** File-based memory and memory stores let a research agent accumulate findings across sessions instead of starting cold.

**Boundary:** research biology and most offensive cybersecurity content are out of scope by design; benign adjacent work (life sciences, defensive security) can occasionally trigger false positives — hence the fallback pattern below.

---

## 2. App development

**Building applications *on* Fable 5 (Claude API):**

- Tool use / function calling with strict schemas, structured outputs (guaranteed-valid JSON), and MCP connectors to third-party services.
- **Managed Agents:** Anthropic hosts the agent loop and a sandboxed container per session (bash, file ops, code execution, GitHub repo mounts, vault-held credentials) — production agents without building the orchestration layer.
- Prompt caching, batch processing (50% cost), compaction for effectively unbounded conversations, and 1M context for retrieval-light architectures.

**Using Fable 5 *as* the developer:**

- **Long-horizon coding.** State-of-the-art on complex refactors and overnight coding runs that complete without human correction — best results from a full task specification up front at high effort.
- **First-shot builds.** Well-specified systems implemented end-to-end in one pass.
- **Code review & debugging.** Stronger real-bug finding with clearer explanations; one-shot fixes where prior models needed iterations; correctly distinguishes intermittent flakes from real fixes. (Security-focused vulnerability analysis is excluded by the cyber classifiers.)
- **Migrations.** Large codebase migrations and repository-history archaeology across the 1M context.

---

## 3. Solving engineering tasks

- **Autonomous execution.** Multi-hour engineering tasks (build + verify + document) run with minimal supervision; the model builds its own self-verification harness and runs it on a cadence.
- **Enterprise deliverables.** Financial models, spreadsheets, slide decks, and documents via Agent Skills (`xlsx`, `docx`, `pptx`, `pdf`) — it visually verifies its own output (e.g., checks the rendered slide layout).
- **Data & simulation work.** Code-execution sandbox for numerical analysis, optimization, and plotting; container reuse preserves state across requests.
- **Vision on real-world artifacts.** Reads dense schematics, degraded scans, screenshots, and charts, with pixel-accurate coordinates — useful for document digitization, QA on rendered output, and computer-use automation.
- **Organizational memory.** Writes and consults notes/lessons files across sessions, so recurring engineering workflows improve over time.
- **Delegation at scale.** Coordinator + sub-agent patterns (up to 20 roster agents in Managed Agents) for fanning work across independent components.

---

## 4. Market trading

**Be realistic here:** Fable 5 does **not** predict markets, and its deliberate, minutes-long turns make it unsuitable for live or low-latency execution. Do not wire it into an order path. The genuine opportunities are the **analysis and tooling layer**:

- **Filings & transcript synthesis.** 10-Ks, 10-Qs, earnings-call transcripts, and prospectuses analyzed whole at 1M-token scale — cross-quarter and cross-company comparison in one context.
- **Structured extraction.** Financials, guidance, covenants, and risk factors pulled into schema-validated JSON (structured outputs) for downstream quant pipelines.
- **Backtesting & pipeline code.** Writing, running, and iterating backtest code, data-cleaning pipelines, and factor analysis in the code-execution sandbox — the model can execute and debug its own analysis.
- **Automated research reports.** Scheduled deployments (cron-fired agent sessions) producing recurring market/portfolio research with charts and spreadsheets as artifacts.
- **News & sentiment synthesis.** Web-search-driven monitoring and summarization of events relevant to a watchlist.

**Caveats:** it has no live market data (feeds must come in via tools/MCP), output is research assistance — not financial advice — and any signal it produces needs the same out-of-sample validation you'd demand of any research process.

---

## Practical notes

- **When to use Opus 4.8 instead:** Fable 5 costs 2× Opus 4.8 ($10/$50 vs $5/$25). The pattern that pays: Fable 5 for the hardest reasoning/agentic steps, Opus 4.8 / Sonnet 5 / Haiku 4.5 for routine volume.
- **Fallbacks by default:** API code targeting `claude-fable-5` should include the server-side fallback (`betas: ["server-side-fallback-2026-06-01"]`, `fallbacks: [{"model": "claude-opus-4-8"}]`) so a classifier decline is transparently re-served by Opus 4.8 in the same call.
- **API differences to know:** omit the `thinking` parameter entirely (always on; explicit `disabled` returns a 400); no `temperature`/`top_p`/`top_k`; no assistant prefill; check `stop_reason` before reading `content`; plan for long turns with streaming and progress UX.
- **Prompting:** prompts written for prior models are often too prescriptive — state the goal and constraints rather than enumerating steps, and give the full spec up front.
