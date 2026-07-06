# Fable 5 Workflow Kit

Reusable, domain-specific workflows for building with Claude Fable 5 (`claude-fable-5`). Every workflow follows the same universal skeleton, so once you've run one, you can run any of them.

## Contents

| File | Domain |
|---|---|
| [`00-universal-harness.md`](00-universal-harness.md) | Shared harness: request config, prompt scaffolds, verification loop, memory, delivery — **read this first** |
| [`01-research.md`](01-research.md) | Deep research & synthesis |
| [`02-app-development.md`](02-app-development.md) | Building and shipping applications |
| [`03-engineering.md`](03-engineering.md) | Solving engineering tasks & producing deliverables |
| [`04-market-trading.md`](04-market-trading.md) | Market research & trading tooling (analysis layer only) |

## The universal skeleton

Every domain workflow has the same seven parts, in the same order:

```
1. SPEC        — fill the spec template before any model call (goal, inputs, done-criteria, boundaries)
2. HARNESS     — the request configuration: model, effort, fallbacks, tools, budgets
3. PHASES      — Phase 0 (spec) → Phase 1 (setup) → Phase 2 (execute) → Phase 3 (verify) → Phase 4 (deliver)
4. TODO        — copy-paste checklist that tracks the phases
5. QUALITY GATES — objective pass/fail checks between phases; a phase does not close until its gate passes
6. FAILURE MODES — known ways the run goes wrong, with the recovery action for each
7. ARTIFACTS   — what the run must leave behind (outputs, logs, memory notes) so the next run starts warmer
```

## Ground rules (apply to every workflow)

1. **Spec before spend.** No model call until the spec template is filled. Fable 5's biggest wins come from one well-specified turn at high effort — ambiguity delivered progressively wastes tokens and quality.
2. **Full spec up front, then autonomy.** Give the whole task in the first turn; don't drip-feed. Add the autonomy scaffold (harness doc §3) so the run doesn't stall asking permission.
3. **Verification is a phase, not a vibe.** Every workflow ends with an objective check the model (or a fresh-context verifier sub-agent) runs against the spec's done-criteria.
4. **Fallbacks on by default.** Every `claude-fable-5` request ships with the server-side fallback to `claude-opus-4-8` (harness doc §2).
5. **Right model for the step.** Fable 5 for the hardest reasoning/agentic steps; Opus 4.8 / Sonnet 5 / Haiku 4.5 for routine volume. Cost discipline is part of the workflow, not an afterthought.
6. **Leave artifacts.** Every run writes its outputs, a run log, and memory notes. A workflow that leaves nothing behind must be re-derived from scratch next time.
