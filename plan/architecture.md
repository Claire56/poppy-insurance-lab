# Architecture — Poppy Insurance Lab

Status: proposed, for review. Targets Poppy spec 1.0 and Operations extension v3 (see `00-protocol-survey.md`).

## 1. Deployable units

Four logically separate processes, so trust boundaries are real network boundaries, not function calls:

| Unit | Role in Poppy | Hostname (local) | Contents |
| --- | --- | --- | --- |
| **Evergreen API** | Company resource server | `https://evergreen.test` | `/.well-known/poppy.json`, `/.well-known/oauth-protected-resource`, OpenAPI API, conversation endpoint (Phase 7), operations (Phase 8) |
| **Evergreen Auth** | Company OAuth issuer (Phase 4+) | `https://auth.evergreen.test` | RFC 8414 metadata, authorize, token, revocation, consent page, synthetic customer login |
| **Agent identity host** | Personal Agent's public identity | `https://agent.test` | `agent.json` (CIMD), `jwks.json`, OAuth `redirect_uri` callback |
| **Personal Agent** | Personal Agent runtime | CLI / local process | LangGraph graph, protocol client, key and token store |

Why separate hostnames: `organization.domain` must equal the serving host, and `jwks_uri`/`redirect_uris` must be on the `client_id`'s domain (§3.1, §4.1). Distinct hostnames make those checks meaningful and avoid the port question in survey Q1.

### Local transport (decision D3)

- `.test` hostnames (reserved TLD) in `/etc/hosts` → 127.0.0.1, with a local CA (e.g. `mkcert`) so every URL is real HTTPS (§3 "HTTPS").
- Both sides refuse loopback/private addresses by default (§3 "Redirects and addresses"). A single setting, `POPPY_ALLOW_PRIVATE_ADDRESSES=true`, enables them on purpose, which the spec permits. The validator uses `--allow-private-addresses` for the same reason.
- HTTPX clients trust the local CA via an explicit `verify=` path, never `verify=False`.

## 2. Package layout (refined from the brief)

Only modules for the current phase get created. The full shape:

```text
src/poppy_insurance_lab/
├── protocol/              # Pure Poppy. No LangGraph, no FastAPI, no LLM.
│   ├── discovery.py       # fetch + validate poppy.json, PRM, AS metadata, version choice
│   ├── models.py          # Pydantic models matching the kit's JSON Schemas
│   ├── client_identity.py # CIMD document, JWKS, client assertions (RFC 7523)
│   ├── delegation.py      # delegated keys + delegation JWTs
│   ├── session_signing.py # Session JWT per request; ath
│   ├── session_verification.py  # the §5.2/5.3 checks, returns VerifiedSession
│   ├── fetch.py           # safe metadata fetching: no-redirect mode, size/time limits, address policy
│   ├── oauth.py           # PA side: PKCE, authorize URL, iss check, token/refresh/revoke
│   ├── client.py          # HTTPX transport that attaches headers and handles Poppy errors
│   ├── conversations.py   # Phase 7
│   ├── operations.py      # Phase 8: operation/approval models, Poppy-Approval SF codec
│   └── errors.py          # error codes + JSON bodies
├── company/               # FastAPI apps
│   ├── api/               # Evergreen API app (routes, dependencies)
│   ├── auth/              # Evergreen Auth app (Phase 4)
│   └── agents/            # LangGraph supervisor + specialists (Phase 6)
├── personal_agent/        # LangGraph Personal Agent (Phase 5)
├── security/              # authorization decisions: scopes, ownership, business rules
├── services/              # insurance domain logic (policies, billing, claims)
├── database/              # SQLite schema, repositories, synthetic seed data
└── config.py
```

Rules:

- `protocol/` imports nothing from `company/`, `personal_agent/`, LangGraph or FastAPI. It is tested with no network to an LLM and no paid credentials.
- `security/` is the only place an authorization decision is made. Routes and agent tools call it; LLM output is an input to it, never a decision.
- `services/` takes an already-authorized principal and never re-reads tokens.

## 3. Identity layers and where each is checked

