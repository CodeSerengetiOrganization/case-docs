# Tech note — The rank endpoint verb: POST, not GET

**Type:** Tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-16  
**Status:** Decided. Jonathan chose `POST` on 2026-12-16, with Vector Elon. Kai still approves the E3 acceptance checks before build.  
**Used by:** [06-the-api-ranks-a-spike-end-to-end.md](../issues/06-the-api-ranks-a-spike-end-to-end.md) (E3)  
**Related:** [11-auth-rbac-and-sessions-on-shared-plant-computers.md](11-auth-rbac-and-sessions-on-shared-plant-computers.md)

## Decision

The rank endpoint is `POST /apis/spikes/{spikeId}/rankings`.

Reasons:

1. The call does work and costs money. Model vendors use `POST` for generation. This is the industry default.
2. Many HTTP clients and proxies retry a `GET` after a dropped connection. A retry can double the cost.
3. With cookie auth, a cross-site page can start a `GET`. The role check passes. Spring CSRF protection covers `POST` and not `GET`.
4. CASE saves no ranking. A `GET` would name a stored item that does not exist.
5. `POST` needs no custom protection. A `GET` needs `SameSite`, a custom header, a daily cap, and `no-store`.

A `GET` is legal. The worst case is cost, not data change. CASE chooses the standard path.

## Question

The rank endpoint takes only a spike id. The output is the model reply. From the caller's view, the call reads information from the server. Is it a `GET`?

## What the call does

1. CASE builds the packet from the store.
2. CASE calls the rented model once.
3. CASE returns the model text.

<font color=blue>The call changes nothing in the database. The call spends model money. The money is not in the database. The same spike id can return different text on each call.</font>

<font color=blue> My add: Spring has CSRF(cross-site request forgary), which is a token when a user login, Spring created for each session, it is a cookie. Spring will check it when `POST`, but not check for `GET`</font>
## What the standard says

RFC 9110 §9.2.1 defines a safe method. The client does not request a state change on the server.

The same section says that a server can still log, count, or bill during a safe call. The client did not ask for that behavior. The client is not accountable for it.

So a `GET` that costs money is not a violation of the web standard. The cost sits outside the database. The caller sees a read.

The same section also says that normal use of a safe method must not cause "loss of property" or "unusual burden" on the server. A paid model call is near that line. This is a reason to take care. It is not a ban.

## Industry practice

| Case | Usual verb |
|---|---|
| Generate text with a model (OpenAI, Anthropic, Gemini, Azure OpenAI) | `POST` |
| Start a report, an export, or a batch job | `POST` |
| Read a saved item, or search with no cost | `GET` |
| Create an item, then read it later | `POST` to create, `GET` to read |

Sources to check before you quote them:

- RFC 9110 §9.2.1 (safe methods).
- Google API design guide AIP-136 (custom methods use `POST`).
- OWASP CSRF Prevention Cheat Sheet (do not use `GET` for an action with an effect).

The Gemini call sends the prompt in the request body (E1 check 2). The CASE call has only a spike id and no body. The input shapes differ. The convention "generation uses `POST`" is the same.

## Why POST: practical reasons

| # | Reason | What happens with GET | What happens with POST |
|---|---|---|---|
| 1 | Automatic retry | Many HTTP clients, proxies, and load balancers retry an idempotent method after a dropped connection. One slow reply can become two paid calls. | These tools do not retry `POST` on their own. |
| 2 | Cross-site trigger (only with cookie session auth) | A cross-site page can send the session cookie with a top-level `GET`. The role check passes. The call burns model money. Spring CSRF protection covers `POST` and not `GET`. | CSRF protection covers a cookie-based `POST`. |
| 3 | No stored resource | A `GET` returns a representation of something that exists. CASE saves no "ranking of spike 28". Each call makes a new one. | `POST` says the call does work and makes a new result. |

## Cross-site trigger with GET and a cookie

A bad page can send the engineer's cookie to CASE. A model call happens only when all five conditions are true.

| # | Condition | If it fails |
|---|---|---|
| 1 | The engineer has a live CASE session in the same browser. | CASE answers `401`. No model call. |
| 2 | The browser sends the cookie. See the `SameSite` table. | CASE sees no session. No model call. |
| 3 | The user is a field engineer. RBAC passes. | Another role gets `403`. No model call. |
| 4 | The spike id exists and the spike is open. | The builder refuses. No model call. |
| 5 | The packet has usable cites. | `status` is `skipped`. No model call. |

