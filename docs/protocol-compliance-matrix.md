# Protocol compliance matrix

Spec: Personal Agent Protocol 1.0 (2026-11-14). Extension: Operations v3. Last updated: Phase 0, 2026-12-07.

**Status legend**

| Status | Meaning |
| --- | --- |
| ⬜ Not implemented | No code |
| 🟨 Implemented, untested | Code exists, no passing test |
| 🟩 Locally tested | Our tests pass (link the test) |
| 🟦 Official validator checked | Kit validator ran this check and passed (record command + date) |
| 🟪 Interop tested | Tested against an independent implementation |

"Validator?" says whether the kit validator (README, 2026-12-07 kit) can check the row at all. Rows marked *planned* are in scope per the roadmap; *deferred* rows are out of scope until after Phase 9. This is a curated list of the requirements most relevant to this project. The kit's `checklist.md` (335 items) remains the exhaustive Company list.

## Company (Evergreen)

| § | Requirement | Level | Phase | Validator? | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| 3 | Publish `/.well-known/poppy.json` over HTTPS | MUST | 1 | Yes | ⬜ | |
| 3.1 | `organization.domain` equals serving host | MUST | 1 | Yes | ⬜ | |
| 3.1 | At least one of `agent`, `apis`, `web` | MUST | 1 | Yes | ⬜ | |
| 3.2 | PRM `resource` exactly `https://{domain}`; 404 only when issuerless | MUST | 1 | Yes | ⬜ | |
| 3.2 | AS metadata (RFC 8414) with `protected_resources`, `token_endpoint`, `revocation_endpoint`, `grant_types_supported` ⊇ `refresh_token` | MUST | 1 (D1) / 4 | Yes | ⬜ | |
| 3.2 | `auth.disabled`: refresh → `invalid_grant`, revocation → success | MUST/MAY | 1 (D1) | Partly | ⬜ | |
| 3.3 | Ignore unknown extensions/fields; `extension_required` 403 | MUST | 8 | Partly | ⬜ | |
| 3.4 | Check `Poppy-Version`; `version_unsupported` 400 | MUST | 2 | Yes | ⬜ | |
| 3 | All exchanged URLs HTTPS; refuse private addresses unless configured | MUST | 1–2 | Yes | ⬜ | |
| 4.1 | Accept client assertions ES256 and PS384; `aud` exactly issuer | MUST | 4 | Partly (error paths) | ⬜ | |
| 4.1 | Don't reject assertions lasting ≤ 5 min | MUST NOT | 4 | No | ⬜ | |
| 4.2 | Direct Sign-In: PKCE, exact `redirect_uri`, `iss` in response | MUST | 4 | No | ⬜ | |
| 4.2 | Support `prompt=consent` | SHOULD | 4 | No | ⬜ | |
| 4.2 | RFC 10027 §2 practices | MUST | 4 | No | ⬜ | |
| 4.4 | Refresh tokens with rotation | — | 4 | No | ⬜ | |
| 4.6 | RFC 7009 revocation | — | 4 | No | ⬜ | |
| 4.7 | Never grant scopes beyond request; `invalid_scope` | MUST | 4 | No | ⬜ | |
| 4.7 | `scope_hints` entries have both fields | MUST | 4 | Yes (file) | ⬜ | |
| 5.2 | Reject Session JWT without valid delegation (incl. signed by `jwks_uri` key) | MUST | 2 | Yes | ⬜ | |
| 5.2 | Don't expect delegated key stability | MUST NOT | 2 | Yes | ⬜ | |
| 5.3 | Full verification before relying on Session claims | MUST | 2 | Yes | ⬜ | |
| 5.3 | Client metadata fetched without redirects | MUST | 2 | Yes | ⬜ | |
| 5.3 | `ath` matches token; token issued to `iss`; absent `ath` without token | MUST | 4 | No | ⬜ | |
| 5.3 | Reject missing header when Session claims needed | MUST | 3 | Yes (`--probe-session`) | ⬜ | |
| 5.3 | `invalid_session` / `session_ended` as 400 JSON | MUST | 2 | Yes | ⬜ | |
| 5.6 | Accept header + token without cookies; no tokens/JWTs in URLs | MUST | 3 | Yes | ⬜ | |
| 5.6 | 429 + `Retry-After` when rate limiting | MUST | 3 | Partly | ⬜ | |
| 7 | APIs accept Session header, accept tokens, enforce scopes | MUST | 3–4 | Partly | ⬜ | |
| 7 | Token errors in `WWW-Authenticate` | MUST | 4 | No | ⬜ | |
| 8.1 | `description` in every `agent.protocols` entry | MUST | 7 | Yes | ⬜ | |
| 8.2 | Conversation ownership table | MUST | 7 | Partly | ⬜ | |
| 8.3 | Request-id idempotency, `request_id_conflict` | MUST | 7 | Yes | ⬜ | |
| 8.5–8.7 | Events, cursors, state fields | MUST | 7 | Yes | ⬜ | |
| 8.8 | `author.type` on Company messages | MUST | 7 | Yes | ⬜ | |
| 8.11 | `authorization` events; challenge after account use | MUST | 7 | No | ⬜ | |
| 8.12 | Close semantics | MUST | 7 | Yes | ⬜ | |
| Ops | Don't return operations to undeclared requests | MUST NOT | 8 | Yes (negative only) | ⬜ | |
| Ops | No action before matching approval; perform only approved revision | MUST | 8 | No | ⬜ | |
| Ops | Never reuse revision for different terms or `operation_id` for another action | MUST NOT | 8 | No | ⬜ | |
| Ops | Checks 1–3; new revision on mismatch | MUST | 8 | No | ⬜ | |
| Ops | At most once; 503 + `Retry-After` while performing | MUST | 8 | No | ⬜ | |
| Ops | Don't record declined approvals; ignore unknown `Poppy-Approval` members | MUST | 8 | No | ⬜ | |
| 6 | Browser join | — | deferred | Yes | ⬜ | |
| 7 | MCP API | — | deferred | Yes | ⬜ | |
| 4.3 | Device Sign-In | — | deferred | No | ⬜ | |
| 9 | Tasks / feedback / skills | — | deferred | Yes | ⬜ | |

