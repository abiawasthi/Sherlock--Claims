# Sherlock--Claims
Claim Analysis and Fraud detection

# Project Plan and Timeline
https://claude.ai/artifact/AiTikrQqBe1p2CqmPJtRkb#002767dc-5cb3

# Application Architecture
https://claude.ai/artifact/C4DRwdq3XPGd1tg2eyighC



# Agent tools: `propose_case_action` and `generate_report`

Two tools an LLM agent can call (package `sherlock_tools/`). Each tool is a plain
Python function with a typed pydantic input and output; there is no agent loop here.

| Tool | What it does |
|---|---|
| `propose_case_action` | Builds the final case package for a claim or provider (evidence, totals, risk-level and rule counts, priority) and stores it as `pending_approval`. It saves **nothing** to case notes or the review queue. |
| `generate_report` | Writes an Excel (`.xlsx`) or PDF report from case packages and/or extra findings. Every sheet and page is marked as draft risk indicators. |

**Approval gate.** `record_analyst_decision` (or `python -m sherlock_tools.analyst_cli approve|reject`)
is the only path that saves a case note or review-queue entry. It is deliberately not exposed to the agent.

## Setup (VS Code)

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
pytest
python -m examples.demo_agent_calls
```

`.vscode/` enables the Test Explorer and has launch configs for the demo and the analyst CLI.

## Wiring into an agent

```python
from sherlock_tools import tool_definitions, call_tool

tools = tool_definitions()               # [{"name", "description", "input_schema"}, ...]
result = call_tool(name, arguments)      # validates input, returns a JSON-safe dict or {"error": ...}
```

## Configuration

| Env var | Default | Purpose |
|---|---|---|
| `SHERLOCK_DATA_DIR` | `.sherlock_data` | Case packages, `case_notes.jsonl`, `review_queue.jsonl` |
| `SHERLOCK_REPORT_DIR` | `reports` | Where reports are written (the agent cannot choose the folder) |

Storage is a local JSON-file store behind the `CaseStore` protocol, so it can be swapped for a database later.
