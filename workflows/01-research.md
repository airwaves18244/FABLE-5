# 01 — Research Workflow

Deep research and synthesis: literature reviews, technical investigations, competitive analysis, data-driven studies. Builds on [`00-universal-harness.md`](00-universal-harness.md).

**Boundary:** research biology and most offensive cybersecurity are out of scope by design (classifier-enforced). Benign adjacent work can trip false positives — keep the fallback enabled and framing neutral.

---

## 1. Spec template (research-specific)

```markdown
## Research Spec
- **Research question (one sentence):**   <the question, not the topic>
- **Why / decision it informs:**          <what changes based on the answer>
- **Source universe:**                    <papers/URLs/datasets/repos in scope; freshness requirement>
- **Done-criteria:**
    - [ ] Question answered with a stated confidence level
    - [ ] Every claim cited to a specific source (URL / doc / dataset + location)
    - [ ] Counter-evidence and limitations section present
    - [ ] <domain-specific criteria, e.g. "effect sizes tabulated", "N ≥ 15 sources">
- **Boundaries:** <topics off-limits; depth ceiling; no paywalled scraping; etc.>
- **Effort/budget:** effort=high (xhigh for hard synthesis); optional task_budget
- **Deliverables:** research report (structure in §4), evidence table, run log
- **Verification:** fresh-context verifier grades report against done-criteria + spot-checks 3 citations
```

---

## 2. Harness

```python
tools = WEB_TOOLS + CODE_TOOL_IF_QUANT   # web_search/web_fetch _20260209; add code_execution
                                         # ONLY if the study needs data analysis — otherwise omit
system = SPEC + SCAFFOLDS["autonomy", "grounded_progress", "readable_output"] + """
<search_first>
For questions where current information would change the answer, search before answering
rather than answering from memory. For open-ended research requests, begin searching
immediately; do not ask a scoping question first unless the request is genuinely ambiguous.
</search_first>
Cite every claim: source + locator. Distinguish evidence from inference explicitly.
"""
response = fable5_request(messages, tools=tools, effort="high", max_tokens=64000, system=system)
```

- **Fan-out:** for ≥3 independent threads (source families, hypotheses, competitors), delegate each to a sub-agent at `effort="medium"` with its own mini-spec; the coordinator (Fable 5, `high`/`xhigh`) synthesizes. Managed Agents: `multiagent: {type: "coordinator", agents: [...]}`.
- **Rubric-driven research:** when done-criteria form a rubric, prefer an **Outcome loop** — Managed Agent session + `user.define_outcome` with the rubric; the grader iterates until satisfied (`max_iterations: 5` is a good research default).
- **Corpus mode:** for a fixed document set, load the corpus directly into the 1M context (Files API for PDFs) instead of building a RAG pipeline; put the corpus before the cache breakpoint, questions after.

---

## 3. Workflow phases

**Phase 0 — Spec.** Fill the template. Sharpen the question until it's falsifiable. Gate: every field non-empty; done-criteria gradeable.

**Phase 1 — Scope & source map.** One cheap call (`effort="low"` or Sonnet 5): enumerate the source universe, split the question into 3–7 sub-questions, flag which need fresh data vs. analysis vs. synthesis. Gate: human (or coordinator) approves the decomposition.

**Phase 2 — Investigate.** Per sub-question: search → fetch → extract claims with citations → note contradictions. Quantitative sub-questions run analysis in the code-execution sandbox (record exact code + data provenance). Fan out sub-agents for independent threads. Everything lands in an **evidence table**: `claim | source | locator | confidence | contradicts`.

**Phase 3 — Synthesize & verify.**
1. Coordinator writes the report (structure §4) from the evidence table only — no uncited claims.
2. Fresh-context verifier receives spec + report + evidence table: grades each done-criterion PASS/FAIL, spot-checks ≥3 citations by re-fetching, hunts for cherry-picking (claims lacking counter-evidence search).
3. Any FAIL → targeted re-investigation (not a full redo). Max 3 iterations, then escalate with the open gaps named.

**Phase 4 — Deliver & bank.** Ship report + evidence table; write run log; save memory notes (source quality rankings, dead ends, methodology fixes) so the next study starts warmer.

---

## 4. Report structure (standard deliverable)

```markdown
# <Research question>
## Answer (TL;DR)            — direct answer + confidence (high/medium/low) + the one caveat that matters
## Key findings               — 3–7 findings, each with citations
## Evidence                   — the evidence table (or link to it)
## Counter-evidence & limits  — what cuts against the answer; what wasn't covered and why
## Method                     — sources searched, tools used, analysis code location
## Open questions             — what a follow-up study should target
```

---

## 5. TODO checklist

```markdown
- [ ] Phase 0: spec filled; question falsifiable; done-criteria gradeable
- [ ] Phase 1: sub-questions decomposed; source map approved
- [ ] Phase 2: all sub-questions investigated; evidence table complete; contradictions logged
- [ ] Phase 2: quantitative claims backed by sandbox analysis (code + data provenance recorded)
- [ ] Phase 3: report drafted from evidence table only
- [ ] Phase 3: fresh-context verifier ran; all criteria PASS; ≥3 citations spot-checked
- [ ] Phase 4: report + evidence table delivered
- [ ] Phase 4: run log written (config, cost, phase outcomes)
- [ ] Phase 4: memory notes saved (source rankings, dead ends, lessons)
```

---

## 6. Quality gates

| Gate | Check |
|---|---|
| Spec → Investigate | Question falsifiable; source universe named; criteria gradeable |
| Investigate → Synthesize | Every sub-question has evidence rows; every row has source + locator |
| Synthesize → Deliver | Verifier PASS on all criteria; spot-checked citations resolve; counter-evidence section non-empty |

## 7. Failure modes (beyond universal)

| Symptom | Recovery |
|---|---|
| Answers from memory instead of searching | Strengthen `<search_first>`; require a search-log section in output |
| Confident synthesis over thin evidence | Verifier counts evidence rows per finding; findings with <2 independent sources get downgraded confidence |
| Sub-agents drift off the sub-question | Tighter mini-specs with their own done-criteria; coordinator checks on first result before continuing |
| Contradictions silently dropped | Evidence table requires the `contradicts` column filled; verifier greps for it |
| Cost blowout on broad topics | Phase 1 decomposition is mandatory; cap sources per sub-question; sub-agents at `medium` |
