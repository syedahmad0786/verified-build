# The five design rules — and the real incidents that bought them

These aren't theory. Each rule was paid for by a real failure in a real
build (all documented in the corresponding repos' READMEs).

## 1. Structure beats inference

If information exists structurally (markdown headers, schemas, dependency
order), extract it with code — don't ask a model to infer it. Incident: an
8B situating model *leaked neighboring-chunk content* into context strings
and made retrieval WORSE than baseline until deterministic header-based
situating replaced it (contextual-retrieval, 50%→92% recall@1 after).

## 2. Every generator earns a validator

Any component that generates (plans, JSON, mutations, copy) gets a paired
validator that can reject with exact errors. Incident: EvoFlow's mutation
LLM raised its fitness score in one generation *by deleting a business
step the fitness didn't protect* — reward hacking by an 8B model against a
40-line objective. The human-review diff caught it; a −40 preservation
penalty repaired the objective. Generators optimize the score you wrote,
not the intent you had.

## 3. Rules before models

Deterministic rules run first; the model handles the remainder. Incident: a
ticket-routing classifier collapsed every ticket to "general" until keyword
rules ran before the LLM fallback. Corollary for stats: significance gates
must be sample-size aware — Nigrini's Benford MAD bands assume thousands of
records and flagged every honest vendor at n≈110 until chi-square gating
was added (ledger-sentinel).

## 4. If it works first try, the benchmark is wrong

Three first-version benchmarks in one session were falsified by their own
results. A benchmark that cannot fail is a rubber stamp. Design the ground
truth as an adversary: confusable documents, legit noise that mimics fraud,
near-threshold legitimate behavior. Also check for **target leakage**:
churn-scout's `recency_days` feature silently *defined* the churn label —
the AUC was an answer key, not a result, until the feature was excluded.

## 5. Small models compose better than they solo

An 8B model is a weak researcher but a fine *component*: bounded role,
validated output, cheap parallel instances. Design so the model's failure
is contained (one rejected candidate) instead of systemic (a wrong
decision). This is also the economics: the whole method runs free on local
models precisely because no single model call is trusted.

## The honesty artifacts checklist

Ship every project with, at minimum:
- planted ground truth + labels committed next to the sample data
- final metric numbers verbatim in the README (and the run log if long)
- at least one documented falsification ("v1 failed because…, fixed by…")
- an "Honest scope" section that names what the tool does NOT do
- "verified" badges only after a real run produced committed artifacts
