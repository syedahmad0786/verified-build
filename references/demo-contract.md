# The live-demo contract

A demo exists so a non-technical visitor feels the value in under 60
seconds. Input → output. The process stays invisible.

## Rules

1. **Two ways in, one click preferred.** A file uploader AND a primary
   "…or try the sample" button. The sample is the planted-ground-truth data
   — so the demo doubles as a public test the visitor can verify.
2. **Zero API keys for the core path.** Deterministic logic only. If the
   project has an LLM layer, activate it ONLY when the host set a
   `GROQ_API_KEY` secret (check `os.getenv` and `st.secrets`); never ask
   the visitor for a key.
3. **Show the honesty artifacts in the UI.** The held-out metric, the
   baseline comparison, and a red warning when the model does NOT beat the
   baseline on the visitor's own data ("do not trust this forecast").
   Refusals are features: "needs ≥80 rows for a digit test" beats a fake
   verdict.
4. **Brand it.** `from aixcel_brand import brand, footer` — call `brand()`
   right after `st.set_page_config`, `footer()` at the end, copy
   `assets/config.toml` to `.streamlit/config.toml`. Chips list the papers
   and "no API keys".
5. **Downloadable result.** A `st.download_button` for the findings/
   forecast/ranking CSV — visitors keep something.

## Layout convention

```python
left, right = st.columns([1, 2], gap="large")
# left: "1 · Your data" (uploader, sample button, knobs)
# right: "2 · Findings/Forecast/Ranking" (metrics row, table/chart, download)
#        "3 · Why" (the visual explanation — Benford bars, regret curves…)
```

Cache heavy builds with `@st.cache_resource`. Keep session state under a
single key per demo. Cloud-safe means: no Ollama, no vector DBs, no torch
in the default path — if the full project needs them, demo the deterministic
slice and say so in a caption ("the full benchmark runs locally").

## Deploy (Streamlit Community Cloud — user does this once per app)

share.streamlit.io → New app → repo → main → `demo/streamlit_app.py` →
custom subdomain `<name>-live` → Deploy. Every later `git push`
auto-redeploys. Optional: app Settings → Secrets → `GROQ_API_KEY = "…"`
(the user sets secrets themselves — keys never travel through chat).
