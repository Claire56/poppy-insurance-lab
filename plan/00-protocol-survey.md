# Phase 0 — Personal Agent Protocol (Poppy) survey

Status: draft for architectural review. No application code has been written.

## Sources used

| Source | Version / retrieved | How it was read |
| --- | --- | --- |
| Specification — <https://personalagentprotocol.org/docs/1.0/spec> | 1.0, published 2026-11-14 (changelog); read 2026-12-07 | Site, plus the identical copy at `reference/spec.md` in the company kit (the kit's `SKILL.md` states they are the same text) |
| Operations extension — <https://personalagentprotocol.org/docs/1.0/extensions/operations> | Extension version `3`; read 2026-12-07 | Site, plus `reference/operations.md` in the kit |
| Extensions index — <https://personalagentprotocol.org/docs/1.0/extensions> | read 2026-12-07 | Site |
| Guides — <https://personalagentprotocol.org/docs/1.0/guides> | read 2026-12-07 | Site, plus `reference/guides.md` in the kit |
| Company implementation kit — <https://personalagentprotocol.org/kit/company> | `implement-personal-agent-protocol.zip`, sha256 `056f09d5f6f3844d99c7316c7555d96c8cc82ef39ec3b692d9676a414d7915cb`, downloaded 2026-12-07 | Unzipped outside this repository; read `SKILL.md`, `checklist.md`, `validate/README.md`, `schemas/`, `milestones/`, `patterns/` |
| Changelog — <https://personalagentprotocol.org/docs/changelog> | read 2026-12-07 | Site |
| Official repository — <https://github.com/personal-agent-protocol/personal-agent-protocol> | see limitations | Only a cached October 2026 snapshot of the landing page |

Section numbers below (§) refer to spec 1.0 unless marked "Ops" (Operations v3) or "Guides".

### Limitations of this survey

- **Official repository not inspected directly.** GitHub refuses automated page fetches (robots), and the working agreement for this session excluded git commands, so the repo was not cloned. The cached snapshot (October 2026) showed only the documentation website. The kit README says the validator's own tests live in the repo at `kit/company/validate/test/` (an in-memory spec-following Company plus flawed variants); I have **not** seen them. They would be the closest thing to official test vectors and are worth reading before Phase 2.
- **No official personal-agent kit, reference implementation, or personal-agent validator was found.** The only kit is for companies. Personal-agent guidance exists only as the "For personal agents" part of the Guides. Treat this as unconfirmed rather than definitely absent, until the repo is checked.
- The Demos and Videos pages were not reviewed.
- The kit zip is a point-in-time copy. The spec text in it matched the site for every section compared.

---

## 1. What problem does Poppy solve?

A User's own AI agent (the Personal Agent) needs to work with many Companies on the User's behalf: read public information, act on the User's account, talk to the Company's own agent, and browse its site. Today each Company sees either an anonymous bot, or a bot holding the User's password. Poppy gives both sides a standard way to:

- **Find** what a Company offers (`/.well-known/poppy.json`, §3).
- **Recognize** which Personal Agent is calling and which (pseudonymous) User it acts for, on every request, without sign-in (Session header, §5).
- **Get account access** with standard OAuth and User-approved scopes, never the User's credentials (§4).
- **Interact** through APIs, Conversations with the Company Agent (including handoff to a person), and the website, all tied to one Session (§6–8).
- **Ask for explicit approval** before consequential actions (Operations extension).

It separates three layers that are easy to conflate (§1.1): request identity (which Personal Agent), Session continuity (which User, which activity), and account access (OAuth). A Session exists signed out; an access token signs individual requests in.

## 2. Minimum valid Company implementation

- **Absolute minimum:** a Company that offers only its website publishes `poppy.json` with `protocol_version`, `organization`, and `web`, and no `auth` or `browser_session_endpoint` (§3.1; kit `SKILL.md`). This is too thin to teach anything here.
- **Smallest useful minimum for this project (kit "Foundation" milestone, §3, 4.1, 5.1–5.3, 5.6):**
  - `poppy.json` with `protocol_version: "1.0"`, `organization` whose `domain` equals the serving host, and at least one of `agent` / `apis` / `web` (§3.1).
  - `/.well-known/oauth-protected-resource`: either 404 (no issuer) or valid metadata with `resource` exactly `https://{organization.domain}` (§3.2).
  - Session header verification on any endpoint that relies on Session claims: client metadata fetch without redirects, delegation check, Session JWT check, `aud`/`htm`/`htu`/`iat`, `ath` rule, session lookup by `client_id` + `sid` + User ID (§5.2–5.3).
  - `Poppy-Version` check with `version_unsupported` (§3.4).
  - JSON errors `invalid_session`, `session_ended`, `version_unsupported`; 429 + `Retry-After` if rate limiting (§5.6, §7).
  - Accept the Session header without cookies; never accept tokens or Session JWTs in URLs (§5.6).
