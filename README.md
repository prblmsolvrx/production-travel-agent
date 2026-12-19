# Production Travel Agent (OpenAI Agents SDK)

A multi-agent Python system built with the **OpenAI Agents SDK** demonstrating typed structured outputs, tool orchestration, input/output guardrails, and lifecycle hooks.

## Capabilities

- **Multi-agent architecture:** Specialized travel recommender and research agents coordinated via `travel_agents.py` (`agents_module.py` re-exports safely to avoid shadowing the `agents` package).
- **Structured outputs:** Pydantic v2 schemas in `models.py` for validated agent responses.
- **Tool integration:** Modular tool definitions in `tools.py`.
- **Guardrails:** Input and output safety/validation checks in `guardrails.py`.
- **Lifecycle hooks:** Execution instrumentation and logging hooks in `hooks.py`.

## Project Layout

```text
.
├── main.py                # CLI / entrypoint
├── example_usage.py       # End-to-end usage examples
├── travel_agents.py       # Agent definitions & handoffs
├── agents_module.py       # Import-safe re-export wrapper
├── models.py              # Pydantic data models
├── tools.py               # Tool functions
├── guardrails.py          # Input/output validation guardrails
├── hooks.py               # Runtime hooks
├── requirements.txt       # Dependencies
├── QUICKSTART.md          # Fast setup guide
└── PROJECT_SUMMARY.md     # Design summary
```

## Setup

```bash
git clone https://github.com/prblmsolvrx/production-travel-agent.git
cd production-travel-agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export OPENAI_API_KEY="your-api-key"
python example_usage.py
```

## Dependencies

- `openai-agents>=1.0.0`
- `pydantic>=2.0.0`
- `typing-extensions>=4.0.0`
- `python-dotenv>=1.0.0`

## Roadmap

- Add mocked `pytest` unit tests for `guardrails.py`, `models.py`, and tool wrappers (no live API key required in CI).
- Add GitHub Actions workflow running `ruff`, `mypy`, and `pytest`.
- Consolidate duplicate copy inside `OpenAI-Agents-SDK-Mastery` so this repository serves as the single source of truth.
- Add an `MIT` `LICENSE` file.
