# Poppy learning journal

## Phase 0 — Reading the protocol (2026-12-07)

### 1. What part of Poppy

None implemented. This phase surveyed spec 1.0, Operations v3, the Guides and the company kit. Details: `plan/00-protocol-survey.md`.

### 2. Why the protocol is shaped this way

The central idea is **separating three things OAuth alone merges or ignores**:

1. *Which software is calling*: the Personal Agent, identified by a URL (`client_id`) that hosts its metadata and keys. No pre-registration needed; any Company can fetch it.
2. *Which person it acts for, without saying who they are*: a pairwise User ID the **agent** invents. The Company gets continuity (same User across visits) without identity, and two Companies can't compare notes.
3. *What it may do to an account*: plain OAuth scopes the User approves.

A Session JWT ties 1 and 2 to every single request, signed or unsigned-in. Delegated keys exist so the agent's long-lived keys never sign anything that reveals which Users visit which Companies.

### 3. Spec sections

§1.1 (layers), §3 (discovery), §4 (OAuth), §5 (Sessions), §7 (APIs), §8 (Conversations), §10 (security), Operations v3.

### 4. How it will work here

See `plan/architecture.md`: four processes on `.test` hostnames over local HTTPS; a pure `protocol/` package; authorization decisions only in `security/`; secrets kept out of LangGraph state.

### 5. HTTP shape (from the spec, not yet from our code)

```http
GET /products HTTP/1.1
Host: evergreen.test
Poppy-Session: eyJ0eXAiOiJwb3BweS1zZXNzaW9uK2p3dCIs…(redacted)
Poppy-Version: 1.0
```

The JWT header carries `typ: poppy-session+jwt`, `alg: ES256`, `kid` (thumbprint of the delegated key) and `poppy_dlg` (the delegation). Its payload carries `iss`, `aud`, `sid`, `sub`, `htm`, `htu`, `iat`, `jti`. A failure looks like:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{"error": "invalid_session"}
```

It is 400, not 401, on purpose: OAuth libraries discard tokens on 401 (§5.3).

### 6. Trust boundaries noticed

- Authentication of the agent ≠ authorization to any account. A verified Session gives a pseudonymous User and nothing else.
- Ownership checks (customer A vs B) are **not** in the protocol. They're entirely Evergreen's job.
- Everything the other side's LLM says is data. Consent only comes from the User through the agent's own UI.
- The model must never see tokens, Session JWTs or keys (§10.2), which shapes the LangGraph design (handles in state, signing in code).

### 7. Challenges and limitations

- The official GitHub repo wasn't inspected (fetch blocked; no git in this session). The kit zip filled the gap, but the validator's own test suite remains unread.
- No official personal-agent validator or reference implementation was found.
- Everything must be HTTPS and private addresses are refused by default, so local development needs a local CA, `.test` hostnames, and an explicit opt-in.
- The Guides recommend *against* operations for routine address updates, which is the brief's planned Phase 8 demo (decision D4).

### 8. Reproduce

Nothing to run yet. To read the same sources:

```sh
curl -LO https://personalagentprotocol.org/kit/implement-personal-agent-protocol.zip
shasum -a 256 implement-personal-agent-protocol.zip
# expect 056f09d5f6f3844d99c7316c7555d96c8cc82ef39ec3b692d9676a414d7915cb (2026-12-07 copy)
```

Unzip it outside this repository.

### 9. Test and validation results

None. No code exists.

### 10. Before Phase 1

Decide D1–D5 in `plan/architecture.md` / `plan/implementation-roadmap.md`, especially D1 (publish an issuer with `auth.disabled: true` from the start so the Company identifier never changes) and D3 (local HTTPS setup).
