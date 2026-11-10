# Local Agent MCP — plan

**Current strategy:** [00-product-phases](./00-product-phases.md). Active platform MCP work is truss-api `documentation/plans/platform-mcp-phase1/` (setup guidance). Stored customer config is `documentation/plans/platform-mcp-phase2/`. This folder is the later local-agent design. Do not start the next slice here.

Target identity for **this repo**, written here so we do not rewrite shipped README, guides, or `docs/01–07` until that later work is the release.

**Live product docs stay as they are.** They still describe the hybrid (hosted-MCP client + local FilterQL search).

**Already built, and pinned:** Discord delivery in this repo. Customer image `ghcr.io/truss-security/truss-agent:1.1.0`. Agent 2 and Supabase delivery rows on the dashboard `test` branch. Server MCP list/save of that config on the API `test` branch. See [08](./08-cloud-served-agent-config.md). That is product Phase 3, not the initial offering.

**Truss 2.0 north star (pinned):** [11-optimal-customer-product](./11-optimal-customer-product.md). Use it when 01 / 07 / 10 disagree about the local agent. It does not override [00](./00-product-phases.md).

| Doc | Role |
|-----|------|
| [00-product-phases](./00-product-phases.md) | Release strategy. Wins over the phase numbers in the docs below |
| [01-what-is-agent-mcp](./01-what-is-agent-mcp) | Why: Server MCP vs Agent MCP; what belongs here (Truss 2.0) |
| [AGENTS.md](./AGENTS.md) | How agents should work during the migration (freeze overrides shipped docs) |
| [02-identity-freeze](./02-identity-freeze) | Phase 1: freeze rules, what not to add, what not to rewrite yet |
| [03-dual-server-host](./03-dual-server-host) | Intended Cursor/Claude setup: two MCP servers |
| [04-migration-phases](./04-migration-phases) | Older local-agent migration slices (not the product phases in 00) |
| [05-config-and-secrets](./05-config-and-secrets) | Phase 2: env refs, bundle, migrate from dashboard/agent JSON |
| [06-how-intel-is-pulled](./06-how-intel-is-pulled) | Phase 2: internal SDK/REST; not a search catalog |
| [07-chat-and-serve](./07-chat-and-serve.md) | Phase 2: Discord/Slack/Teams, `serve`, `run-job` |
| [08-cloud-served-agent-config](./08-cloud-served-agent-config.md) | Pinned Phase 3: Supabase runners/connections/jobs; Server MCP lists them; container pulls the bundle |
| [09-run-job-now](./09-run-job-now.md) | Phase 3 slice: MCP `run_job_now` (Discord, job name only) |
| [10-customer-path](./10-customer-path.md) | Earlier no-Cursor CLI path (clone + `serve`); superseded for product questions by 11 |
| [11-optimal-customer-product](./11-optimal-customer-product.md) | Pinned Truss 2.0: query Truss, AI wires Discord/SIEM/etc.; TAXII + Docker collector + optional local MCP |

Customer journeys (prompts + MVP build split): [`../customer-journeys/`](../customer-journeys/) — [01-discord-channel](../customer-journeys/01-discord-channel.md), [02-splunk-job](../customer-journeys/02-splunk-job.md).

Older destination matrix (SIEM/EDR/…): [../../07-unified-agent-delivery-architecture.md](../../07-unified-agent-delivery-architecture.md). Useful for phase 5. Do **not** follow it where it keeps the seven local search tools — [01](./01-what-is-agent-mcp) wins.
