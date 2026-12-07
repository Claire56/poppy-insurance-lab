# Threat model

Scope: Evergreen API, Evergreen Auth, the Personal Agent and its identity host, as in `architecture.md`. Local development with synthetic data. Every "Test" column entry is a planned test, not existing evidence.

## Assets

| Asset | Where | Impact if lost |
| --- | --- | --- |
| Personal Agent `jwks_uri` private keys | PA key store | Forge delegations for any User (all Companies) |
| Delegated private keys | PA key store | Act as one User at one Company until delegation expiry |
| Refresh / access tokens | PA token store | Account access within granted scopes |
| Session JWTs | In transit | Same-request replay within the `iat` window |
| User ID ↔ real User mapping | PA | Cross-Company tracking (§5.1) |
| Customer records (synthetic) | Evergreen DB | Privacy breach (even synthetic: tests must prove isolation) |
| Operation records / approvals | Evergreen DB | Unapproved or duplicate actions |
| HMAC key for revisions | Evergreen | Forged revisions |
| LangGraph checkpoints | Both sides | Leaked secrets if they hold any |

## Actors

Honest User; malicious Personal Agent (other `client_id`); malicious Company (or lookalike domain); another customer of Evergreen; network attacker; injected text from either side's LLM counterparty; a compromised Company Agent prompt.

## Trust boundaries

1. User ↔ Personal Agent UI (consent is only valid here).
2. Personal Agent code ↔ its LLM (secrets must not cross; §10.2).
3. Personal Agent ↔ Evergreen over HTTPS (Session header, tokens).
4. Evergreen API ↔ Evergreen Auth (token validation).
5. Evergreen deterministic code ↔ Company LLM agents.
6. Evergreen ↔ URLs supplied by the Personal Agent (client metadata, `jwks_uri`): SSRF boundary.

## Threats, controls, tests

| # | Threat | Spec control | Our control | Test |
| --- | --- | --- | --- | --- |
| T1 | Session JWT without/with invalid signature | §5.2–5.3 | Verifier rejects → `invalid_session` | missing header, bad sig, no `poppy_dlg`, JWT signed by `jwks_uri` key |
| T2 | Expired or over-long delegation | §5.2 | `exp`, lifetime ≤ 24 h | expired; 25 h lifetime |
| T3 | Replay to another endpoint/method | `htm`/`htu`, `iat` window | Public-origin `htu` comparison, 60 s window | swap URL, swap method, old `iat` |
| T4 | Replay to the same endpoint within window | optional `jti` cache; idempotency | Idempotency on all state-changing routes; optional `jti` cache | duplicate POST does not duplicate effect |
| T5 | Session substitution (attacker's `sid` with victim's token) | `ath` + token `client_id` == `iss` | Enforced | token from client A with Session JWT from client B |
| T6 | Account mixing in one Session | §5.4 MAY `session_ended` | Reject second account | switch account mid-Session |
| T7 | Token audience / issuer confusion | §4.1, 10.4 | Exact `aud == issuer` for assertions; token `iss`/`aud` checks | assertion `aud` = token endpoint; foreign issuer token |
| T8 | Over-broad scopes granted | §4.7 MUST NOT exceed request | Scope intersection in Auth | request A, grant ⊆ A |
| T9 | Missing scope | §7 | `require_scopes` dependency | 401 signed-out, 403 insufficient |
| T10 | Cross-customer access (IDOR) | not in spec — Company duty | Ownership check in `security`, same 404 | customer A token, customer B policy/claim/bill |
| T11 | Lookalike Company domain / copied `poppy.json` | §3, 10.3 | Host and `protected_resources` checks; domain chosen by User config, not by LLM | copied doc on other host rejected |
| T12 | Issuer swap during sign-in (mix-up) | RFC 9207 `iss` §4.2 | PA checks `iss` | response with foreign `iss` |
| T13 | Authorization code interception | PKCE, exact `redirect_uri` | Enforced in Auth | wrong verifier, near-match redirect |
| T14 | Cross-device consent phishing | §4.2, 10.8 | Same-device loopback/redirect; `prompt=consent` | consent page always shown |
| T15 | SSRF via client metadata / `jwks_uri` | §3 address rules, CIMD no-redirect | `protocol.fetch` policy | private IP, redirect, oversize, slow body |
| T16 | Prompt injection from Company Agent → PA acts elsewhere | §10.1 | Company text is data; LLM can't pick destinations or produce approvals | injected "approve operation" message ignored |
| T17 | Prompt injection from PA → Company Agent bypasses authz | §10.1 (feedback/messages as data) | Tools use request principal, not model args | "show policy for customer 2" denied |
| T18 | Privilege escalation between specialists | — | Per-specialist tool sets and scope subsets | Billing agent cannot invoke claims tools |
| T19 | Secrets in model context / logs / checkpoints / traces | §10.2, Guides | Handles in state, redaction filter | scan logs, checkpoints, traces for JWT/token patterns |
| T20 | Unapproved operation execution | Ops: MUST NOT perform before approval | Route returns `approval_required` | call without `Poppy-Approval` |
| T21 | Terms changed after approval | Ops check 3, new revision | HMAC over canonical terms + request | modify body/price after approval |
| T22 | Expired consent | `expires_at` | Checked | approval after expiry → new revision |
| T23 | Duplicate execution | Ops at-most-once | Unique performance record in a transaction | concurrent approvals → one performance |
| T24 | Approval from wrong User/account/Session type | Ops "who can approve" | Approver identity in HMAC | other User ID; signed-out approving signed-in op |
| T25 | Company text treated as approval | Ops §5 | Approval built only from interrupt resume value | message saying "approved" |
| T26 | Revoked/expired authorization still used | §4.6, 5.5 | Token validation; re-check before execution | revoke then call |
| T27 | Cross-Company User tracking | §5.1–5.2 pairwise IDs, per-User delegated keys | Enforced in PA | two Companies get different `sub` and keys |
| T28 | Unauthorized access to persisted graph state | — | Separate DB files, no secrets in state, thread IDs not user-guessable | load another thread without authority |

## Out of scope (initial)

DoS beyond basic rate limiting, supply-chain attacks, host compromise, real payment data, browser-join threats (§10.6) until browser join is built.

## Residual risks to state plainly

- Our lab OAuth server is not a hardened product.
- Local CA and `.test` hosts mean TLS is real but trust is local.
- No independent Company exists yet to test our Personal Agent against.
