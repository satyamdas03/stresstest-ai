# StressTest AI

A **Chaos Monkey for deterministic financial engines** — adversarial stress testing powered by LLM scenario generation and synthetic data.

> **Mission:** Automatically discover failure modes in financial advice engines before they reach clients or regulators.

## Why this matters

Wealthtech rules engines are validated with a handful of manual scenarios. That misses combinatorial edge cases, adversarial client profiles, and model-risk blind spots. StressTestAI systematically generates adversarial scenarios, runs the engine, detects failures, and produces audit-ready reports.

## What you can do with it

- Generate 10,000+ adversarial scenarios via LLMs and mutation operators
- Create realistic synthetic client and market data with internal-consistency constraints
- Run black-box or white-box financial engines at scale
- Detect invariant violations, anomalies, and worst-case outcomes
- Cluster failures by root cause and extract minimal failing examples
- Export automated model-risk reports for compliance teams

## Tech stack

- Python 3.11+ · OpenAI / Anthropic APIs · SDV / CTGAN / CopulaGAN
- pydantic · Hypothesis · pytest
- pandas / polars · scikit-learn
- FastAPI · matplotlib / Plotly

## Quickstart (coming soon)

```bash
git clone https://github.com/satyamdas03/stresstest-ai.git
cd stresstest-ai
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python examples/stress_retirement_engine.py --engine http://localhost:8000/calculate
```

## Roadmap

| Phase | Goal | Status |
|---|---|---|
| v0.1 | Scenario schema + engine runner + failure detector | 🚧 In progress |
| v0.2 | LLM adversarial scenario generation | 🔲 Planned |
| v0.3 | Synthetic data with constraint satisfaction | 🔲 Planned |
| v0.4 | Failure clustering + automated reporting | 🔲 Planned |
| v0.5 | Case study on a real financial engine | 🔲 Planned |

## Project spec

See [`PROJECT_SPEC.txt`](PROJECT_SPEC.txt) for the full vision, market gap, build phases, and interview talking points.

## License

MIT © Satyam Das
