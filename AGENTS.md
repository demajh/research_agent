# Agent guide

For coding agents (Claude Code, Codex, Cursor, OpenClaw and others) that run this project or change it.

## What it is

A LangGraph agent that reads each day's new arXiv papers, triages them against interests written in plain English,
and, for papers that ship code, builds the code in a network-disabled Docker container and runs a small benchmark.
The result is a daily email digest. Package: `arxiv_method_agent` under `src/`.

## Running it

- Python 3.11+, Docker running, and `ANTHROPIC_API_KEY` set. Email and S3-compatible storage are optional
  ([docs/configuration.md](docs/configuration.md), [docs/storage-and-email.md](docs/storage-and-email.md)).
- `python -m venv .venv && source .venv/bin/activate && pip install -e .`
- `cp configs/interests.example.yaml configs/interests.yaml`, edit the interests, then
  `PYTHONPATH=src python -m arxiv_method_agent.main run --config configs/interests.yaml`.
- `scripts/run_daily.sh` is the cron entry point.

## Changing it

- The graph is in `src/arxiv_method_agent/graph.py`, its steps in `nodes.py`, prompts in `prompts.py`, and the model
  calls in `llm.py`. [docs/architecture.md](docs/architecture.md) explains the flow and the three-tier benchmarking
  policy.
- Lint with `ruff` (line length 100).
- Benchmarked code runs only inside the sandbox in `docker_runner.py`; keep network disabled there.

## Asking for something

Open an issue at https://github.com/demajh/research_agent/issues with what you were trying to do. Issues from agents
are read and answered like anyone else's.
