# 02 — App Development Workflow

Building and shipping software with Fable 5 as the primary developer: features, services, refactors, full applications — including apps that themselves call the Claude API. Builds on [`00-universal-harness.md`](00-universal-harness.md).

---

## 1. Spec template (development-specific)

```markdown
## Build Spec
- **Goal (one sentence):**           <the user-visible outcome, not the implementation>
- **Why / who for:**                 <intent — shapes a hundred small decisions>
- **Functional requirements:**       <numbered, testable statements>
- **Non-functional requirements:**   <perf, security, compat targets — only real ones>
- **Interfaces:**                    <APIs/schemas/CLIs it must expose or consume, exactly>
- **Repo & entry points:**           <repo, branch, key files/dirs; greenfield vs brownfield>
- **Done-criteria:**
    - [ ] All functional requirements demonstrated end-to-end (not just unit-tested)
    - [ ] Test suite passes: <exact command>
    - [ ] Lint/typecheck passes: <exact command>
    - [ ] <feature-specific checks>
- **Boundaries:** <files not to touch; no new deps without approval; no API-shape changes; etc.>
- **Effort/budget:** effort=xhigh (coding default); task_budget for overnight runs
- **Deliverables:** working code on branch <X>, tests, run log; PR only if requested
- **Verification:** run the app and exercise the changed flow end-to-end + fresh-context code review
```

**Spec discipline:** Fable 5 one-shots well-specified systems. Every hour spent making requirements testable is repaid in the build. Ambiguity delivered progressively over many turns reduces both token efficiency and quality — front-load it.

---

## 2. Harness

**Interactive / CI development** — Claude Code against the repo, or the API with bash + text-editor tools:

```python
tools = [
    {"type": "bash_20250124", "name": "bash"},                                  # client-executed:
    {"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"},    # sandbox + path-confine
]
system = SPEC + SCAFFOLDS["autonomy", "grounded_progress", "no_tidying", "delegation"]
# effort="xhigh" — the coding/agentic sweet spot; max_tokens=64000+, streaming
```

**Autonomous overnight runs** — Managed Agent session with the repo mounted:

```python
# ONE-TIME SETUP (store the IDs; never agents.create() per run)
agent = client.beta.agents.create(
    name="Builder",
    model="claude-fable-5",
    system=BUILDER_SYSTEM,   # spec goes in the kickoff message, not here
    tools=[{"type": "agent_toolset_20260401"}],
)
# EVERY RUN
session = client.beta.sessions.create(
    agent={"type": "agent", "id": AGENT_ID, "version": AGENT_VERSION},
    environment_id=ENV_ID,
    resources=[{"type": "github_repository", "url": REPO_URL,
                "authorization_token": GH_TOKEN, "checkout": {"type": "branch", "name": BRANCH}}],
)
# open event stream FIRST, then send the spec as the kickoff user.message
# break on status_terminated, or status_idle with stop_reason != requires_action
```

PR creation additionally needs the GitHub MCP server (repo mount is filesystem-only): declare it on the agent, put the OAuth credential in a vault, attach via `vault_ids`.

**When the app itself calls Claude** — apply the API defaults from the harness doc inside the product code: latest models, adaptive thinking, streaming for long outputs, typed SDK errors caught most-specific-first, structured outputs via `output_config.format` (never prefill), prompt caching with a frozen system prompt.

---

## 3. Workflow phases

**Phase 0 — Spec.** Fill the template. Brownfield: have the model read the relevant code *before* finalizing the spec, so requirements reference real interfaces. Gate: every requirement testable; done-criteria have exact commands.

**Phase 1 — Design (skippable for small changes).** One `effort="high"` call: implementation plan — files to touch, data flow, existing utilities to reuse (search for them; don't reinvent), test plan, risk list. Gate: plan names concrete files/functions and reuses what exists; human approves for architecturally significant work.

**Phase 2 — Build.** Full spec + plan in one turn at `xhigh`; let it run. It writes code matching surrounding idiom, adds tests alongside, self-verifies incrementally (grounded-progress scaffold keeps status honest). Fan out genuinely independent components to sub-agents; keep sequential edits in one thread. Commit checkpoints at meaningful boundaries.

**Phase 3 — Verify.**
1. **Mechanical gate:** test suite + lint + typecheck (exact spec commands) — all green.
2. **End-to-end gate:** run the actual app and exercise the changed flow — tests passing is not the same as the feature working.
3. **Fresh-context review:** a separate reviewer session gets the diff + spec, reports **every** finding with confidence + severity ("report everything, filter downstream" — conservative-reporting instructions depress recall). Filter, fix what's real.
4. Any gate FAIL → back to Phase 2 with findings. Max 3 cycles, then escalate.

**Phase 4 — Deliver & bank.** Push the branch (PR only if requested — with repo-template body). Run log: spec, plan, verification evidence, cost. Memory notes: codebase gotchas, commands that work, review findings that recur.

---

## 4. TODO checklist

```markdown
- [ ] Phase 0: spec filled; every requirement testable; exact verify commands recorded
- [ ] Phase 0 (brownfield): relevant code read; spec references real interfaces
- [ ] Phase 1: implementation plan produced; existing utilities identified for reuse
- [ ] Phase 2: implementation complete on the designated branch
- [ ] Phase 2: tests written/updated alongside the code
- [ ] Phase 3: test suite green (command + output in run log)
- [ ] Phase 3: lint + typecheck green
- [ ] Phase 3: changed flow exercised end-to-end in the running app
- [ ] Phase 3: fresh-context review done; real findings fixed
- [ ] Phase 4: branch pushed (PR only if requested)
- [ ] Phase 4: run log + memory notes written
```

## 5. Quality gates

| Gate | Check |
|---|---|
| Spec → Design | Requirements numbered + testable; boundaries explicit; verify commands exact |
| Design → Build | Plan names files/functions; reuses existing code; test plan present |
| Build → Verify | Code complete; no TODO-stubs in shipped paths; checkpoint commits exist |
| Verify → Deliver | Tests/lint/typecheck green; e2e exercised; review findings resolved |

## 6. Failure modes (beyond universal)

| Symptom | Recovery |
|---|---|
| Over-engineering (extra abstractions, defensive code) | `no_tidying` scaffold; reviewer flags additions beyond spec |
| "Done" but the feature doesn't work live | End-to-end gate is mandatory — tests alone never close Phase 3 |
| Review recall seems low | Remove "only high-severity" phrasing; coverage-first prompt + downstream filter |
| Long interactive session degrades | Consolidate: write current state + remaining spec into one message; consider a fresh session with the consolidated spec |
| Model asks permission mid-run | Autonomy scaffold; grant small-decision autonomy explicitly ("pick a reasonable option and note it") |
| Touches out-of-bounds files | Boundaries were vague — name paths explicitly; revert and re-run with tightened spec |
| Claude-calling app breaks on model quirks | Check migration guide rules: no prefill, no sampling params, `output_config.format`, `stop_reason` handling before reading content |
