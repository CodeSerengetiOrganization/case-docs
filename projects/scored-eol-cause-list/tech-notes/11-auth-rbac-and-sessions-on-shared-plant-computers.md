# Tech note — Auth for CASE: RBAC, sessions, and shared plant computers

**Type:** Tech note  
**Project:** CASE — Scored EOL cause list  
**Date:** 2026-12-16  
**Status:** Draft. Jonathan chose RBAC (role-based access control) for authorization. Authentication is not chosen yet.  
**Written with:** Vector Elon  
**Related:** [10-rank-endpoint-post-not-get.md](10-rank-endpoint-post-not-get.md) · [06-the-api-ranks-a-spike-end-to-end.md](../issues/06-the-api-ranks-a-spike-end-to-end.md)

## Question

Only some people can rank a spike. How does CASE know who calls? What goes wrong on a shared plant computer?

## What is decided today

| Topic | Status |
|---|---|
| Authorization: who can call the rank endpoint | Decided. RBAC. Only the field-engineer role can rank a spike. Other roles, for example QA, cannot. |
| Authentication: how a caller proves who they are | Not chosen. This note shows the two main ways. |
| Plant computers | Shared by many people. |
| Spring Security in `case-api` today | Not present. |

## Two different questions

| Word | Question | Example |
|---|---|---|
| Authentication | Who are you? | Li logs in with her password. |
| Authorization | What can you do? | The field-engineer role can rank a spike. The QA role cannot. |

RBAC answers the second question only. RBAC does not say how Li proves she is Li.

## Way A: session cookie

After login, the server creates a session and sends:

```http
Set-Cookie: SESSION=abc123
```

The browser has one rule. For every request to the CASE server, the browser adds `Cookie: SESSION=abc123` by itself. The browser adds it even when another website starts the request.

## Way B: token in the Authorization header

After login, the screen code receives a token. The screen keeps the token in page memory. The screen code adds the token to each call:

```javascript
fetch("/apis/spikes/28/rankings", {
  method: "POST",
  headers: { Authorization: "Bearer eyJhbGci..." }
});
```

The browser does not add this header by itself. Only the CASE screen code adds it.

## The cross-site trigger

The attack is called CSRF (cross-site request forgery). A bad web page makes the browser call CASE. The call runs with the real engineer's login.

Example. Li stays logged in to CASE in tab 1. In tab 2 she opens a bad page. The page moves the tab to the rank URL:

```html
<script>
  window.location = "https://case.example.com/apis/spikes/28/rankings";
</script>
```

Whether the browser sends the cookie depends on the `SameSite` setting of the cookie.

| `SameSite` value | Hidden `<img>`, `fetch`, or form `POST` from another site | Link click or page redirect (top-level `GET`) from another site |
|---|---|---|
| `Strict` | No cookie sent | No cookie sent |
| `Lax` (Chrome default) | No cookie sent | Cookie sent |
| `None` | Cookie sent | Cookie sent |

Chrome treats a cookie with no `SameSite` setting as `Lax`. Firefox and Safari differ. Do not rely on the browser default. The `Lax` row shows that a cookie-based `GET` is still open to a page redirect.

| Auth way | What happens to the bad request |
|---|---|
| Session cookie, `GET`, cookie sent (`Lax` redirect or `None`) | The browser adds Li's cookie. CASE sees a valid field engineer. The call runs. The model call costs money. |
| Session cookie, `POST` with Spring CSRF protection | The request has no secret CSRF token. CASE refuses it. |
| Session cookie, `POST` without CSRF protection | The browser adds the cookie. The call runs. `POST` alone does not protect. |
| Header token, `GET` or `POST` | The browser does not add the header. CASE answers `401`. The call does not run. |

Spring CSRF protection checks `POST`, `PUT`, and `DELETE`. It does not check `GET`.

A role check does not stop this attack. The attack runs inside Li's real session. The role check passes.

### What the CSRF token is

The CSRF token is a secret random string. Spring makes a new one for each login session. A bad page does not know it.

Normal flow with `POST`:

1. Li opens a CASE page. The server puts the token in the page, for example as a hidden form field.

```html
<form method="post" action="/apis/spikes/28/rankings">
  <input type="hidden" name="_csrf" value="9f3a7c1e...">
  <button>Rank</button>
</form>
```

2. Li clicks Rank. The browser sends the session cookie and the form with the token.
3. Spring compares the token in the request with the token it saved for Li's session. They match. The call runs.

Attack with `POST`:

1. Li is logged in in tab 1. She opens a bad page in tab 2.
2. The bad page has a hidden form that posts to the rank URL.
3. The browser adds Li's cookie. This browser rule cannot be stopped.
4. The bad page does not know the token value. A browser does not let one site read the page of another site (the same-origin policy). The form has no token, or a wrong one.
5. Spring sees a missing or wrong token. It answers `403`. The model is not called.

The cookie proves that the session is Li's. The CSRF token proves that the request came from a CASE page. A bad page can make the browser send the cookie. It cannot send the token.

A screen that calls the API with JavaScript uses a cookie named `XSRF-TOKEN`. The screen script copies its value into the header `X-XSRF-TOKEN`. A bad page cannot read the CASE cookie, so it cannot set that header.

Spring checks the token on every method except `GET`, `HEAD`, `OPTIONS`, and `TRACE`. Spring treats those four as reads. A cookie-based `GET` has no such protection.

### Does the CSRF token change between requests?

