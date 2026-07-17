---
name: verified-build
description: Ahmad Bukhari's verified-build factory — turn a research paper, technique, or business-tool idea into a small, tested, demoable project whose claims are proven against planted ground truth. Use this whenever the user asks to build a tool, implement a paper or algorithm, create a portfolio project, make a proof-of-concept, or says things like "build me a detector/forecaster/scorer/analyzer", "implement this paper", "make a demo for X", or "prove it works". Also use it when reviewing such a project for launch-readiness. It enforces the honesty pipeline (benchmark that can fail → falsification documented → live demo → honest README) that makes projects credible instead of vibes.
---

# verified-build — projects that prove themselves

Anyone can generate code that *looks* right. This skill builds projects that
*demonstrate* they're right — the difference between a portfolio and a pile
of untested repos. It encodes a working method refined across 28 shipped
repos: every one benchmark-falsified at least once before it worked, and the
failures documented became the most-read parts of the READMEs.

## The loop (follow in order)

### 1 · Extract the falsifiable claim

Before writing code, write one sentence: *"This tool claims that ___, and I
will know it's true when ___ (a number)."* If you can't fill the second
blank, the project isn't buildable yet — narrow it until you can.

Example: "ledger-sentinel claims Benford's Law flags fabricated invoices —
true when it flags the planted fabricator and zero honest vendors."

### 2 · Plant ground truth FIRST

Write the sample-data generator before the tool. The generator plants
labeled mechanisms the tool must find — fraud schemes, churners with known
causes, a hidden best-choice per segment — plus realistic legitimate noise.
Save the labels (a `ground_truth.json` or a label column) next to the data.

Why first: a benchmark designed after the code inherits the code's blind
spots. Ground truth designed first is an adversary, not a rubber stamp.

### 3 · Build with the division of labor

Deterministic math **decides**; an LLM (if any) only **explains**. The 2026
fraud literature measured LLM detection recall at ~35% vs. tree baselines —
generation is probabilistic, decisions must be validated. Concretely:

- core logic = plain functions over numpy/pandas/stdlib, importable with
  **zero API keys**
- every generator earns a validator (schema check, sanity gate, or both)
- heavy deps (torch, foundation models) are **optional engines** behind
  try/except import — the verified default stays light
- if the tool calls a local LLM, thread `num_ctx` from an env var (Ollama
  defaults can OOM small machines)

Use the repo layout in `references/repo-template.md`.

### 4 · Verify — and expect to fail

Run the tool against the planted ground truth. Then apply the two rules
that matter most:

- **If it works first try, the benchmark is wrong.** Strengthen the
  adversary (more confusable data, tighter thresholds) until it can fail.
- **When it fails, the failure is the deliverable.** Diagnose, fix, and
  write the falsification into the README ("v1 flagged every honest vendor
  because Nigrini's bands assume large n; verdicts now gate on chi-square").
  Watch specifically for *target leakage* (a feature that defines the
  label) and *reward hacking* (optimizing the score by deleting what the
  score forgot to protect) — both happened in real builds; see
  `references/design-rules.md`.

Record the final numbers verbatim (AUC, recall, MAPE vs. naive, lift, …).
Claims without numbers don't ship.

### 5 · Ship a live demo: input → output, no process

Every project gets `demo/streamlit_app.py` following the contract in
`references/demo-contract.md`: upload-or-sample-button in, findings out,
zero keys required, styled with `assets/aixcel_brand.py` + the theme in
`assets/config.toml`. A visitor should feel the value in under 60 seconds
without reading any code.

### 6 · Write the honest README

Required sections, in this spirit:

- what it does in one screen-shot-able example (real output, not idealized)
- the design table (technique · year · role)
- **Verified** — the benchmark story *including what failed first*
- **Honest scope (v0.1)** — what it does not do, stated plainly
- quickstart that works via copy-paste

Badges say "verified" only after a real run on real hardware produced the
committed artifacts. Never before.

## Anti-patterns this skill exists to prevent

- shipping a "detector" whose test data was never labeled (unfalsifiable)
- an LLM making numeric or allocation decisions a formula should make
- confidence bands invented from assumptions instead of backtest residuals
- demos that require the visitor's API key to show anything at all
- READMEs that hide the failures (the failures are the credibility)

## References

- `references/repo-template.md` — exact file tree + README skeleton + snippets
- `references/design-rules.md` — the five design rules with the real incidents behind them
- `references/demo-contract.md` — the live-demo contract + deploy steps
- `assets/aixcel_brand.py`, `assets/config.toml` — branding for demos
