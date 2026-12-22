# Linear AI Agent

**Status:** early prototype (2026). Not actively maintained.

A self-hosted FastAPI service that connects a Linear workspace to a local LLM backend ("Hermes"). Mention the agent or delegate an issue, and it runs on the issue, emits progress as Linear agent activities, and posts a response.

## What it does

- Receives Linear webhooks on `POST /linear/webhook` and `/webhook/linear` (port 8660) and `/health`.
- Verifies webhooks with HMAC-SHA256, an optional IP allowlist, and an optional team allowlist; ignores its own comments/activities to avoid loops.
- Runs Linear Agent Session and Activity flows: acknowledges quickly, emits thought/action/response activities, and posts the result back to the issue.
- Async `LinearClient` for GraphQL; Hermes API client for reasoning; OAuth token preferred over API key when both are set.
- Native mode (`HERMES_NATIVE_MODE=1`): one Hermes session per Linear session, todo-to-plan projection, and delta context.
- Injects issue/project context, workspace guidance, sibling project issues, blocker relations (`LINEAR_DEFER_ON_BLOCKERS`), threaded-comment deltas and watermarks, and truncated conversation summaries.
- Role prompts: Architect (decompose/plan) or Worker (implement), selectable with `AGENT_ROLE`, loaded from `architect_prompt.txt` / `worker_prompt.txt`.
- Sliding-window webhook rate limiting, activity timeouts, LLM retry/backoff, and systemd user unit examples.

## Requirements

- Python 3.11+
- A Linear workspace with an OAuth app / API key and webhook access
- A running Hermes API-compatible LLM endpoint (default `http://127.0.0.1:8642/v1`)

## Configuration

Copy `.env.example` to `.env` and fill in values. Never commit `.env` or real credentials.

| Variable | Default | Description |
| --- | --- | --- |
| `LINEAR_API_KEY` | empty | Linear personal API key |
| `LINEAR_OAUTH_TOKEN` | empty | Linear OAuth token; preferred over API key for Agent Session/Activity APIs |
| `LINEAR_WEBHOOK_SECRET` | empty | HMAC-SHA256 signing secret from Linear webhook settings |
| `LINEAR_AGENT_BOT_NAME` | `Hermes` | Agent display name; used for self-loop prevention |
| `LINEAR_AGENT_USER_ID` | empty | Agent's Linear user UUID, if known |
| `LINEAR_TEAM_IDS` / `ALLOWED_TEAM_IDS` | empty | Comma-separated team allowlist |
| `LINEAR_ENFORCE_IP_ALLOWLIST` | `true` | Restrict webhook senders to known Linear IPs |
| `ALLOWED_IPS` | empty | Extra comma-separated IP allowlist |
| `HERMES_API_URL` | `http://127.0.0.1:8642/v1` | Hermes API endpoint |
| `HERMES_API_KEY` | empty | Hermes API key |
| `HERMES_MODEL` | `hermes-agent` | Model name sent to Hermes |
| `AGENT_WORKDIR` | `~/linear-agent/workspace` | Working directory for Hermes tools |
| `AGENT_ROLE` | `architect` | `architect`, `worker`, or `legacy` |
| `HERMES_NATIVE_MODE` | `false` | One Hermes session per Linear session |
| `LINEAR_DEFER_ON_BLOCKERS` | `true` | Defer work while blocking issues remain open |

## Development and tests

```bash
uv sync --dev
uv run pytest -q
```

The test suite covers webhook gate/finalization logic, Hermes native mode and todo/plan mapping, issue relations and blocker deferral, PR URL extraction, project/guidance prompt context, prompted-turn context resolution, and threaded comment deduplication. It does not call Linear or a live LLM.

Run locally:

```bash
uv run uvicorn linear_agent:app --host 127.0.0.1 --port 8660
```

## Deployment

The repository includes generic systemd user units (`linear-agent-user.service`, `linear-worker-user.service`) and helper scripts in `bin/`. Paths use systemd's `%h` home placeholder and an environment file at `~/linear-agent/.env` (or edit the unit to match your layout).

## Architecture

```
Linear webhook -> FastAPI (HMAC verify, IP allowlist, rate limit)
  -> AgentWebhookHandler (dedupe, self-loop guard, team filter)
  -> LinearClient (GraphQL) / Hermes API (LLM)
  -> TaskProcessor (context, plan, activities, retries, keepalive)
  -> Linear Agent Session activities and replies
```

## Known limitations and security notes

- The application is a single ~4,000-line module (`linear_agent.py`); splitting it into packages would be the next refactor.
- The agent prompt tells the model that `LINEAR_API_KEY` is available in its environment for Linear GraphQL calls (the literal value is not interpolated). Run the Hermes environment with appropriate isolation and review prompts before exposing this service to untrusted issue content.
- `.env.example` contains placeholders only; all real credentials belong in an untracked `.env` or a secret manager.
- The earlier subagent/CodingBridge delegation described in older notes is not implemented in the current code.