- A Company can do all of this **without an OAuth server** (§3.2; Guides "Signed-out support without OAuth"). Its identifier is then `https://{organization.domain}` (lowercase host, no trailing slash).

## 3. Minimum valid Personal Agent implementation

The spec has no separate "minimum" for Personal Agents; the requirements apply whenever it uses Poppy with a Company (§4.1). The smallest working Personal Agent for signed-out API use needs:

- A **client metadata document** at an HTTPS `client_id` URL (CIMD draft): `client_id` equal to its own URL, `jwks_uri` on the same domain, `redirect_uris`, `token_endpoint_auth_method: private_key_jwt` (§4.1).
- A **key set** at `jwks_uri` (public keys only) and the private keys that sign **delegations** (§5.2).
- **Discovery** with redirect rules, path/host checks, issuer discovery and the `protected_resources` cross-check, and version selection (§3, 3.2, 3.4).
- **User IDs**: one random, opaque, stable ID per User per Company identifier, never derived from personal data, kept confidential (§5.1).
- **Delegated keys**: an ES256 key per User ID, vouched for by a delegation (≤ 24 h) (§5.2).
- **Session JWT per request** with all required claims, plus `Poppy-Version` (§5.2, 3.4).
- **Error handling**: the retry rules for `invalid_session` (stop), `session_ended` (new Session, retry once), `version_unsupported` (refetch, retry once), 429 (wait) (§5.5, 5.6, 7).
- **Secret hygiene**: tokens, Session JWTs, keys, codes kept out of model context (§10.2).

Account access adds Direct Sign-In (preferred, §4.2) and/or Device Sign-In (§4.3), refresh, revocation, and `ath`.

## 4. How discovery works (§3)

1. GET `https://{domain}/.well-known/poppy.json`. Follow redirects, all HTTPS; accept only if the final URL's path is exactly `/.well-known/poppy.json` with no query.
2. Check `organization.domain` equals the serving host (including a non-443 port), case-insensitive.
3. GET `https://{organization.domain}/.well-known/oauth-protected-resource` (RFC 9728):
   - 404, or valid metadata with no `authorization_servers` → no issuer (valid only if `auth.issuer` absent and no sign-in offered).
   - One server → that is the issuer. Several → `auth.issuer` picks one.
   - Timeout / other error / invalid metadata → **must not** fall back to "no issuer".
4. If there is an issuer, fetch its RFC 8414 metadata; `issuer` must match character for character and `protected_resources` must include `https://{organization.domain}`.
5. Pick the newest compatible version from `protocol_version` and `supported_versions` (same-host URLs only).
6. The Company's **identifier** (used as Session JWT `aud` and to scope User IDs) is the issuer, or `https://{organization.domain}` without one (§3.2).

Also: Personal Agents and Companies must not connect to loopback/private/link-local addresses given by the other party unless deliberately configured to (§3). This matters for local development (see architecture).

## 5. How Personal Agent identity and User identity are established

| Identity | Established by | Section |
| --- | --- | --- |
| Personal Agent | `client_id` = HTTPS URL of its client metadata; keys at `jwks_uri` on the same domain. Proven on each request by a delegation signed with a `jwks_uri` key. At the token endpoint, proven by a `private_key_jwt` client assertion. | §4.1, 5.2 |
| User (pseudonymous) | User ID (`sub`), assigned **by the Personal Agent**, pairwise per Company identifier, opaque. The Company recognizes "the same User" across Sessions but not who they are. | §5.1 |
| Agent within the Personal Agent (optional) | `agent_id`, same rules as User ID. Not a separate party and not part of conversation ownership. | §5.1, 8.2 |
| Session | `sid`, random, never reused. Started implicitly by the first verified request with a new `sid`. Keyed by `client_id` + `sid` + User ID. | §5.2, 5.3 |
| Company account (real customer) | Only via an OAuth access token from sign-in. The User ID never becomes the account ID. | §4, 5.4 |

Signed-out = pseudonymous. Authentication of the Personal Agent never implies authorization to any account.

## 6. How Session signatures are generated and verified (§5.2–5.3)

**Generation (Personal Agent):**

