# Hosted Truss MCP — OAuth & subscription tiers

**Status:** Current architecture (deployed)  
**Audience:** Truss engineering, partners, MCP registry maintainers  
**Last updated:** July 2026

---

## Executive summary

Truss exposes a **hosted MCP endpoint** on the API hostname. Cursor, Claude Desktop, and other remote MCP clients connect with **OAuth 2.1 + PKCE**. Growth, Scale, and Enterprise accounts can consent; **Community cannot**.

| Environment | MCP URL | Protected-resource metadata |
|-------------|---------|------------------------------|
| **Production** | `https://api.truss-security.com/mcp` | `https://api.truss-security.com/.well-known/oauth-protected-resource` |
| **Test** | `https://api-test.truss-security.com/mcp` | `https://api-test.truss-security.com/.well-known/oauth-protected-resource` |

**Not MCP:** `https://truss-security.com/mcp` and `https://www.truss-security.com/mcp` serve the marketing site. Do not list those URLs for hosts or registries.

Implementation lives in the **Truss API service** (hosted `/mcp`) and the **Truss dashboard** (`/oauth/consent`). Supabase is the OAuth authorization server. This package (`truss-agent-mcp`) does **not** host that endpoint; it ships:

1. **Remote-first docs and configs** for Cursor / Claude / registries
2. **`truss-mcp validate-remote`** — OAuth + MCP doctor for the hosted URL
3. **Local stdio MCP** (`truss-mcp mcp`) — legacy / air-gap path with `TRUSS_API_KEY` → REST

---

## Two MCP surfaces

| | **Remote (recommended)** | **Local stdio (legacy / air-gap)** |
|--|--------------------------|-------------------------------------|
| **URL / transport** | `https://api.truss-security.com/mcp` (Streamable HTTP) | stdio via `truss-mcp mcp` |
| **Auth** | OAuth Bearer (or `x-api-key` for legacy remote) | `TRUSS_API_KEY` in host env |
| **Who can use** | Growth+ (Community blocked at consent) | Anyone with an eligible API key |
| **Tool set** | **5** hosted tools (source of truth for registries) | **7** FilterQL-oriented tools over REST |
| **Metering** | API Gateway usage plans + MCP eligibility gates | REST quotas via the API key |
| **Owned by** | Truss API + dashboard consent | this npm package |

```mermaid
flowchart TB
  subgraph hosts [Cursor_Claude_Registries]
    Host[MCP host]
  end

  subgraph apiSvc [Truss_API_service]
    MCP["POST /mcp"]
    Meta["/.well-known/oauth-protected-resource"]
    Tools5[Five hosted tools]
    MCP --> Tools5
    Meta --> AS[Supabase AS]
  end

  subgraph dash [Truss_dashboard]
    Consent["/oauth/consent Growth plus"]
  end

  subgraph thisPkg [truss-agent-mcp]
    Validate[validate-remote]
    Stdio["truss-mcp mcp stdio legacy"]
  end

  Host -->|"primary: URL plus OAuth"| MCP
  Host -->|"401 then discovery"| Meta
  AS --> Consent
  Validate -->|"doctor"| MCP
  Stdio -->|"TRUSS_API_KEY"| REST["REST /product/search"]
```

---

## Hosted tool catalog (registry source of truth)

| Tool | Purpose |
|------|---------|
| `lookup_ioc` | Pivot on one IOC value |
| `search_threats` | Structured product discovery |
| `get_product` | Product detail as JSON |
| `get_product_stix` | Product detail as STIX 2.1 |
| `search_stix` | Search results as STIX 2.1 |

Local stdio tools (`search_products`, `validate_filter_expression`, …) are documented in [04 — MCP tool catalog](./04-mcp-tool-catalog.md). Registries and partner integrations should advertise the **hosted** five-tool surface.

---

## OAuth flow (Cursor / Claude / partners)

