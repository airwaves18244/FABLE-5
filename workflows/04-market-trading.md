# 04 — Market Research & Trading Tooling Workflow

Using Fable 5 in the **analysis and tooling layer** of a trading operation: filings/transcript synthesis, structured data extraction, backtest and pipeline code, recurring research reports, news/sentiment monitoring. Builds on [`00-universal-harness.md`](00-universal-harness.md).

---

## 0. Hard constraints — read first

1. **No market prediction.** Fable 5 synthesizes, extracts, codes, and reasons; it does not know future prices. Any workflow whose done-criterion is "predict returns" is mis-specified.
2. **Never in the order path.** Minutes-long deliberate turns and non-deterministic output make it unsuitable for live or low-latency execution. The model informs decisions and writes tooling; deterministic, tested code (with human sign-off where required) places orders.
3. **No live data by default.** Market data enters only through tools you provide (web search for news, code-execution fetching your feeds, MCP to your data vendor). Every number carries an as-of timestamp.
4. **Output is research assistance, not financial advice.** Signals need the same out-of-sample validation you'd demand of any research process. Compliance rules of your jurisdiction apply to you, not the model.

---

## 1. Spec template (trading-specific)

```markdown
## Market Task Spec
- **Task type:**            <filing-analysis | extraction | backtest-build | recurring-report | monitor>
- **Question / artifact:**  <one sentence>
- **Universe & period:**    <tickers/sectors; date range; data as-of requirement>
- **Data sources:**         <filings (EDGAR/etc.), transcripts, price feeds, news — with access method>
- **Done-criteria:**
    - [ ] Every figure tied to source + as-of date
    - [ ] Extraction validates against schema; spot-check error rate < <X>% on a sample of <N>
    - [ ] Backtest: no look-ahead/survivorship bias (checks below); results reproducible from committed code
    - [ ] <task-specific criteria>
- **Boundaries:** NO order placement, NO position recommendations without human review,
                  NO fabricated/interpolated data points, <plus task-specific>
- **Effort/budget:** effort=high; batch mode for volume extraction (50% cost)
- **Deliverables:** <report / validated dataset / backtest repo + results / scheduled deployment>
- **Verification:** <numbers re-derived independently; schema validation; bias checklist; paper-trail>
```

---

## 2. Harness

**Filing / transcript synthesis** — load documents whole into the 1M context (Files API for PDFs); corpus before the cache breakpoint, questions after:

```python
tools = WEB_TOOLS                      # for context around the filings
system = SPEC + SCAFFOLDS["grounded_progress", "readable_output"] + """
Every figure: cite document + section/page + as-of date. Distinguish reported figures
from your calculations. Flag restatements and non-GAAP adjustments explicitly.
"""
```

**Structured extraction at volume** — structured outputs + Batches API:

```python
# Schema-guaranteed JSON per document; batch = 50% price; match results by custom_id (unordered)
params = dict(
    model="claude-fable-5",            # or claude-sonnet-5 for routine extraction — 3x cheaper
    max_tokens=16000,
    output_config={"format": {"type": "json_schema", "schema": FINANCIALS_SCHEMA}},
)
batch = client.messages.batches.create(requests=[
    {"custom_id": doc_id, "params": {**params, "messages": [...]}} for doc_id in corpus
])
```

**Backtest / pipeline development** — this is the app-development workflow (`02`) with domain gates: build in the code-execution sandbox or a mounted repo; the bias checklist (§3 Phase 3) is a mandatory quality gate.

**Recurring research report** — scheduled deployment (cron + initial_events); artifacts (report.md, charts, xlsx) land in `/mnt/session/outputs/`; test with a manual run before trusting the schedule.

**News / sentiment monitor** — web search tools + structured output per item (`{ticker, event_type, direction, source, as_of, confidence}`); route volume scanning to Haiku/Sonnet, escalate flagged items to Fable 5 for deep reads.

---

## 3. Workflow phases

