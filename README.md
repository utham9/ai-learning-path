# AI Generalist Path — Learning Roadmap

An interactive, single-page learning roadmap for becoming an AI generalist engineer:
6 phases over ~5 months covering prompt engineering, LLM APIs, RAG, agents &
orchestration, evals & production reliability, and ongoing ecosystem intelligence.

**Live page:** https://utham9.github.io/ai-learning-path/

## What it is

A self-contained `index.html` — a React component rendered in the browser via the
React + Babel standalone CDNs. No build step, no dependencies to install. Tracks your
progress with checkboxes (state is per-session, in memory).

## Local preview

Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

Hosted on GitHub Pages from the `main` branch root. Push to `main` to update.
