# Cloud-served agent config

**Status:** Pinned product Phase 3. Discord slice exists on truss-api `test` and truss-dashboard `test`. Not the initial release ([00-product-phases](./00-product-phases.md)). Do not extend it.  
**Depends on:** [01-what-is-agent-mcp](./01-what-is-agent-mcp.md), [05-config-and-secrets](./05-config-and-secrets.md), [07-chat-and-serve](./07-chat-and-serve.md)

Truss stores **your** Agent runners, connections, and jobs. Server MCP can list them and can save a Docker Discord job. Secrets and the Discord POST still run only on the customer host.

This does **not** put Discord webhook URLs in Truss cloud. It does **not** add `push_to_discord` to hosted `/mcp`.

Customer image: `ghcr.io/truss-security/truss-agent:1.1.0`.

---

## Why

Operators edit filters and destinations in one place (dashboard Agent 2, or a host that calls Server MCP), then run the same bundle on a SOC host without copying JSON by hand. A host can ask “what jobs do I have?” with the same identity as investigation, and Truss still never sees the webhook.

Local JSON plus `.env` remains the offline format. The customer default is the remote bundle.

---

## Split

| On Truss (Supabase / API / dashboard) | Stay on the host (`.env` / `env.template`) |
|---------------------------------------|--------------------------------------------|
| Runner name and type (`docker`, `manual`, `n8n`, `zapier`, `make`, `tines`) | Ability to POST to Discord |
| Connection name, destination (`discord`), `secret_env` (the **name** only) | The value of that variable |
| Job name, FilterQL, interval, enabled, secret-free `spec` | `TRUSS_API_KEY` |

Env **names** are a contract (“this job needs `DISCORD_WEBHOOK_ALERTS` locally”), not secrets. Env **values** never sync to Truss.

If the API stored `webhookUrl`, Truss would become a vault of customer destinations — the same failure as hosting Agent push on `/mcp`.

---

## What is stored

Schema lives in truss-dashboard (`supabase/migrations/20261018140000_delivery_runners.sql`). The API only reads and writes it.

| Table | Rows |
|-------|------|
| `delivery_runners` | Per user. `name`, `type`, `enabled`, optional description. Export hash for the Agent 2 zip. |
| `delivery_connections` | Per user. `name`, `destination`, `secret_env`, `enabled`. |
| `delivery_jobs` | Per user, one runner, one connection. FilterQL, `interval_minutes`, `enabled`, `spec` jsonb. `spec` rejects `http://` and `https://`. |

Row-level security is per `user_id`. Names are lowercase slugs.

`GET /delivery/config?runner=<name>` and `GET /delivery/config/{id}` (API key) return the on-disk bundle shape: `agent`, `connections` (`webhookUrlEnv`), `jobs` (`formatVersion: 2`). The bundle includes Docker Discord jobs for that runner. Other runner types and destinations are omitted until the image can run them.

---

## Server MCP

Same OAuth or API key user as investigation. Tools return **only that user’s** rows. They do not POST to Discord and they reject webhook URLs in arguments.

| Tool | Behavior |
|------|----------|
| `list_agent_delivery` | Connections, runners, and jobs: names, destination, filter, interval, enabled, `secretEnv`. No secret values. |
| `get_discord_delivery_setup` | Recipe for `scheduler` = `zapier`, `make`, `n8n`, `tines`, or `docker`. Args are filter, interval, and scheduler. When `scheduler` is `docker` and the caller has a user id, the API saves a runner, connection (`DISCORD_WEBHOOK_ALERTS`), and job, then returns `quickStart` (remote compose + `.env`) and `files` (mounted JSON, remote left unset). |

Dashboard **Agent 2** (`/agent-2`) is the editor: create runners, connections, and jobs, then download a zip.

| Download | Files | Runtime |
|----------|-------|---------|
| Short start | `compose.yaml`, `env.template` | `TRUSS_DELIVERY_REMOTE=1`, `TRUSS_DELIVERY_RUNNER=<name>`. Image line is the GHCR tag. No config volume. |
| Offline | compose with `./config` mounted, `env.template`, `connections.json`, `jobs.json`, `agent.json` | Leave `TRUSS_DELIVERY_REMOTE` unset. |

The MCP recipe uses `.env` for the same two starts. Agent 2 names that file `env.template`. Both set the webhook lines blank.

There is no general `upsert_my_agent_bundle` tool. The Docker path of `get_discord_delivery_setup` is the one Server MCP write. Other edits go through Agent 2.

---

## Local runtime

```
Agent 2 or get_discord_delivery_setup
        │
        ▼
Supabase (secret-free runner, connection, job)
        │
        │  x-api-key
        ▼
GET /delivery/config?runner=<name>
        │
        ▼
container (ghcr.io/truss-security/truss-agent:1.1.0)
        ├─ resolve webhookUrlEnv from env (fail closed if unset)
        ├─ POST /product/search
        └─ POST Discord from this machine
```

`TRUSS_DELIVERY_REMOTE=1` selects that pull inside `serve` and `run-job` (`src/delivery/remote-config.ts`). A job-only change is `docker compose restart`. A new webhook env name is a line in the env file and `docker compose up -d --force-recreate`.

Offline JSON in `config/` still runs when remote mode is unset. Engineering compose in this repo builds `truss-agent:local`. Customers pull the GHCR tag.

---

## Two-server host

```
Cursor / Claude
  ├─ Server MCP     search intel, list my jobs, save a Docker Discord job
  └─ Agent MCP      run_job_now / serve
                    secrets only in local env
```

Example: `list_agent_delivery` shows job `discord-feed` on runner `prod-docker` → local `run_job_now` with that **name**, or the container runs it on its interval. The webhook never crosses Truss or the chat transcript.

---

## Still open

- Slack, Teams, and any destination other than Discord in the bundle
- Local stdio list / upsert / push tools in this package (`run_job_now` is the one that exists)
- A `truss-mcp sync` subcommand (pull is env-driven inside `serve` / `run-job`, not a separate command)
- Path B in the Discord journey (Truss stores the webhook and POSTs). That is a different product decision and is not this design
- Sunset of the local search tools, and the live README swap ([04](./04-migration-phases.md) phases 4 and 6)

`POST /agent-data` stays the older named-filter lookup. Delivery uses `/delivery/config` and the three tables above. Do not teach the agent to call `/agent-data` as this bundle.

---

## Rules

1. Cloud JSON is the env-ref schema only. Do not persist inline `webhookUrl` into Postgres.
2. Discovery and recipe text are not delivery. No destination execution in Lambda.
3. Server MCP tools are the caller’s configs only.
4. Secrets never appear in MCP tool arguments, logs, or API responses.
