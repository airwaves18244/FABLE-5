# 03 — Engineering Tasks Workflow

Solving bounded engineering problems and producing deliverables: debugging and incident analysis, migrations, data/simulation work, document deliverables (spreadsheets, decks, reports), diagram/screenshot analysis. Builds on [`00-universal-harness.md`](00-universal-harness.md).

Distinct from `02-app-development.md`: this is problem → verified solution/artifact, not feature → shipped code (though it may end in code).

---

## 1. Spec template (engineering-specific)

```markdown
## Engineering Task Spec
- **Problem statement:**          <observed vs expected behavior, or the artifact needed>
- **Why / decision it serves:**   <what happens with the solution in hand>
- **Evidence & inputs:**          <logs, dumps, datasets, diagrams, repos, specs — enumerated + locations>
- **Environment:**                <where reproduction/analysis runs: sandbox, container, mounted repo>
- **Done-criteria:**
    - [ ] Root cause identified WITH reproducing evidence (diagnosis tasks)
    - [ ] Fix verified against the original failure case + regression suite (fix tasks)
    - [ ] Artifact passes its checks: <numbers tie out / renders correctly / spec-compliant>
- **Boundaries:** <systems not to touch; diagnosis-only vs fix-authorized — SAY WHICH; data-handling limits>
- **Effort/budget:** effort=high (xhigh for gnarly debugging); task_budget for long loops
- **Deliverables:** <analysis doc / fixed code / model.xlsx / deck.pptx / dataset + provenance>
- **Verification:** <reproduction script, checksum ties, rubric, fresh-context verifier>
```

**The critical boundary:** is this task *assess* or *fix*? Fable 5 acts on what it finds unless told otherwise. Diagnosis-only tasks must say "report findings; do not apply changes."

---

## 2. Harness

**Analysis / data / simulation** — code-execution sandbox (pandas, numpy, scipy, scikit-learn, matplotlib, sympy pre-installed; pip for more; container reusable across requests via `container=container_id`):

```python
tools = [{"type": "code_execution_20260120", "name": "code_execution"}]
system = SPEC + SCAFFOLDS["autonomy", "grounded_progress", "boundaries"]
# effort="high"; streaming; keep container_id if the task spans requests
```

**Document deliverables** (xlsx / docx / pptx / pdf) — Agent Skills on the beta path:

```python
response = client.beta.messages.create(
    model="claude-fable-5", max_tokens=64000,
    betas=["code-execution-2025-08-25", "skills-2025-10-02",
           "server-side-fallback-2026-06-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    container={"skills": [{"type": "anthropic", "skill_id": "xlsx", "version": "latest"}]},
    tools=[{"type": "code_execution_20260521", "name": "code_execution"}],
    messages=[{"role": "user", "content": SPEC_AND_TASK}],
)
# output file IDs in response content → client.beta.files.download(file_id)
```

**Debugging / repo work** — bash + text-editor tools interactively, or a Managed Agent session with the repo mounted (same setup as `02-app-development.md` §2). **Rubric-shaped deliverables** (e.g. "DCF model in .xlsx meeting these 12 criteria) — use an Outcome loop: the grader iterates until the rubric passes.

**Vision inputs** — send diagrams/screenshots/scans at native resolution (≤2576 px long edge); Fable 5 is trained to crop and enhance degraded images itself via bash tools. Coordinates map 1:1 to pixels.

**Recurring tasks** (nightly data QA, weekly report) — scheduled deployment; always test with a manual run (`deployments.run(id)`) before trusting the cron.

---

## 3. Workflow phases

**Phase 0 — Spec.** Fill the template; settle assess-vs-fix. Gate: evidence enumerated and accessible; done-criteria checkable; boundary explicit.

**Phase 1 — Reproduce / baseline.** Debugging: reproduce the failure before theorizing — a bug that can't be reproduced can't be verified fixed. Data tasks: profile inputs (shape, nulls, ranges) and record a baseline. Deliverables: confirm inputs open/parse and note source values the output must tie to. Gate: reproduction script exists / baseline recorded.

**Phase 2 — Solve.** Full spec + Phase 1 evidence in one turn at `high`/`xhigh`:
- *Diagnosis:* hypotheses ranked by evidence → cheapest-discriminating tests first → each iteration kills or confirms a hypothesis. Signals that pattern-match a known failure may have a different cause — verify before acting.
- *Fix:* minimal change addressing the root cause (no drive-by cleanup — `no_tidying`).
- *Artifact:* build → self-inspect the rendered output (open the xlsx, render the deck, re-read the report) → tie numbers to sources.
Long tasks: self-verification harness run on a cadence; independent sub-tasks fanned out to sub-agents; findings written to memory as they land.

**Phase 3 — Verify.**
1. *Fixes:* original reproduction now passes **and** the regression suite stays green.
2. *Analyses:* a fresh-context verifier re-derives key numbers from raw inputs independently; discrepancies resolved before shipping.
3. *Artifacts:* rubric/checklist graded criterion-by-criterion with evidence (screenshot, cell reference, checksum).
4. Any FAIL → Phase 2 with findings; max 3 cycles then escalate with what's known and what's blocked.

**Phase 4 — Deliver & bank.** Deliverable + a summary that leads with the outcome (root cause / headline numbers / what was built) written for someone who didn't watch the work. Run log with verification evidence and cost. Memory notes: failure signatures → root causes, environment quirks, checks that caught real errors.

---

## 4. TODO checklist

```markdown
- [ ] Phase 0: spec filled; assess-vs-fix boundary explicit; evidence accessible
- [ ] Phase 1: failure reproduced / baseline profiled / inputs validated
- [ ] Phase 2: root cause identified with evidence (diagnosis) or artifact built
- [ ] Phase 2 (fix): minimal change, no drive-by refactoring
- [ ] Phase 2 (artifact): rendered output self-inspected; numbers tied to sources
- [ ] Phase 3: original failure case passes + regression suite green (fixes)
- [ ] Phase 3: fresh-context verification done; discrepancies resolved
- [ ] Phase 3: every done-criterion PASS with recorded evidence
- [ ] Phase 4: deliverable shipped; outcome-first summary written
- [ ] Phase 4: run log + memory notes (failure signature → cause) saved
```

## 5. Quality gates

| Gate | Check |
|---|---|
| Spec → Reproduce | Evidence enumerated; assess-vs-fix stated; criteria checkable |
| Reproduce → Solve | Failure reproducible / baseline recorded — no theorizing before this |
| Solve → Verify | Root cause has evidence; artifact complete; change is minimal |
| Verify → Deliver | Reproduction passes; independent re-derivation agrees; rubric all-PASS |

## 6. Failure modes (beyond universal)

| Symptom | Recovery |
|---|---|
| Plausible root cause, no proof | Gate on reproducing evidence; "which experiment discriminates this from the alternative?" |
| Fix applied when only diagnosis was asked | Boundary scaffold + explicit "report, don't fix"; revert, re-run as assessment |
| Artifact numbers don't tie to sources | Provenance column/tab mandatory; verifier re-derives independently |
| Declares intermittent bug fixed after one clean run | Require N clean runs of the reproduction (state N in the spec) |
| Deck/spreadsheet structurally right, content thin | Rubric the content ("each slide ≥1 quantified claim with source"); Outcome loop |
| Degraded diagram misread | Native resolution in; let the model crop/enhance; verifier cross-checks extracted values |
| Long loop burns budget re-verifying | Cadence-based verification (every N steps), not every step; `task_budget` so the model paces itself |