**Phase 0 — Spec.** Fill the template; confirm the task lives in the analysis layer (constraint check §0). Gate: no done-criterion smells like prediction; boundaries include the NO-list.

**Phase 1 — Data validation.** Before any analysis: confirm every source is accessible; profile coverage (missing tickers, gaps, splits/dividends handling); record as-of timestamps; document known quirks (restatements, currency, fiscal-year offsets). Gate: data inventory with coverage stats exists — **no analysis on unvalidated data.**

**Phase 2 — Execute** (by task type):
- *Synthesis:* evidence-table method from the research workflow (`01`), with figures carrying source + as-of.
- *Extraction:* schema first, pilot on 5–10 documents, measure spot-check error rate, then batch the corpus.
- *Backtest build:* spec → plan → build → test per workflow `02`; every data transformation logged; parameters in config, not hardcoded.
- *Report/monitor:* build the single-run version, verify Phase 3, only then wrap in a deployment.

**Phase 3 — Verify.**
1. **Numbers gate:** fresh-context verifier re-derives key figures from raw sources; discrepancies resolved before shipping.
2. **Bias checklist (backtests):** no look-ahead (signals use only data available at decision time), no survivorship bias (delisted names included), realistic costs/slippage modeled, in-sample vs out-of-sample split honored, parameter count sane relative to data.
3. **Extraction gate:** sample of N re-checked by hand or a second model pass; error rate under spec threshold.
4. **Paper-trail gate:** anyone can trace any output figure to its source in ≤2 hops.

**Phase 4 — Deliver & bank.** Deliverable + limitations section (what the analysis cannot say). Run log with data as-of stamps and verification evidence. Memory notes: source quirks, extraction schema fixes, bias traps found — these compound fast in this domain.

---

## 4. TODO checklist

```markdown
- [ ] Phase 0: spec filled; §0 constraint check passed; NO-list in boundaries
- [ ] Phase 1: data inventory built; coverage profiled; as-of timestamps recorded
- [ ] Phase 2 (synthesis): evidence table with source + as-of per figure
- [ ] Phase 2 (extraction): schema piloted; error rate measured; corpus batched
- [ ] Phase 2 (backtest): code built per workflow 02; transformations logged; params in config
- [ ] Phase 3: key figures independently re-derived and reconciled
- [ ] Phase 3 (backtest): bias checklist all-PASS
- [ ] Phase 3: paper-trail spot-check — output figure → source in ≤2 hops
- [ ] Phase 4: deliverable shipped WITH limitations section
- [ ] Phase 4: run log (as-of stamps, cost) + memory notes (source quirks) saved
- [ ] (recurring) manual deployment run verified before enabling the schedule
```

## 5. Quality gates

| Gate | Check |
|---|---|
| Spec → Data | Analysis-layer only; prediction-shaped criteria rejected; NO-list present |
| Data → Execute | Inventory + coverage stats exist; as-of stamps recorded |
| Execute → Verify | Figures carry provenance; extraction error rate measured; backtest code reproducible |
| Verify → Deliver | Re-derivation reconciles; bias checklist PASS; paper-trail holds |

## 6. Failure modes (beyond universal)

| Symptom | Recovery |
|---|---|
| Plausible but fabricated figure | Grounded-progress scaffold + paper-trail gate; any untraceable figure is deleted, not "fixed" |
| Stale data presented as current | As-of timestamps mandatory on every number; verifier checks freshness vs spec |
| Backtest too good to be true | It is — run the bias checklist adversarially; check look-ahead first, costs second |
| Extraction drifts on odd filings | Quirk log in memory; schema versioning; re-pilot after schema changes |
| Analysis slides into "therefore buy X" | Boundary breach — deliverables end at findings + limitations; recommendations require the human review path in the spec |
| Monitor floods with noise | Confidence threshold + dedup on `(ticker, event_type, source)`; volume tier on Haiku, escalation tier on Fable 5 |
| Costs scale with corpus | Batches (50%) for extraction; Sonnet/Haiku for routine volume; cache the corpus prefix; Fable 5 only for synthesis and hard reads |
