# corepulse-mlx-v4

> **Note:** Despite the repository name suggesting a CorePulse/MLX project, the actual codebase is an Elixir/Python multi-language agent framework called "Hypergraph Agents Umbrella." The repo name is a misnomer.

## What this actually is

An Elixir umbrella application implementing Agent-to-Agent (A2A) communication with a companion Python agent. Uses NATS for distributed event streaming, Phoenix for the web layer, and Docker Compose to orchestrate the full stack.

## Components

| Component | Language | Description |
|---|---|---|
| `apps/a2a_agent_web` | Elixir/Phoenix | A2A protocol handler, agent registry, workflow engine |
| `agents/python_agents/minimal_a2a_agent` | Python/FastAPI | Minimal A2A-compliant agent for interop testing |
| NATS server | -- | Message broker for cross-language event streaming |
| Prometheus + Grafana | -- | Metrics collection and dashboards |

## Stack

- Elixir >= 1.16, Phoenix
- Python >= 3.9, FastAPI, uvicorn
- NATS 2.10
- Docker Compose

## Quick start

```bash
# Start the full stack (Elixir, Python, NATS, Prometheus, Grafana)
docker compose up --build

# Or start components individually:
# Elixir agent
cd apps/a2a_agent_web && mix deps.get && mix phx.server

# Python agent
cd agents/python_agents/minimal_a2a_agent
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 5001
```

## A2A message schema

| Field | Type | Required | Description |
|---|---|---|---|
| type | string | Yes | `task_request`, `result`, `status_update`, `agent_discovery`, `negotiation` |
| sender | string | Yes | Agent ID |
| recipient | string | Yes | Agent ID |
| payload | map | Yes | Message-specific data |
| task_id | string | No | Task identifier |
| timestamp | string | No | ISO 8601 |

## Endpoints

| Method | Path | Description |
|---|---|---|
| GET | `/api/agent_card` | Returns agent metadata for discovery |
| POST | `/api/a2a` | Receives A2A messages, validates, triggers orchestration |
| GET | `/metrics` | Prometheus-compatible metrics |

## Observability

- Prometheus scrapes both agents at `/metrics`
- Grafana available at `http://localhost:3000` (default: admin/admin)
- Metrics: `a2a_messages_total`, `a2a_orchestrations_total`, `a2a_errors_total`

## Testing

```bash
make test          # Run all tests (Elixir + Python)
make test-elixir   # Elixir tests only
make test-python   # Python tests only
make lint          # Lint both stacks
```

## Status

Prototype. The A2A protocol handles task requests, agent discovery, and negotiation messages. Streaming task progress is implemented. The Python agent is minimal (stub responses for discovery and negotiation). No production deployment has been done.

## License

MIT
