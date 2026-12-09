# Sessions and requests

## Contents

- Token storage
- SameSite
- CSRF protection
- Verification

## Token storage

Anything that page JavaScript can read, an injected script can steal.

| Credential | Location |
| --- | --- |
| Session id or refresh token | Cookie with `HttpOnly`, `Secure` and `SameSite` |
| Short-lived access token, if one is needed | JavaScript variable only |
| Any credential | Never `localStorage` or `sessionStorage` |

- If the frontend and API share a site, a server session in an HttpOnly cookie is simplest, and no token needs to reach JavaScript.
- An in-memory token is lost on reload. Get a new one from a refresh endpoint at startup and after a 401.
- Run only one refresh at a time and let other requests wait for it. Parallel refreshes can invalidate each other when tokens rotate.
- Browsers limit a cookie to about 4 KB, so keep large claims on the server.
- A static site without a backend that can set cookies should use a short-lived token in memory, or add a small backend.
- Cross-origin requests with cookies need `credentials: 'include'` and a server that returns one exact allowed origin, never a wildcard.
- HttpOnly prevents reading the cookie. Injected code can still send requests as the user, so XSS controls remain necessary.

## SameSite

| Value | Use for |
| --- | --- |
| `Lax` | Most applications |
| `Strict` | High-value applications where users do not arrive through external links |
| `None` with `Secure` | Real cross-site use, such as embeds and some single sign-on |

```text
Set-Cookie: __Host-session=...; Path=/; Secure; HttpOnly; SameSite=Lax
```

- Set the value explicitly, because defaults differ between browsers.
- With `Strict`, a user who follows a link from an email appears signed out on the first page.
- `None` without `Secure` is rejected by the browser.
- `Lax` still sends the cookie on top-level GET navigation. Therefore GET must never change state.
- Subdomains of one registrable domain count as the same site. A compromised subdomain is not stopped by SameSite.

## CSRF protection

Needed when the browser attaches credentials automatically, as it does with cookies. Requests that carry only a bearer token in a header set by your code are not exposed in the same way.

1. The server issues an unpredictable token bound to the session.
2. The client sends it in a custom header on POST, PUT, PATCH and DELETE.
3. The server verifies it before any business logic, using a constant-time comparison, and rejects a missing or wrong token.

Two designs:

- **Synchronizer token**: the server stores the token with the session. Prefer this when sessions are stored on the server.
- **Signed double-submit cookie**: the token is in a readable cookie and repeated in a header. Sign it with an HMAC that includes the session id. Without the signature, an attacker who can set a cookie from a subdomain can supply a matching pair.

Use the framework's built-in protection if it exists.

- Issue a new token at login and discard it at logout.
- Do not let shared caches store pages that contain a token.
- If a token has expired, fetch a new one and let the user continue without losing form input.
- Check `Origin` or `Sec-Fetch-Site` on the server as an additional layer.

## Verification

- [ ] A state-changing request without the CSRF token is rejected.
- [ ] A token from another session is rejected.
- [ ] `document.cookie` and web storage show no session credentials.
- [ ] Reload keeps the user signed in; logout invalidates the session on the server.
- [ ] No GET endpoint changes state.