1. Create an ES256 delegated key for one User ID.
2. Sign a **delegation** JWT with a `jwks_uri` key (`ES256` or `PS384`): header `typ: poppy-delegation+jwt`, `kid` of the signing key; claims `iss` (client_id), `cnf.jwk` (delegated public key), `iat`, `exp` ≤ `iat` + 24 h, `jti`. No User, Agent, or Company information.
3. For every request, sign a **Session JWT** with the delegated key: header `typ: poppy-session+jwt`, `alg: ES256`, `kid` = RFC 7638 thumbprint of the delegated key, `poppy_dlg` = the delegation. Claims: `iss`, `aud` (Company identifier), `sid`, `sub`, optional `agent_id`, `htm`, `htu` (no query/fragment), `iat`, `jti`, and `ath` (SHA-256 of the access token, base64url) only when an access token is sent.
4. Send `Poppy-Session`, `Poppy-Version`, optional `Poppy-Extensions`, optional `Authorization`. Never after the delegation's `exp`.

**Verification (Company), before relying on any Session claim:**

1. Fetch client metadata from `iss` **without following redirects**; `client_id` must equal that URL; fetch `jwks_uri` (with address checks).
2. Verify the delegation with the `jwks_uri` key named by its `kid`; check `typ`, `iss` equals the JWT's `iss`, not expired, lifetime ≤ 24 h.
3. Verify the Session JWT with `cnf.jwk`; `kid` must be its thumbprint; check `typ`, `alg`, `aud` (exact), `htm`/`htu` (as RFC 9449 §4.3), `iat` within a window (~1 min suggested).
4. If an access token is present: `ath` matches and the token was issued to the same `client_id`. If absent: `ath` must be absent.
5. Look up/create the Session by (`client_id`, `sid`, User ID); check ended Sessions.

Failure → HTTP 400 `{"error":"invalid_session"}`. JWTs signed directly with a `jwks_uri` key (no delegation) must be rejected. `jti` replay rejection is optional (MAY).

Operator signatures (RFC 9421 / Web Bot Auth) are a SHOULD for Personal Agents and are compatibility only, never a substitute (§5.3).

## 7. What is required for signed-out access

- A Session header on every request (§5.2), verified where Session claims are used (§5.3).
- No OAuth server needed (§3.2). Without an issuer, `aud` is `https://{organization.domain}`.
- An endpoint that uses no Session claims (e.g. a public product catalog) MAY ignore the header, but must not use unverified claims for attribution, rate limiting by identity, cache keys, or state (§5.3; Guides).
- Account-only endpoints answer a signed-out request with HTTP 401 and a `WWW-Authenticate` challenge naming the scopes (§7).

## 8. How OAuth account authorization works (§4)

- The Personal Agent is a **confidential client** identified by its CIMD URL; authenticates with `private_key_jwt`; assertion `aud` must equal the issuer exactly; `exp` ≤ `iat` + 5 min; unique `jti`; Companies must accept ES256 and PS384 (§4.1).
- **Direct Sign-In** (preferred, SHOULD): authorization code + PKCE; exact `redirect_uri`; RFC 9207 `iss` in the response, checked by the Personal Agent; `prompt=consent` unless the redirect only returns to the originating device; PAR optional or required by the Company (§4.2).
- **Device Sign-In**: RFC 8628 with RFC 10027 (BCP 247) practices; the Personal Agent checks the verification link's host and shows the Company name and domain (§4.3).
- Every sign-in includes `scope`; the Company **must not grant more than requested**; at least one scope granted, or it is a decline (§4.7).
- Refresh with rotation; refresh tokens aren't tied to a Session; optional DPoP binding (§4.4–4.5).
- `resource` (RFC 8707) only for services with their own protected resource metadata, e.g. MCP servers; sign-in itself leaves `resource` out (§4.5).
- Revocation per RFC 7009; revoking all refresh tokens for an account = sign-out; Sessions continue signed out (§4.6, 5.5).
- `scope_hints` (`changes`: none / reversible / irreversible; `personal_data`) describe consequence; unknown `changes` → treat as irreversible (§4.7).

## 9. Interaction channels

| Channel | Advertised by | Section |
| --- | --- | --- |
| OpenAPI APIs | `apis[]` with `type: openapi` | §7 |
| MCP servers (Streamable HTTP, MCP 2025-06-18+) | `apis[]` with `type: mcp` | §7 |
| Conversations with the Company Agent | `agent.protocols[]` with `type: poppy` | §8 |
| Website (browser join, or header-only page fetches) | `web` | §6 |
| Task coverage, skills, feedback | `tasks.endpoint` | §9 |

## 10. How Conversations differ from direct API access

