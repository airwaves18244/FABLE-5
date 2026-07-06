# 00 — Universal Harness

The shared foundation every domain workflow builds on. Read once; reference forever.

---

## 1. Spec template (fill before any model call)

Copy this block into every new task. A task with blank fields is not ready to run.

```markdown
## Task Spec
- **Goal (one sentence):**            <what done looks like, stated as an outcome>
- **Why / who for:**                  <intent behind the request — Fable 5 performs better knowing it>
- **Inputs:**                         <files, repos, URLs, datasets, credentials — enumerated>
- **Done-criteria (checkable):**      <objective, independently gradeable checks — not "looks good">
- **Boundaries (must NOT do):**       <files not to touch, actions not to take, scope not to expand>
- **Effort / budget:**                <effort level; optional task_budget in tokens; wall-clock ceiling>
- **Deliverables:**                   <exact artifacts: report.md, model.xlsx, PR, dataset, ...>
- **Verification method:**            <how the done-criteria get checked: tests, rubric, verifier sub-agent>
```

**Done-criteria discipline:** write them like a grader would score them. "CSV has a numeric `price` column for every SKU" — yes. "Data looks good" — no.

---

## 2. Request configuration (the harness proper)

The canonical Fable 5 request. Every domain workflow starts from this and adds tools.

```python
import anthropic

client = anthropic.Anthropic()

def fable5_request(messages, tools=None, effort="high", max_tokens=64000, system=None):
    """Canonical Fable 5 call: streaming, fallbacks, effort control."""
    with client.beta.messages.stream(
        model="claude-fable-5",
        max_tokens=max_tokens,                          # stream anything > ~16K
        # NOTE: no `thinking` param — always on for Fable 5; explicit config 400s
        # NOTE: no temperature/top_p/top_k — removed; steer with prompting
        output_config={"effort": effort},               # low | medium | high | xhigh | max
        betas=["server-side-fallback-2026-06-01"],
        fallbacks=[{"model": "claude-opus-4-8"}],       # classifier decline → auto re-serve
        system=system,
        tools=tools or [],
        messages=messages,
    ) as stream:
        response = stream.get_final_message()

    if response.stop_reason == "refusal":               # whole chain refused
        raise RuntimeError(f"Refused: {response.stop_details}")
    return response
```

**Config decision table:**

| Knob | Default | When to change |
|---|---|---|
| `effort` | `high` | `xhigh` for hardest coding/agentic steps; `medium`/`low` for routine sub-steps and sub-agents; sweep on your own evals — higher effort up front often *lowers* total cost |
| `max_tokens` | 64000 (streaming) | Up to 128000 for long deliverables; ~16000 for non-streaming utility calls |
| `task_budget` | unset | Multi-step agentic loops where cumulative spend must be bounded: `output_config={"effort": ..., "task_budget": {"type": "tokens", "total": N}}` + `betas += ["task-budgets-2026-03-13"]` (min 20,000) |
| `thinking.display` | omitted | `{"type": "adaptive", "display": "summarized"}` only if reasoning is surfaced to users |
| Model | `claude-fable-5` | Drop to `claude-opus-4-8` / `claude-sonnet-5` / `claude-haiku-4-5` for volume/routine steps — 2× price difference vs Opus |

**Standard tool palette** (add per workflow):

```python
WEB_TOOLS  = [{"type": "web_search_20260209", "name": "web_search"},
              {"type": "web_fetch_20260209",  "name": "web_fetch"}]
CODE_TOOL  = [{"type": "code_execution_20260120", "name": "code_execution"}]
MEMORY_TOOL = [{"type": "memory_20250818", "name": "memory"}]   # client-side: you implement storage
```

Do **not** declare `code_execution` alongside the `_20260209` web tools unless you need it independently — they carry their own execution environment for dynamic filtering.

---

## 3. Prompt scaffolds (paste into `system` as needed)

These are the tested behavioral controls for Fable 5. Compose the ones the run needs.

**Autonomy (for unattended runs):**
> You are operating autonomously. The user cannot answer questions mid-task. For reversible actions that follow from the original request, proceed without asking. Before ending your turn, check your last paragraph: if it is a plan, a question, or a promise about work not yet done, do that work now. End only when the task is complete or blocked on input only the user can provide.

**Grounded progress (anti-fabrication):**
> Before reporting progress, audit each claim against a tool result from this session. Only report work you can point to evidence for; if something is not yet verified, say so explicitly. If tests fail, say so with the output; if a step was skipped, say that.