The browser sends the cookie by the `SameSite` setting of the cookie.

| `SameSite` value | Cross-site `<img>`, `fetch`, or form `POST` | Cross-site link click or page redirect (top-level `GET`) |
|---|---|---|
| `Strict` | No cookie sent | No cookie sent |
| `Lax` (Chrome default) | No cookie sent | Cookie sent |
| `None` | Cookie sent | Cookie sent |

Chrome treats a cookie with no `SameSite` setting as `Lax`. Firefox and Safari differ. Do not rely on the browser default.

Attack example with `Lax`:

1. Li is logged in to CASE in tab 1.
2. Li opens a bad page in tab 2. The page runs `window.location = "https://case.example.com/apis/spikes/28/rankings"`.
3. The browser makes a top-level `GET`. `Lax` allows the cookie.
4. CASE sees a valid field engineer. CASE calls Gemini. Li sees raw JSON.

Spike ids are small numbers. A bad page can try ids 1 to 1000. Each open spike with usable cites costs one model call.

Limits on the attack:

- The bad page cannot read the reply. The browser blocks it.
- The bad page cannot change the store.
- The bad page cannot edit the packet. CASE builds the packet from the store.
- A closed spike or a spike with no cites costs nothing.

The worst case is cost and quota. It is not data theft and not data change. This changes if a later cut adds a `GET` that writes data.

## Facts about today

- CASE has no login today. Any caller can call the endpoint. The verb gives no protection now.
- CASE will use RBAC (role-based access control) for authorization. Only the field-engineer role can call the rank endpoint. Other roles cannot.
- Authentication is not chosen yet. Auth details, examples, and shared-computer risks are in [note 11](11-auth-rbac-and-sessions-on-shared-plant-computers.md).
- A role rule does not stop reason 2. The attack runs inside the engineer's own session.
- Reason 2 depends on the auth way. With a cookie session, reason 2 applies. With a token in the `Authorization` header, reason 2 does not apply to `GET` or `POST`.
- Reasons 1 and 3 apply today. A role rule does not stop an automatic retry.

## What does not count against GET

| Claim | Why it is weak |
|---|---|
| "A browser or proxy can cache the reply." | The server sends `Cache-Control: no-store`. That fixes it. |
| "A browser prefetch can fire the call." | A `fetch` call from the operator screen does not prefetch. Prefetch is for page links. |
| "A crawler can fire the call." | A crawler does not find an API URL that no page links to. |
| "A `GET` must return the same text each time." | The standard does not require that. A search or a clock `GET` also changes between calls. |
| "The call costs money, so it cannot be `GET`." | The standard allows it. See above. |
| "Gemini uses `POST`, so CASE uses `POST`." | The Gemini call sends a large prompt in the body. The CASE call has only a spike id. Use the convention "generation uses `POST`" as the reason, not the input shape. |

## What GET would need, if CASE chooses it later

1. The server sends `Cache-Control: no-store` on the response.
2. CASE limits model calls. Example: a daily cap or a rate limit.
3. CASE accepts that an automatic retry can double the cost for one call.
4. With cookie auth, CASE sets the cookie to `SameSite=Strict`. This stops the top-level `GET` attack. A link to CASE from another site then arrives logged out.
5. CASE requires a custom header on this `GET`, for example `X-Requested-With: case-screen`. A bad page cannot set a custom header without a browser permission check that CASE refuses.
6. With a token in the `Authorization` header, steps 4 and 5 are not needed.

Spring does not do steps 1 to 5 for `GET`. With `POST`, Spring CSRF protection does most of it.

## Rule

Use `POST` for a CASE endpoint that calls the rented model, unless Jonathan decides otherwise in writing.

If CASE later saves a ranking in the store, a `GET` can read that saved ranking. That `GET` does not call the model. It costs nothing. That is not part of E3.

## Response shape for E3

The response needs a small status next to the text. Plain model text cannot say "skipped".

| Field | Value |
|---|---|
| `status` | `ranked` when CASE called the model. `skipped` when the packet has no usable cites. |
| `model_text` | The raw model reply when `status` is `ranked`. Empty when `status` is `skipped`. JSON uses snake_case. |

When `status` is `skipped`, CASE does not call the model.

E4 adds the check after generate. E4 changes this response again. Keep the E3 response to these two fields.

## One line

A `GET` is legal, but the industry default for a paid model call is `POST`. Use `POST /apis/spikes/{spikeId}/rankings`.
