# Migration phases

**Pinned.** These numbers are the local-agent migration, not the product phases. The release plan is [00-product-phases](./00-product-phases.md): Phase 2 is platform MCP guidance, with no stored connector config. Do not start the next slice on this map.

**Status:** Discord path exists on the `test` branches and in this repo. Phase 1 freeze still holds. `serve`, `run-job`, `run_job_now`, and `Dockerfile` / `deploy/discord/` are in this repo. The customer image is `ghcr.io/truss-security/truss-agent:1.1.0`. Dashboard Agent 2 and Server MCP store and read secret-free runners, connections, and jobs ([08](./08-cloud-served-agent-config.md)). Local search tools are still shipped. Slack, Teams, SIEM, and the live-doc swap are not done.  
**Product definition:** [01-what-is-agent-mcp](./01-what-is-agent-mcp)

Do **not** execute [docs/07](../../07-unified-agent-delivery-architecture.md) as written. That plan keeps the seven local search tools. 01 wins: those tools are a duplicate Server MCP and will be sunset, not extended.

## Order

```
1 Identity freeze        docs done; freeze still in effect
2 Delivery foundation    Discord serve / run-job done; Slack/Teams later
3 Agent control plane    run_job_now done; local list / upsert / push later
4 Sunset search          local search tools still shipped
5 Widen destinations     not started (SIEM → EDR → SOAR → NGFW)
6 Catalog cleanup        live README, guides, and root docs still the hybrid
Cloud config             Discord slice shipped ([08](./08-cloud-served-agent-config.md))
```

Add Agent **value** before deleting search so the package is never “doctor only.” Swap **live docs** after the identity is true in code (phase 6, with earlier drafts staying here).

## Phase 1 — Identity freeze

**Docs only.** [02](./02-identity-freeze), [AGENTS.md](./AGENTS.md), [03](./03-dual-server-host).

- Freeze: no new investigation tools
- Live README / `docs/01–07` / `config/` untouched
- Dual-server picture recorded, not applied to sample configs

## Phase 2 — Delivery foundation

**Docs:** [05-config-and-secrets](./05-config-and-secrets) · [06-how-intel-is-pulled](./06-how-intel-is-pulled) · [07-chat-and-serve](./07-chat-and-serve)

Absorb **truss-agent** chat path into this package:

- Config bundle: `.env` holds secrets; `connections.json` / `jobs.json` hold env **names** only
- Discord adapter is in. Slack / Teams are still later in this phase (parity, not the full SIEM matrix)
- `truss-mcp serve` + `run-job` — scheduler, no LLM
- Offline path: hand-written `config/*.json` + `.env`. Customer path: Agent 2, which does not copy webhook URLs into the zip

Internal pull for jobs: SDK/REST (public routes only), not a new MCP search catalog. Discord vertical slice in [07](./07-chat-and-serve) is in the repo. Slack and Teams are still later in this phase. The customer editor is Agent 2, not a hand-written JSON migrator.

## Phase 3 — Agent control plane

Local stdio tools (names illustrative):

- Connections: list / get / upsert / enable / test
- Jobs: list / get / upsert / enable / run-now / reload
- Delivery: push to a **named** connection (product ids or last-known payload)

Host investigates via **Server MCP**. Optional `push_search_to_connection` is delivery-only (FilterQL in → push out), not a browse-results tool.

**Discord slice implemented:** [`run_job_now`](./09-run-job-now.md) (same as CLI `run-job`). Listing and saving jobs for the signed-in user is on **Server MCP** ([08](./08-cloud-served-agent-config.md)), not on this package’s stdio server. Local list / upsert / push-by-id are still later.

Still do not add `lookup_ioc` / `search_threats` clones here.

## Phase 4 — Sunset local search

- Default `truss-mcp search` to hosted Server MCP tools only
- Remove fetch tools from Agent `tools/list` (`search_products*`, iterate, STIX get/search)
- Keep non-fetch FilterQL helpers only if they still earn their keep
- Deprecation window: one minor with warnings, then removal — not “legacy forever”
- Investigation on stdio-only hosts: bridge to `https://api.truss-security.com/mcp`

## Phase 5 — Widen destinations

After chat + control plane work: SIEM, then EDR, SOAR, NGFW. Adapter list and EDL semantics can stay in docs/07 until copied into this folder.

## Phase 6 — Catalog cleanup

Now it is honest to replace live docs:

- Root README, AGENTS.md, package description
- `docs/01–07` and guides (`truss-agent-vs-mcp.md` becomes “unified local agent”)
- `config/` dual-server samples; stdio sample is Agent, not search
- `server.json` / Smithery: stop listing this package as hosted investigation MCP
- truss-docs + dashboard: Server MCP vs install Agent
- Deprecate **truss-agent** as a second daemon

## Cloud-served agent config

**Docs:** [08-cloud-served-agent-config](./08-cloud-served-agent-config.md)

Discord slice is shipped on the `test` branches, ahead of phases 4–6. Supabase holds **your** secret-free runners, connections, and jobs. Server MCP can list them and save a Docker Discord job. The container pulls `GET /delivery/config?runner=` and still binds `.env` locally. No destination secrets and no Discord POST on hosted `/mcp`.

## Cross-repo

| Repo | Where | What |
|------|------|------|
| truss-api `test` | shipped for Discord | Server MCP investigation plus `list_agent_delivery` and `get_discord_delivery_setup`. `GET /delivery/config` |
| truss-dashboard `test` | shipped for Discord | Agent 2 page. Supabase `delivery_runners`, `delivery_connections`, `delivery_jobs` |
| this repo | shipped for Discord | `serve`, `run-job`, `run_job_now`, remote bundle pull, image `ghcr.io/truss-security/truss-agent:1.1.0` |
| truss-agent | phases 2–6 | port, then deprecate |
| truss-docs | phase 6 | separate Server vs Agent pages |

No push APIs on hosted `/mcp`. That would put customer destination secrets in Truss cloud.

## Still open

- Slack / Teams adapters
- Deleting `src/tools/` search handlers
- Rewriting the public README, guides, and `docs/01–07`
- Local stdio list / upsert / push tools (phase 3). `run_job_now` is the one that exists
- SIEM, EDR, SOAR, NGFW (phase 5)