CSRF means Cross-Site Request Forgery. Another website forges a request that looks like it came from the user.

By default, Spring uses one CSRF token for the whole login session. Many requests in one session carry the same token.

| Event | CSRF token |
|---|---|
| Many requests in one session | Same |
| The user logs out and logs in again | New |
| QA logs in on the same computer | New. It belongs to QA's session. |

Spring changes the token at login. This works like the new session id.

In Spring Security 6, the string in a form can look different on each page load. Spring masks it on purpose. The masking resists a compression attack called BREACH. The server unmasks the string. The secret under it is the same for the whole session. Two strings that look different can both pass.

A new token for every request is possible. It breaks normal use:

- The Back button shows an old page. The token on that page is already used.
- Two open tabs invalidate each other's tokens.
- Two calls in parallel fail. The first call uses the token.

A secret that stays the same for the session is enough. A bad page cannot read it. The attack fails because the bad page cannot learn the value. It does not fail because the value changes.

The bearer token in Way B also stays the same for the whole session until it is refreshed. Both stay constant for the same reason. A bad page cannot read either of them.

## The header token is the same string on every call

The screen uses one token for every call in the session. The verb does not change it.

```http
GET  /apis/spikes/28/rankings   Authorization: Bearer eyJhbGci...AAA
POST /apis/spikes/29/rankings   Authorization: Bearer eyJhbGci...AAA
```

The token changes only when it is refreshed. A token usually lives 5 to 60 minutes. The screen asks the login provider for a new token before the old one expires.

| Where the screen keeps the token | Other open CASE tabs |
|---|---|
| A variable in page memory | Each tab has its own token. |
| `sessionStorage` | Each tab has its own copy. |
| `localStorage` | All CASE tabs share one token. |

A tab from another website never sees the token. The browser keeps each website's data apart. This rule is the same-origin policy.

The CSRF token is a different thing. The bearer token proves who you are. The CSRF token proves that the request came from the CASE page.

If someone steals a bearer token, that person can reuse it until it expires. A script injected into the CASE page can steal it. This attack is called XSS (cross-site scripting). Keep the token life short.

## Shared plant computers

Example. The engineer logs in, ranks a spike, and logs out. The browser stays open. QA logs in with QA credentials in the same tab.

With a session cookie, logout and the next login work like this:

1. Logout deletes the engineer's session on the server. The old cookie value is dead.
2. QA logs in. The server makes a new session id, for example `xyz789`. Spring Security does this on every login to stop session fixation.
3. The browser now sends `SESSION=xyz789`. The cookie name is the same. The value is different.
4. QA opens the rank URL. The RBAC check fails. CASE answers `403 Forbidden`. The model is not called.

So QA does not reuse the engineer's identity. This holds only if logout works and people use it.

### What can go wrong

| Problem | What happens | Fix |
|---|---|---|
| The engineer does not log out and walks away | QA sits at a live session and acts as the engineer. RBAC cannot tell them apart. | Short idle timeout. Short absolute session life. |
| A custom logout replaces the Spring default and clears the cookie in the browser only (cookie session). Spring's default logout does not have this problem. | The server session stays alive. Anyone who copied the cookie value can still use it until the idle timeout. | Use Spring's logout. Do not write a custom one. Add a test: after logout, the old cookie is refused. |
| Logout with a header token (Way B) | The server keeps no session, so logout cannot cancel a token it already issued. A stolen copy works until the token expires. | Keep the token life short. If the plant needs instant cancel, add a server-side deny list. |
| The browser keeps the dead cookie after logout | The cookie is harmless. It is clutter. | Add `deleteCookies("JSESSIONID")` to the logout setup. |
| Back button or cached pages | QA presses Back and sees the engineer's last screen. | Send `Cache-Control: no-store` on authenticated pages. |
| "Remember me" cookie | The browser logs the engineer in again. | Turn "remember me" off on plant computers. |
| Browser password autofill | The login form offers the engineer's saved password. | Turn password saving off by policy. |
| A cookie belongs to the browser profile, not to one tab | A new tab is also the engineer. | Use a short idle timeout. Prefer a token in page memory (Way B). |

### Way B trap: company login (SSO)

If CASE logs in through a company login provider (SSO, single sign-on), that provider keeps its own cookie. CASE logout can clear the CASE token and leave the provider session open. Then QA clicks Login. The provider signs QA in as the engineer without a password.

The fix is to log out of the provider too. This is called RP-initiated logout (relying-party initiated). Test this case on a real shared plant computer.

## Effect on the rank endpoint verb

| Auth way | Reason 2 in note 10 (cross-site trigger) |
|---|---|
| Session cookie | Applies. `POST` with CSRF protection is safer than `GET`. |
| Header token | Does not apply. `GET` and `POST` are both safe from this attack. |

Reasons 1 and 3 in note 10 do not depend on auth. They are automatic retry and "no stored resource."

If CASE does not choose the auth way yet, use `POST`. It is safe in both cases.

## Open decisions for the auth cut

1. Cookie session or header token?
2. Does CASE log in through a company login provider (SSO)? If yes, which one?
3. What are the idle timeout and the absolute session life on plant computers?
4. What are the other roles, and what can each role do?
5. Who owns the role list, and where does it live?

These decisions belong to a later auth cut. They do not block E3.

## One line

RBAC says who can rank. The auth way says how CASE knows who calls. On shared computers, logout, short timeouts, and `no-store` matter more than the verb.