**No-tidying (scope control):**
> Don't add features, refactor, or introduce abstractions beyond what the task requires. Do the simplest thing that works well. Only validate at system boundaries.

**Boundaries (assessment vs action):**
> When the user is describing a problem or asking a question rather than requesting a change, the deliverable is your assessment — report findings and stop. Before any state-changing action, check the evidence supports that specific action.

**Delegation (sub-agent usage):**
> Delegate independent subtasks to sub-agents and keep working while they run. Intervene if a sub-agent goes off track or is missing relevant context.

**Readable output:**
> Lead with the outcome — the first sentence answers "what happened". Complete sentences, terms spelled out, no arrow-chains or invented shorthand in the final summary.

---

## 4. Execution modes

Pick one per task:

| Mode | Use when | Mechanism |
|---|---|---|
| **Single call** | One deliverable, no external side effects | `fable5_request()` above |
| **Manual agent loop** | You need approval gates, custom logging, or conditional tool execution | Loop on `stop_reason == "tool_use"`, return all `tool_result` blocks in one user message |
| **Managed Agent session** | Long-running work needing a workspace (bash, files, repos) | `agents.create()` **once** → `sessions.create()` per run; stream events; break on `status_idle` with terminal `stop_reason` |
| **Outcome loop** | Done-criteria are a gradeable rubric | Managed Agent session + `user.define_outcome` event with rubric; grader iterates draft→grade→revise (default 3, max 20 iterations) |
| **Scheduled deployment** | Recurring cadence (nightly, weekly) | `deployments.create()` with cron `schedule` + `initial_events`; test with a manual run first |
| **Batch** | Many independent, non-urgent requests | Batches API — 50% price, results keyed by `custom_id` (unordered) |

**Managed Agents invariants:** agent created once and referenced by ID (never `agents.create()` in the hot path); MCP credentials live in vaults attached via `vault_ids`; open the event stream **before** sending the kickoff; on reconnect, list history and dedupe by event ID.

---

## 5. Verification loop (Phase 3 of every workflow)

1. **Self-check:** the working agent runs the spec's verification method (tests, data checks, render checks) and reports evidence, not claims.
2. **Fresh-context verifier:** for high-stakes deliverables, spawn a separate verifier (sub-agent or second session) that sees only the spec + the artifact — not the working conversation — and grades against the done-criteria. Fresh-context verification outperforms self-critique.
3. **Gate:** every done-criterion maps to a PASS/FAIL with evidence. Any FAIL → back to Phase 2 with the verifier's findings. Cap iterations (default 3) before escalating to a human.

---

## 6. Memory & artifacts (Phase 4 of every workflow)

Every run leaves three things behind:

1. **Deliverables** — the artifacts named in the spec, in their agreed location (repo path, `/mnt/session/outputs/`, Files API).
2. **Run log** — spec used, config (model/effort/budget), phase outcomes, verification evidence, cost (`usage` totals).
3. **Memory notes** — one lesson per file, one-line summary at top: corrections, confirmed approaches, and why they mattered. Update existing notes rather than duplicating; delete notes proven wrong. Storage: a `memory/` directory in the repo, the memory tool, or a Managed Agents memory store (attach via `resources: [{"type": "memory_store", ...}]`).

---

## 7. Universal failure modes

| Symptom | Cause | Recovery |
|---|---|---|
| HTTP 200 but empty/partial content | `stop_reason: "refusal"` (classifier) | Fallback should have handled it; if the whole chain refused, rephrase away from bio/cyber framing or route to a human |
| 400 on every request, payload looks fine | Org retention below 30 days (Fable 5 requires 30-day retention) | Fix org data-retention config — not the payload |
| 400 mentioning `thinking` / `temperature` | Legacy params sent | Remove them (harness §2 notes) |
| Output truncated mid-thought | `stop_reason: "max_tokens"` | Raise `max_tokens` (stream), or lower effort |
| Run stalls asking "Shall I…?" | Missing autonomy scaffold | Add scaffold §3; reply "continue" interactively |
| Confident claims, no evidence | Missing grounded-progress scaffold | Add scaffold §3; re-verify all claims from that run |
| Cost blowout on routine steps | Everything on Fable 5 at high effort | Route volume steps to Opus 4.8/Sonnet 5/Haiku; add `task_budget`; lower effort on sub-agents |
| Cache misses despite identical prompts | Timestamp/UUID/unsorted JSON in prefix | Freeze the system prompt; move volatile content after the last cache breakpoint |
