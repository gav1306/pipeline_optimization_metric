# LLM Pipeline Optimization

A natural-language-to-SQL analytics pipeline: ask a question in plain English, get an answer computed from a SQLite dataset. A Next.js dashboard streams the original and the optimized pipeline side by side.

**Live:** [assignment-v0-2.vercel.app](https://assignment-v0-2.vercel.app)

It takes an existing baseline that failed every benchmark prompt and makes it reliable. The baseline is kept, bugs intact, in `backend/src/services/baseline` so the two can be compared fairly.

## Results

Measured on 12 benchmark prompts with `backend/scripts/compare_pipelines.py`:

| | Baseline | Optimized |
| --- | --- | --- |
| Success rate | 0% | 91.7% (11 of 12) |
| End-to-end tests | 0 of 5 | 5 of 5 |
| Average latency | 8.4 s per failure | 11.0 s per success |
| Average tokens | not counted | 1,595 |

The gain is reliability, not raw speed: the baseline failed every prompt, so its latency is not a fair comparison.

## What changed

- **SQL validation.** `sqlglot` parses every query; writes, multiple statements and unknown tables or columns are blocked, and a row limit is added. The database is also opened read-only.
- **Schema-aware prompts.** Tables, columns and sample values are passed to the model so it stops inventing column names.
- **Clear refusals.** Questions the data can't answer return a fixed refusal instead of a guess.
- **Observability.** JSON logs per stage with request ID, timing and token use.
- **Streaming.** FastAPI sends each pipeline stage to the browser over server-sent events.
- **Dashboard.** Side-by-side comparison, run history, and a multi-turn chat that shows the SQL behind each answer.
- **Tests.** 42 unit tests that need no network or API key, alongside 5 end-to-end tests against the real model.

## Stack

Python, FastAPI, SQLite, sqlglot, OpenRouter, Next.js, TypeScript, TanStack Query, Recharts, Tailwind CSS, Docker

## Run it locally

See [`docs/SETUP.md`](docs/SETUP.md). You need Python 3.13+, Node.js, pnpm, an OpenRouter API key and the Kaggle dataset linked there.

## More detail

- [Solution notes](docs/SOLUTION_NOTES.md): changes, benchmarks and tradeoffs
- [Production checklist](docs/CHECKLIST.md): validation, security and testing
- [Issues audit](docs/ISSUES.md): problems found in the baseline
