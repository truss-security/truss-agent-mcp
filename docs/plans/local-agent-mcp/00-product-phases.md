# Product phases

**Status:** Current strategy. This file wins when it disagrees with [04](./04-migration-phases.md), [08](./08-cloud-served-agent-config.md), or [11](./11-optimal-customer-product.md).  
**Active work:** truss-api `documentation/plans/platform-mcp-phase1/` (MCP answers setup questions). Stored customer config is `documentation/plans/platform-mcp-phase2/` and is not the active release.

The initial release is the platform. Customers learn how to get Truss data into their own systems by asking Truss bot or by calling platform MCP. Truss does not store their connector or runner configuration, and Truss does not push into their environment.

Numbers inside [02](./02-identity-freeze.md)–[09](./09-run-job-now.md) are the older local-agent migration slices. They are not these product phases.

## Phase 1 — complete

What production already is.

| Piece | What it is |
|-------|------------|
| Platform API | Public REST (`/product/search`, STIX, product fetch) |
| Platform MCP | `https://api.truss-security.com/mcp` — investigation tools |
| Platform AI Assistant | Truss bot, also called Mr. T. Dashboard Auto mode hosts the same MCP catalog |

## Phase 2 — current

truss-api calls this work **Phase 1** and keeps it in `documentation/plans/platform-mcp-phase1/`.

Truss bot talks to a human customer and tells them how to set things up.

Build platform MCP so it can answer a wide set of questions about connectors, runners, and the other ways to get Truss data into a customer system. The same answers are what Truss bot says, what the docs say, and what a customer's own agent gets by calling platform MCP.

Phase 2 does **not** store connector or runner config. No per-user jobs, webhook env names, or "here is what you already saved." The customer keeps that state in their own scheduler, SIEM, or notes.

## Phase 3 — pinned

truss-api calls stored customer config **Phase 2** and keeps that plan in `documentation/plans/platform-mcp-phase2/`.

A cut of this already exists on the `test` branches: Docker image `ghcr.io/truss-security/truss-agent:1.1.0`, Agent 2, and Supabase `delivery_runners` / `delivery_connections` / `delivery_jobs`. Server MCP can list that config and save a Docker Discord job. `integration_configs`, `integration_filters`, and `POST /agent-data` are the other deployed store. Details for the delivery cut: [08](./08-cloud-served-agent-config.md).

Leave it. Do not extend it for the initial release. The product intent when we unpin it:

- The customer can save connectors, so Truss bot can say what they have done and remind them how to use it
- History of queries
- A technical account manager: where they are, how long Truss has been with them, and the value delivered ("I have had your back for 18 months")

## Truss 2.0 — pinned (Phase 4)

Truss bot helps push data into the customer environment. The local runtime is this repository: `serve`, `run-job`, `run_job_now`, and the local MCP agent. Design for that stays in [01](./01-what-is-agent-mcp.md)–[11](./11-optimal-customer-product.md) and the [customer journeys](../customer-journeys/).

Do not add destinations, control-plane tools, or a second search catalog here while platform MCP Phase 1 is the release.

## What to do now

| Repo | Now |
|------|-----|
| truss-api | Phase 1 platform MCP (`documentation/plans/platform-mcp-phase1/`): setup guidance for connectors and runners. No new stored customer config. |
| truss-dashboard | Truss bot uses that guidance. Do not grow Agent 2 as a release feature. |
| this repo | Pinned. Keep the Discord runtime that already exists. Do not start the next local-agent slice. |
