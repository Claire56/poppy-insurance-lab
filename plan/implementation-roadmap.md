# Implementation roadmap

Refines the brief's Phases 0–10 using what the spec and kit say. Each phase ends with tests, lint, a journal entry, a matrix update, and a stop for review.

Kit milestone mapping: Foundation = §3, 4.1, 5.1–5.3, 5.6 · Interfaces = §6–9 · Sign-in = §4.2–4.7, 5.4–5.5, 8.11 · Extensions = §3.3.

## Phase 0 — Survey and architecture ✅ (this review)

Outputs: `plan/00-protocol-survey.md`, `plan/architecture.md`, this file, `plan/threat-model.md`, `docs/protocol-compliance-matrix.md`, `docs/poppy-learning-journal.md`.

## Phase 1 — Project foundation and discovery

Spec: §3, 3.1, 3.2, 3.4.

- uv project, Ruff, Pytest, GitHub Actions (lint + tests, no network).
- Local CA + `.test` hostnames script in `scripts/` (D3).
- `protocol.models`: Pydantic models for `poppy.json`, protected resource metadata, AS metadata; tests that they agree with the kit's JSON Schemas (`poppy.schema.json`, `protected-resource-metadata.schema.json`, `authorization-server-metadata.schema.json`).
- `protocol.fetch`: HTTPS only; redirect handling for `poppy.json`; no-redirect mode; size/time limits; private-address policy.
- `protocol.discovery`: path/host checks, issuer discovery (no fallback on errors), `issuer` and `protected_resources` checks, version choice, Company identifier.
- Evergreen API serves `poppy.json` and PRM. If D1 is accepted: a minimal Evergreen Auth serving RFC 8414 metadata with `auth.disabled: true`, `invalid_grant` for any refresh, success for revocation.

Exit: discovery tests (happy path + every rejection rule), `node validate/index.ts check --file poppy.json` passes offline.

## Phase 2 — Personal Agent identity and signed Sessions

Spec: §4.1, 5.1, 5.2, 5.3.

- Agent identity host serves `agent.json` and `jwks.json`; keygen script writes private keys outside the repo.
- User IDs: random per (User, Company identifier); stored confidentially.
- Delegated keys per User ID; delegations (ES256 and PS384 verification paths); Session JWT per request; RFC 7638 thumbprints.
- Company verifier: all checks in §5.2–5.3 order, delegation cache keyed by SHA-256, `iat` window, session store, ended Sessions, User/Agent ID immutability per Session.
- Read the official validator tests (`kit/company/validate/test/` in the repo) for vectors before writing ours.

Exit: negative tests for each rejection (no delegation, JWT signed with `jwks_uri` key, wrong `typ`, `alg`, `kid`, expired delegation, lifetime > 24 h, `iss` mismatch, wrong `aud`, `htm`, `htu`, stale `iat`, `ath` present without token, redirecting client metadata, private-address `jwks_uri`).

## Phase 3 — Signed-out public APIs

Spec: §5.6, 7.

- OpenAPI 3.1 description; `apis[]` lists only it.
- Public endpoints: products, coverage info, FAQs, contact. One Session-stateful endpoint (e.g. recently viewed products) so verification is mandatory.
- `protocol.client`: header attachment, `invalid_session` stop, `session_ended` retry once, `version_unsupported` refetch, 429 wait.
- End-to-end script: discover → sign → call.

Exit: validator `check --milestone foundation` and `check --milestone interfaces --probe … --probe-session` with `--allow-private-addresses` locally; matrix rows move to "Official validator checked" only where the validator actually ran them.

## Phase 4 — OAuth and customer account access

Spec: §4.1–4.7, 5.4, 5.5.

- Evergreen Auth (D2): CIMD client resolution, client assertions (ES256 + PS384, `aud == issuer`, `exp` ≤ 5 min, `jti`), Direct Sign-In with PKCE, `iss` (RFC 9207), `prompt=consent`, consent page listing every scope, synthetic customer login, scope narrowing, refresh rotation, revocation. Flip `auth.disabled` off.
- Scopes and `scope_hints`, e.g. `policies:read` (none, personal), `billing:read` (none, personal), `claims:read` (none, personal), `contact:write` (reversible, personal), `documents:request` (reversible, personal).
- API: token validation, `ath` + `client_id` binding, 401/403 challenges, ownership checks returning the same 404 for "absent" and "not yours".
- Personal Agent: sign-in flow, token store, refresh, sign-out.

Exit: cross-customer tests, wrong `aud`/`iss`, missing scope, revoked token, account switch in one Session → `session_ended`. Validator covers only assertion error paths here; the rest is manual against `checklist.md`.

## Phase 5 — LangGraph Personal Agent

Intent classification, discovery/auth/API nodes, conditional routing, SQLite checkpointer, `ProtocolGateway` holding secrets outside state. Tests: graph runs with a fake LLM; checkpoint contents contain no JWT/token patterns.

## Phase 6 — Company multi-agent system

Supervisor + Policy/Billing/Claims specialists; tools bound to the request principal; authorization at the service boundary. Tests: prompt injection asking for another customer's data; Billing specialist cannot call Claims tools.

## Phase 7 — Poppy Conversations

Spec: §8 (all), 10.1.

Endpoints, request-id idempotency, events (poll + SSE), state, `author.type`, ownership table, `authorization` events, close. Handoff and Direct Conversations: stubbed "nobody available" handoff first. Exit: validator `--milestone interfaces` conversation checks; ownership/isolation tests.

## Phase 8 — Operations and customer consent

Spec: Operations v3 §3–8; Guides "Operations".

Advertise `extensions.operations`; `approval_required` on the chosen action; `Poppy-Approval` codec (RFC 9651); stateless HMAC revisions as in the Guides; checks 1–3; new revision on mismatch; at-most-once with a transactional performance record; 503 + `Retry-After` while performing; declines; LangGraph `interrupt` approval in the Personal Agent.

**D4 — which action demonstrates it.** The Guides advise against operations for routine changes the User asked for explicitly, naming saved-address updates. Options:

1. **Change deductible on a synthetic auto policy**, with a recalculated synthetic premium in `terms` (recommended: real business effect, no money moves, terms can change between proposal and approval, which exercises new revisions).
2. Keep the mailing-address update and note it as a teaching example that departs from the Guides.
3. "Request coverage review": low effect, weaker demonstration.

Exit: tests for modified terms after approval, expired approval, duplicate execution under concurrency, approval from another User/account, Company text as approval.

## Phase 9 — Validation and security evaluation

Run every applicable validator milestone and record raw results; work through `checklist.md`; deterministic security eval suite in `evals/`; interoperability: the official validator is an independent Personal Agent for our Company. Independent Company for our Personal Agent: **none identified yet** (open).

## Phase 10 — Ruhusa (only with explicit approval)

See survey §15.

## Out of scope until after Phase 9

MCP API, browser join and web browsing, Device and Mediated Sign-In, DPoP, PAR, operator signatures (Web Bot Auth), task coverage/feedback/skills, other extensions. Each gets "Not implemented" in the matrix rather than a placeholder module.
