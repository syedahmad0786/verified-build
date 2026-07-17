# Repo template

## File tree

```
<project>/
├── README.md                  # honest README (skeleton below)
├── requirements.txt           # light core; heavy deps commented as optional
├── .gitignore                 # __pycache__/, *.pyc, .env, .streamlit/secrets.toml
├── cli.py                     # typer + rich; `python cli.py` runs the bundled sample
├── src/<pkg>/
│   ├── __init__.py
│   └── <core>.py              # deterministic logic; zero-key importable
├── examples/
│   ├── make_sample.py         # ground-truth generator (write this FIRST)
│   ├── sample_*.csv/json      # committed generated data
│   └── ground_truth.json     # the planted labels/mechanisms
├── demo/
│   ├── streamlit_app.py       # live demo (see demo-contract.md)
│   └── aixcel_brand.py        # copied from skill assets/
├── .streamlit/config.toml     # copied from skill assets/
└── run-artifacts/             # real run logs once verified (committed)
```

## README skeleton

```markdown
<p align="center">[shields.io badges: python · papers/techniques · verified-only-after-real-run · no API keys · MIT]</p>

# <name> — <what it does, stated as the user's outcome>

<one screen-shot-able example of REAL output — a findings table, a metric line>

## The design bet: <one sentence of the core doctrine>
| Layer | Technique | Year | Role |
|---|---|---|---|

## Try it live
**[→ live demo](https://<name>-live.streamlit.app)** — input → output, no keys.

## Verified: <the benchmark story>
<final numbers verbatim, AND what failed first:>
1. **<failure 1>.** <why> Fix: <fix>.
2. **<failure 2>.** …

## Quickstart
pip install -r requirements.txt / python examples/make_sample.py / python cli.py / streamlit run demo/streamlit_app.py

## Honest scope (v0.1)
<what it does NOT do, in plain sentences — limits, assumptions, planned next>

---
<p align="center">Built by <a href="https://github.com/syedahmad0786">Ahmad Bukhari</a> — AI &amp; Automation Architect · <i>agentic systems that run real businesses, not just demos</i></p>
```

## Snippets

Optional LLM factory (only if the project has an explain layer):

```python
def get_llm(temperature: float = 0.2):
    if os.getenv("GROQ_API_KEY"):
        from langchain_groq import ChatGroq
        return ChatGroq(model=os.getenv("GROQ_MODEL", "llama-3.3-70b-versatile"),
                        temperature=temperature)
    from langchain_ollama import ChatOllama
    return ChatOllama(model=os.getenv("OLLAMA_MODEL", "llama3.1"),
                      temperature=temperature,
                      num_ctx=int(os.getenv("OLLAMA_NUM_CTX", "8192")))
```

Optional heavy engine gate:

```python
def frontier_available() -> bool:
    try:
        import tabpfn  # or chronos, torch, ...
        return True
    except ImportError:
        return False
```

Verification block shape (end of build, before README):

```python
# assert against the PLANTED mechanisms, not against vibes
assert planted_positive in flagged
assert not false_positives_on_honest_entities
print("VERIFIED:", metrics_verbatim)   # paste this line into the README
```