| Layer | Carried by | Verified in | Becomes |
| --- | --- | --- | --- |
| Personal Agent | `iss` + delegation + `jwks_uri` | `protocol.session_verification` (resource), client assertion check (Auth) | `VerifiedSession.client_id` |
| Pseudonymous User | `sub` | same | `VerifiedSession.user_id` |
| Session | `sid` | same + session store | `VerifiedSession.sid` (+ ended check) |
| Customer account | access token `sub` (Auth's internal customer ID) | API token validation: signature, `iss`, `aud`, `exp`, `client_id` binding, `ath` | `AccountPrincipal(customer_id, scopes)` |
| Scope | token `scope` | `security.require_scopes` | allow / 401 / 403 |
| Ownership | DB relation customer → policy/claim/bill | `security.ownership` | allow / same 404 as "not found" |
| Operation consent | `Poppy-Approval` + revision | `security.operations` (Phase 8) | approved revision or new revision |
| Business rule | Evergreen policy | `services` + `security` | allow / `approval_declined` / domain error |

A request is authorized only when every applicable row passes. Consent never substitutes for scope or ownership; scope never substitutes for ownership.

## 4. Request pipeline in the Evergreen API

```mermaid
flowchart LR
  R[HTTP request] --> V{Poppy-Version ok?}
  V -- no --> E1[400 version_unsupported]
  V -- yes --> S{Session needed by route?}
  S -- no --> H
  S -- yes --> SV[verify Session JWT §5.3]
  SV -- fail --> E2[400 invalid_session]
  SV -- ok --> T{Access token?}
  T -- no --> H[handler]
  T -- yes --> TV[validate token + ath + client_id]
  TV -- fail --> E3[401 invalid_token, WWW-Authenticate]
  TV -- ok --> SC[scope check] --> OW[ownership check] --> H
```

Implemented as FastAPI dependencies, so a route declares `Depends(verified_session)` and `Depends(require_scopes(...))` and can't forget either. Version checking is part of Session verification (§3.4).

## 5. Personal Agent structure

```mermaid
flowchart TB
  U[User] --> G[LangGraph graph]
  G -- "tool call: company + intent" --> P[ProtocolGateway]
  P --> KS[(Key & token store)]
  P --> C[protocol.client]
  C --> CO[Evergreen]
  G -- interrupt --> U
```

- **Secrets never enter graph state** (§10.2). Graph state holds opaque handles (`company_ref`, `session_ref`, `account_ref`). The `ProtocolGateway` resolves them against a separate key/token store and signs requests in code the model never sees. This also keeps tokens out of the LangGraph SQLite checkpointer.
- The LLM can choose *what* to ask for; it never builds headers, chooses scopes beyond a fixed task→scope map, or produces approvals.
- Approvals: the graph hits `interrupt()` with the Company name, `summary` and `terms`; the resume value from the User's UI is converted by code into a `Poppy-Approval` header. Company text is never parsed as consent.

## 6. Company Agent (Phase 6–7)

- Conversation endpoint is a FastAPI router implementing §8 exactly; the LangGraph supervisor sits behind it as the thing that produces Company messages.
- Specialist tools call `services` through `security`, passing the conversation's verified principal. Tools never take a customer ID from the model's arguments as authority; the principal comes from the request context.
- Direct API calls never pass through the LLM (brief requirement).

## 7. OAuth server (decision D2)

Requirements the issuer must meet (§3.2, §4): CIMD URL `client_id`s fetched at runtime; `private_key_jwt` with ES256 **and** PS384 and exact `aud == issuer`; PKCE; RFC 9207 `iss`; `prompt=consent`; scope narrowing never exceeding the request; RFC 7009 revocation; RFC 8414 metadata with `protected_resources`; RFC 8707 `resource` (only if we add MCP); optional PAR and DPoP.

I have not verified which off-the-shelf servers support CIMD and `protected_resources`. Options:

| Option | Pros | Cons |
| --- | --- | --- |
| **A. Lab issuer in Python** (FastAPI + Authlib/joserfc primitives) — recommended | Every Poppy rule visible and testable; no extra infra | We write security-critical code; must be clearly labeled dev-only |
| B. Existing server (e.g. Keycloak) | Mature OAuth | CIMD/`protected_resources` support unverified; adds Docker; Poppy rules hidden in config |

Recommendation A, scoped to Direct Sign-In only; Device Sign-In optional later.

## 8. Persistence (SQLite)

| Store | Owner | Notes |
| --- | --- | --- |
| customers, policies, coverages, bills, claims | Evergreen | Synthetic seed only |
| poppy_sessions (`client_id`, `sid`, `user_id`, `agent_id`, account, ended_at) | Evergreen API | Record User/Agent ID at start; reject later changes |
| delegation cache (key: SHA-256 of delegation) | Evergreen API | In-memory, TTL = delegation `exp` (Guides) |
| auth codes, refresh tokens (hashed), consents | Evergreen Auth | Refresh rotation; revocation |
| conversations, events, request ids | Evergreen API | Phase 7 |
| operations / approvals / performances | Evergreen API | Phase 8; transactional, unique on `operation_id` |
| user_ids per company identifier, delegated keys, tokens | Personal Agent | Separate file from the LangGraph checkpointer |
| LangGraph checkpoints | Personal Agent / Company Agent | Must contain no secrets (tested) |

## 9. Logging and observability

- A redaction filter on all loggers for `Poppy-Session`, `Authorization`, `Poppy-Approval` references, `code`, `refresh_token` (Guides "Handling secrets").
- LangSmith optional and off by default. When on, the same redaction applies to traced inputs/outputs; tests assert no JWT-shaped strings in traces.

## 10. Decisions for review

| ID | Decision | Recommendation |
| --- | --- | --- |
| D1 | Company identifier from day one | Publish Evergreen Auth metadata in Phase 1 with `auth.disabled: true`, so the identifier is the issuer from the start and doesn't change in Phase 4 (§3.2; Guides) |
| D2 | OAuth server | Option A, lab issuer in Python |
| D3 | Local transport | `.test` hostnames + local CA + explicit private-address opt-in |
| D4 | Phase 8 demo action | See roadmap |
| D5 | Interfaces in scope | OpenAPI + Conversations. MCP, browser join, Device Sign-In, Mediated Sign-In and DPoP out of scope until after Phase 9 |