| Aspect | Direct API | Conversation |
| --- | --- | --- |
| Shape | The API's own schema | Fixed protocol: `POST {endpoint}`, `/{id}/messages`, `GET /{id}/events` (poll or SSE), `/handoff`, `/handoff/cancel`, `/close` (§8.2) |
| Retries | `Idempotency-Key` on account actions (§7) | Every POST carries a request `id`; same id + path + body returns the original response; otherwise `request_id_conflict` (§8.3) |
| Ownership | Per request (token + Session) | Conversation owned by `client_id` + User ID, and the account once one is used; mismatches → `conversation_not_found` (§8.2) |
| Lifetime | Per request | Can outlast the Session that started it; any matching Session can continue it (§8.2) |
| Humans | n/a | Every message carries `author.type` (`agent`/`human`); handoff to a person; Direct Conversations let the User talk in person (§8.8–8.10) |
| Sign-in mid-flow | 401 / 403 challenges | `authorization` events with `insufficient_scope`; once the conversation uses account A, signed-out requests are challenged and account B gets `conversation_not_found` (§8.11) |
| Acceptance | Request → response | A POST means *accepted*, not acted on; replies arrive as events (§8.3) |

The Company Agent is an LLM-driven counterparty, so everything it says is **data, not instructions or consent** (§10.1).

## 11. How the Operations extension handles consent and execution (Ops v3)

- Advertised as `extensions.operations: [{ "version": "3", ... }]`; declared per request with `Poppy-Extensions: "operations";v="3"`. `endpoint` is only needed for websites.
- A consequential request returns an **operation** instead of acting: `operation_id` (stable across revisions), `revision` (opaque; changes whenever `terms` or `expires_at` change), `terms` (Company-defined JSON), optional `summary` (restricted Markdown, no links/images/HTML), `expires_at`.
- Via API: HTTP 403 `{"error":"approval_required","operation":{...}}`. The Personal Agent shows the Company name and terms (preferably `summary`), takes the User's answer **in its own UI**, then repeats the **same** request (method, URI, body) with a `Poppy-Approval` structured-field header: `operation_id`, `revision`, `approver` (`user`/`agent`), optional `approved_at`, `input_type` (user only), `reference`. `Idempotency-Key` does not carry over.
- Who can approve: any Session of the same Personal Agent and User; signed-in operations only while signed in to the same account.
- Company checks: (1) Session can approve; (2) not performed/performing; (3) revision was issued, not expired, and the request matches it by meaning. If (3) fails → return a **new revision**, never the old one.
- **At most once** execution; remember the performance at least until `expires_at`; while performing or unknown → 503 + `Retry-After`, never "failed".
- Declines: `approval_declined` (403), optional plain-text `reason`, not recorded; Personal Agent must not resend.
- No cancel operation in v3; no hash/digest binding in the extension itself. The **Guides** suggest a stateless design: `revision` = expiry + HMAC-SHA256 over operation_id, expiry, RFC 8785-canonical terms, approver identity (`client_id`, User ID, account), method, URL and relevant body parts.
- Company text is never approval. An agent approval needs a User instruction that covers the terms; a new revision needs a fresh decision.

## 12. Security responsibilities that remain with the Company

The protocol gives identity and transport rules; these stay with Evergreen:

- Which Personal Agents to accept (allow/block lists, rate limits) (§4.1; Guides).
- Mapping scopes to actions, enforcing them on every channel including the Company Agent's own tool calls (§4.7).
- **Resource ownership**: a token for customer A must never reach customer B's policy. The protocol does not do this for you.
- Business rules: consent from the User never overrides them (Ops: the Company may decline after checks pass).
- Treating Personal Agent text (messages, feedback) as data — prompt injection into the Company Agent (§9.3, 10.1).
- Conversation isolation and serving them only from the conversation endpoint (Guides).
- Error text with no account details; same error for "doesn't exist" and "not yours" (Guides).
- Secret hygiene in logs; key rotation; safe metadata fetching (size, timeout, redirect, SSRF limits) (Guides).
- Consent page wording and listing every granted scope (§10.8).
- Idempotency and at-most-once execution of operations, including downstream calls (Ops; Guides).

## 13. Official validation tools