```mermaid
sequenceDiagram
  participant Client as MCP_Client
  participant MCP as api.truss-security.com/mcp
  participant AS as Supabase_AS
  participant User as Truss_User

  Client->>MCP: MCP request without token
  MCP-->>Client: 401 plus WWW-Authenticate
  Client->>MCP: GET /.well-known/oauth-protected-resource
  MCP-->>Client: authorization_servers scopes
  Client->>AS: Authorization Code plus PKCE
  Note over Client,AS: resource=https://api.truss-security.com/mcp
  AS->>User: Login plus dashboard consent
  AS-->>Client: access_token
  Client->>MCP: tools/call Bearer token
  MCP-->>Client: Result or 403/429
```

**OAuth `resource` (RFC 8707):** use `https://api.truss-security.com/mcp` (or the matching test URL).

### Compliance baseline (resource server + refresh)

| Check | Expected |
|-------|----------|
| PRM `scopes_supported` | Supabase-supported only (`openid`, `email`, `offline_access`) — never `mcp:read` |
| Missing Bearer | `401` + `WWW-Authenticate` with `resource_metadata` and `scope` |
| Invalid/expired Bearer | `401` + `error="invalid_token"` (RFC 6750) so hosts **refresh**, not rediscover |
| AS grants | `grant_types_supported` includes `refresh_token` |
| Doctor | `truss-mcp doctor --remote --strict-oauth` runs a **refresh_token round-trip** after code exchange; `--save-token` persists access + rotated refresh as JSON |

Hosts that discard DCR `client_id` / `client_secret` force a new consent and proliferate Active Remote Sessions. Prefer stable client identity (CIMD / pre-registration when the AS advertises `client_id_metadata_document_supported`).

### Tier gate

| Tier | Hosted MCP |
|------|------------|
| **Community** | Denied at OAuth consent |
| **Access** | Denied at OAuth consent |
| **Deployment+** | Allowed |
| **Enterprise** | Allowed |

Consent UI: Truss dashboard `/oauth/consent` (Deployment+ via `hasMcpAccess`).

### Dual auth on `/mcp`

Hosted `/mcp` accepts **`Authorization: Bearer`** (OAuth) **or** **`x-api-key`** (legacy remote / automation). REST and the public SDK remain API-key only.

---

## Partner / registry integration

Partners (SIEM/SOAR, custom agents) must **not** fork this package as their primary integration. They connect to the same hosted URL:

```json
{
  "mcpServers": {
    "truss": {
      "url": "https://api.truss-security.com/mcp"
    }
  }
}
```

Machine-readable listing: [../config/mcp-registry.json](../config/mcp-registry.json).

Validate before publish or certification:

```bash
truss-mcp validate-remote https://api.truss-security.com/mcp --strict-oauth
# or: truss-mcp doctor --remote --strict-oauth
```

---

## Relationship to this package

| Concern | Where |
|---------|--------|
| Hosted server, metering, eligibility | Truss API service |
| OAuth consent UX | Truss dashboard |
| OAuth doctor / CLI / legacy stdio | **truss-agent-mcp** (this repo) |
| Product narrative for in-app assistants | Keep dashboard product docs in sync |

Shared principles: default ~7-day search windows, Community excluded from MCP product access, no API keys in tool arguments.

---

## Security

- Prefer OAuth for interactive hosts so API keys never sit in `mcp.json`
- Tokens are process-local unless the user explicitly `--save-token` for debugging
- Use `maskSecret()` for any credential preview in CLI output
- Report vulnerabilities per [SECURITY.md](../SECURITY.md)

---

## Cross-repo follow-ups

See [06 — Cross-repo OAuth checklist](./06-cross-repo-oauth-checklist.md).

---

## References

- [MCP Authorization (2025-11-25)](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)
- [Local server architecture](./01-reference-server-architecture.md)
- [Local tool catalog](./04-mcp-tool-catalog.md)
- [Public API contract](./02-public-api-contract.md)

---

**Prev:** [04 — MCP tool catalog](./04-mcp-tool-catalog.md) · **Next:** [06 — Cross-repo checklist](./06-cross-repo-oauth-checklist.md) · [Docs index](./README.md)
