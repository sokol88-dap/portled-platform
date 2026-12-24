# ADR-0002: portled-ui signs people in on its server and keeps their tokens in memory

- **Status:** Accepted, 2026-12-24
- **Impact:** critical
- **Decided by:** user

## Context

portled-api accepts only access tokens of its identity provider and has no cookies and no CORS. Its [security document](https://github.com/sokol88-dap/portled-api/blob/main/docs/security.md#browser-clients) and [ADR-0017](https://github.com/sokol88-dap/portled-api/blob/main/docs/decisions/0017-keycloak-oidc-local-authorization.md) say that a web client should be a backend for frontend (BFF): a server that completes the sign-in, keeps the tokens and gives the browser a cookie. [RFC 10017](https://www.rfc-editor.org/rfc/rfc10017.txt), OAuth 2.0 for Browser-Based Applications, recommends the same for applications that handle personal data.

The realm issues access tokens for five minutes and rotates refresh tokens on every use. A refresh token used twice ends the session. A handful of people use Portled, on one PC.

The user chose a BFF that keeps its sessions in memory, so that no token reaches a browser and no new store has to be run and protected. For signing out, the user chose that portled-ui's server ends Keycloak's session too, over a question that Keycloak would ask every time and over passing the ID token through the browser.

## Decision

**The client.** Keycloak gets a confidential client, `portled-ui`, with the authorization code flow and PKCE (`S256`) only. Its access tokens carry what portled-api asks of every client that acts for a person: `typ` `at+jwt`, the audience `portled-api` and the flat `roles` claim. `portled-ui` joins `PORTLED_OIDC__USER_CLIENTS`. Keycloak generates its secret, and the operator copies it to portled-ui's environment.

**The session.**
- Tokens live only in the memory of the portled-ui server, under a random session ID of at least 128 bits. They are never written to a disk, a log or a page.
- The browser holds one session cookie with that ID: `HttpOnly`, `SameSite=Lax`, path `/`, no `Domain`. Once portled-ui is served over HTTPS, it is also `Secure`, with the `__Host-` prefix. Over plain HTTP on loopback it can't be: not every browser keeps a `Secure` cookie there. `Lax` instead of the `Strict` that RFC 10017 prefers, because a person who comes back from Keycloak or follows a link would otherwise look signed out.
- **Every request that isn't `GET` or `HEAD` must carry an `Origin` equal to the public URL**, or it gets `403`. This covers every route. It is the main defence against cross-site requests, because another service on the same host counts as the same site.
- The access token is renewed on the server when less than a minute of it is left. Of several requests of one session at once, one renews and the others wait for it, so a refresh token is never used twice.
- A session ends when its refresh token ends: after 30 idle minutes, or ten hours in all, as the realm sets. It also ends when Keycloak refuses to renew.
- **Signing out ends both sessions.** portled-ui deletes its own, then its server revokes the refresh token at Keycloak ([RFC 7009](https://www.rfc-editor.org/rfc/rfc7009)), and then the browser goes to the end-session endpoint with `client_id` and the registered address to come back to. It never sends an `id_token_hint`, because that would hand the ID token to the browser. When no other application shares Keycloak's session, the revocation ends it, and Keycloak sends the browser back without a question. This follows from the source of Keycloak 26.8.2, and portled-api 5.2 proves it on the running one.

**What the server may reach.** Keycloak, and `/api/v1` of the one configured portled-api. Its routes call typed functions for the operations they need. There is no route that forwards an arbitrary path, and nothing in portled-ui knows `/internal/v1`.

**No data of its own.** The portled-ui server has no database and no file store. What a person types and hasn't saved yet stays in their own browser tab, as portled-ui's [ADR-0008](https://github.com/sokol88-dap/portled-ui/blob/main/docs/decisions/0008-forms-keep-their-key-and-their-text.md) decides. It doesn't cache financial data between requests, and every page with such data is sent with `Cache-Control: no-store`.

## Consequences

- A flaw in a page's script can act while the page is open, but can't take a token away.
- portled-ui runs as **one instance**. A second one would not know the first one's sessions. Running several needs a shared store, and that is a new decision.
- A restart drops every session. The next request goes through Keycloak, which signs the person in without a password while its own session lasts. Text typed into an open form has to survive that, which portled-ui handles.
- There is one more secret to create, store and rotate. A realm that already exists doesn't get the client from the import: the operator adds it once.
- Someone who is also signed in to portled-api's documentation page in the same browser, or who approved a sign-in of `portled-cli` there, shares that session. Keycloak then asks whether to sign out, and without an answer its session stays until it ends by itself. The same holds if Keycloak is down at that moment. portled-ui's own session is over in every case.
- While Keycloak is down, nobody can sign in, and an open session works until its access token ends, five minutes at most.

## Alternatives considered

- **For signing out, an `id_token_hint`.** Keycloak would never ask. The ID token, with the person's name and email address, would go through the browser, in an address or in a form.
- **For signing out, only the end-session endpoint without a hint.** Keycloak would ask every time, and someone who closes the tab would stay signed in there without knowing it.
- **For signing out, Keycloak's own logout call with a refresh token.** It would end the session for every application. Keycloak calls it a legacy format and advises against it, and it ties the interface to one provider.
- **A BFF with sessions in a database or a key-value store.** Sessions would survive a restart, and several instances could run. It adds a store that holds tokens and needs its own protection and backups, for a handful of people on one PC.
- **A BFF with the tokens in an encrypted cookie.** It needs no store, but several requests at once would each bring the same refresh token, and Keycloak ends the session when one is used twice.
- **Tokens in the browser, with a public client.** It needs no server part. Any script flaw could then read tokens that open a person's financial data, and portled-api would have to allow another origin.