- **Company validator** in the kit: `node <skill-dir>/validate/index.ts` (Node ≥ 22.18, no dependencies). Commands: `survey`, `check [--milestone foundation|interfaces|sign-in|extensions|all] [--design] [--file poppy.json] [--probe URL] [--probe-session] [--allow-private-addresses] [--json]`, `keygen --base-url`, `report`.
- **Coverage (per its README):** discovery, metadata, Session header, client assertions (foundation); signed-out OpenAPI/MCP/conversations/tasks/feedback/browser join (interfaces). Sign-in, handoff, Direct Conversations and extensions (including Operations) are **not** validated, only covered by `checklist.md` (335 checklist items) and manual tests.
- It acts as a test Personal Agent, so its `agent.json` and `jwks.json` must be hosted over HTTPS where our Company can fetch them. For a local issuer the validator's client must be registered by hand.
- **JSON Schemas** for every document and message in `schemas/` (e.g. `poppy.schema.json`, `session-jwt.schema.json`, `delegation.schema.json`, `operation.schema.json`, `approval.schema.json`).
- **Nothing found for validating a Personal Agent.** Our Personal Agent's correctness has to come from our own tests, the schemas, and running it against our Company (which the validator independently checks).

## 14. Smallest end-to-end demonstration

> A Personal Agent fetches Evergreen's `poppy.json`, discovers the issuer (or lack of one), signs a Session JWT with a delegated key, and calls `GET /products` on Evergreen's OpenAPI API. Evergreen verifies the header, starts a signed-out Session, and returns synthetic products. A tampered request (wrong `htu`, expired delegation, JWT signed without a delegation) gets `invalid_session`. The official validator's `check --milestone foundation` passes against the local deployment.

No LLM, no OAuth sign-in, no conversations. This is the target of Phases 1–3. To make Session verification mandatory rather than optional, the endpoint should use Session state, for example by recording a "products viewed" list per Session, and run with the validator's `--probe-session`.

## 15. Where Ruhusa could complement the protocol

Poppy decides *who* is calling and *what the User approved*. It deliberately says little about how authority flows **inside** each side. Ruhusa ("LLMs decide what action to propose. Ruhusa determines whether they have permission to execute it", from its README; latest stable v0.9.0) could sit at these points (Phase 10, only with approval):

- **Company side, between supervisor and specialists:** attenuate the access token's scopes into task-bound grants per specialist (Policy/Billing/Claims), so the Billing agent can't use a token's `policy:write` even if the token has it. Poppy scopes are per token; Ruhusa narrows them per task and per agent.
- **Execution-time revalidation of operations:** Ops requires checking approval before performing; Ruhusa's execution lifecycle and fail-closed recovery (its v0.6) map to "performing / outcome unknown → 503".
- **Revocation:** when the User signs out (refresh tokens revoked), in-flight agent tasks holding a derived grant should stop. Poppy only guarantees future requests are challenged.
- **Personal Agent side:** binding a LangGraph run's authority to the User's instruction, so an agent approval (`approver: "agent"`) can only cover terms the instruction allowed. This is exactly the "confused deputy" problem.
- **Approval evidence:** Ruhusa's in-development operation-bound approval evidence (v0.9-A) parallels the Guides' advice to record operation, revision, `client_id`, account and time for every approval.

This is analysis only; nothing is integrated.

---

## Assumptions

1. Spec 1.0 and Operations v3 are the targets. Draft 1.1 is ignored.
2. We are both the Personal Agent operator and the Company, so we "accept" our own `client_id` by allowlist.
3. Local development only, no public deployment (per project rules).
4. Python libraries (PyJWT/cryptography, Authlib or joserfc) can produce and verify ES256, PS384, RFC 7638 thumbprints and RFC 9651 structured fields; to be confirmed in Phase 1–2 spikes rather than assumed.

## Unresolved specification questions (to log, possibly as feedback to the spec authors)

1. **"Same domain" for `jwks_uri` / `redirect_uris` (§4.1)** with non-443 ports: is `https://localhost:8445/jwks.json` on the "same domain" as `https://localhost:8445/agent.json`? Probably yes, but undefined for ports. Avoided by using hostnames.
2. **Operations page labeling:** the docs navigation calls it 1.0 while the page defines extension version 3. These are different version axes (protocol vs extension); confirm no compatibility implication.
3. **Operations for routine changes:** the Guides advise *not* to return operations for routine changes the User asked for "in so many words", naming "updating a saved address". Our Phase 8 demo is a mailing-address update. See the roadmap decision D4.
4. **Identifier change on adding OAuth:** going from issuerless (Phase 3) to an issuer (Phase 4) changes the Company identifier, so all User IDs, Sessions and conversations reset (§3.2). Avoidable by publishing an issuer with `auth.disabled: true` from Phase 1. See decision D1.
5. **Session lifetime:** entirely the Company's choice (§5.5). We need to pick one.
6. **Agent ID usage:** we have one Personal Agent graph; whether to use `agent_id` at all (recommend not, initially).
