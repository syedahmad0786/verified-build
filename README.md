# verified-build — a Claude Code skill for projects that prove themselves

The factory behind [28 verified repos](https://github.com/syedahmad0786):
extract a falsifiable claim → plant ground truth FIRST → build with
"math decides, LLM explains" → run a benchmark that can fail → document the
falsification → ship a branded zero-key live demo → write the honest README.

## Benchmarked against baseline Claude (same prompts, no skill)

| Credibility artifact | with skill | baseline |
|---|---|---|
| ground-truth labels committed as a file | 2/2 | 0/2 |
| verification run log committed | 2/2 | 0/2 |
| falsification documented + fixed | 2/2 | 1/2* |
| honest-scope section | 2/2 | 0/2 |
| live demo entrypoint | 2/2 | 0/2 |
| metrics verbatim in README | 2/2 | 1/2 |
| **pass rate** | **100%** | **17%** |

*loose regex match. Cost: ~+24% tokens, ~+37% time — the price of actually
running verification. Both with-skill runs were genuinely benchmark-falsified
mid-build (a father/son shared-phone false merge; a Gini sampling-noise
estimator bias) and shipped the failure story — the exact behavior the
skill exists to enforce.

## Install

**Claude Code:** `git clone https://github.com/syedahmad0786/verified-build ~/.claude/skills/verified-build`
(or per-project: `.claude/skills/verified-build`). Then just ask Claude to
"build me a tool that…" — the skill triggers itself.

**Claude / Cowork:** install the packaged `.skill` file from Releases.

## Contents

`SKILL.md` (the loop) · `references/design-rules.md` (five rules, each paid
for by a real incident — including an 8B model reward-hacking a 40-line
fitness function) · `references/repo-template.md` · `references/demo-contract.md`
· `assets/` (brand kit for demos).

---

<p align="center">Built by <a href="https://github.com/syedahmad0786">Ahmad Bukhari</a> — AI &amp; Automation Architect · <i>agentic systems that run real businesses, not just demos</i></p>