## Personal Agent

No official validator exists for this side (as far as found). Statuses can reach 🟩 and, against an independent Company, 🟪.

| § | Requirement | Level | Phase | Status | Evidence |
| --- | --- | --- | --- | --- | --- |
| 3 | Follow HTTPS redirects; accept only exact well-known path, no query | MUST | 1 | ⬜ | |
| 3 | Check `organization.domain` and issuer `protected_resources` | MUST | 1 | ⬜ | |
| 3.2 | No "no issuer" fallback after errors | MUST NOT | 1 | ⬜ | |
| 3.4 | Choose newest compatible version; same-host `supported_versions` only | MUST | 1 | ⬜ | |
| 3.4 | Same `Poppy-Version`/`Poppy-Extensions` for a whole Session | MUST | 2 | ⬜ | |
| 4.1 | CIMD: `client_id` = URL, `jwks_uri`/`redirect_uris` same domain | MUST | 2 | ⬜ | |
| 4.1 | Client assertion `aud` = issuer, `exp` ≤ 5 min, unique `jti` | MUST | 4 | ⬜ | |
| 4.2 | Check `iss` on redirect; `prompt=consent` unless same-device | MUST | 4 | ⬜ | |
| 4.7 | Include `scope`; request only needed scopes | MUST/SHOULD | 4 | ⬜ | |
| 5.1 | Pairwise, opaque User IDs; never derived from personal data; mapping confidential | MUST | 2 | ⬜ | |
| 5.2 | Session header on every Company resource request; never elsewhere | MUST | 2–3 | ⬜ | |
| 5.2 | All required claims; correct `typ`/`alg`/`kid`/`poppy_dlg` | MUST | 2 | ⬜ | |
| 5.2 | Random, never-reused `sid`; stable `sub` per Session | MUST | 2 | ⬜ | |
| 5.2 | Delegation ≤ 24 h, no User/Company info; no signing after `exp` | MUST | 2 | ⬜ | |
| 5.2 | One delegated key per User ID | MUST | 2 | ⬜ | |
| 5.5 | `session_ended` → new Session, retry once | MUST | 3 | ⬜ | |
| 5.6 | No tokens/JWTs in URLs; honour `Retry-After` | MUST | 3 | ⬜ | |
| 10.2 | Access/refresh tokens, Session JWTs, private keys, auth codes, PKCE verifiers, device codes out of model context; sign in code the model can't read | MUST / SHOULD | 2–5 | ⬜ | |
| 8.8 | `author.type` correct (`human` only for User's own words) | MUST | 7 | ⬜ | |
| Ops | Show Company name + terms; take answer in own UI | MUST | 8 | ⬜ | |
| Ops | Never treat Company text as approval; include `approver`; no `input_type` with `agent` | MUST | 8 | ⬜ | |
| Ops | No resend of declined approval; no approval of new op for a retried action until outcome known | MUST NOT | 8 | ⬜ | |
| Ops | Operation returned ≠ action done | MUST NOT | 8 | ⬜ | |

## Validator runs

None yet.
