# Contracts between services

One row for each interaction. The owner of a contract file changes it, and a consumer keeps an unchanged copy under the same name in its own `docs/contracts/`.

## Interactions

| Caller → callee | Protocol and authentication | Contract | Versioning |
|---|---|---|---|
| Browser → portled-ui | HTTP on loopback, HTTPS anywhere else. Session cookie, and an `Origin` check on every request but `GET` and `HEAD`. | Internal to portled-ui | None: pages and server are released together |
| Browser → Keycloak | OpenID Connect: the authorization and end-session endpoints | [The client](#the-client-portled-ui), in portled-api's realm file | The realm file |
| portled-ui → Keycloak | OpenID Connect: discovery, token and revocation endpoint. Client secret, code flow with PKCE, refresh. | The same | The same |
| portled-ui → portled-api | HTTP, `/api/v1`. `Authorization: Bearer` with the person's access token. | `docs/contracts/portled-api-v1.json`, owned by portled-api, from `portled-api 5.1` on ([ADR-0004](decisions/0004-public-api-contract-file.md)). Its conventions are in portled-api's `docs/api.md`. | Additions raise the minor version. Upgrade portled-api first. |
| portled-doc-extractor → portled-api | HTTP, `/internal/v1`. Service token and `Lease-Token`. | `docs/contracts/document-extraction-v1.yaml`, owned by portled-api | `Portled-Contract-Version`. Upgrade portled-api first. |
| portled-doc-extractor → Keycloak | Client credentials | portled-api's realm file | The realm file |
| portled-doc-extractor → object store | A presigned `GET` for one original | The internal contract | The same |
| portled-api → Keycloak | Discovery and JWKS, no authentication | OpenID Connect | — |

The three interactions of the extractor, and that of portled-api with Keycloak, are designed in portled-api's documents and don't change here.

## Failures

| Interaction | Timeouts | Retries and idempotency | When the other side is unavailable |
|---|---|---|---|
| Browser → portled-ui | The browser's | A form that creates something carries a key made when it was opened, so sending it twice is harmless where portled-api takes an `Idempotency-Key` | The browser's own error page |
| portled-ui → Keycloak | 5 s | A refresh is never repeated: a refresh token works once. One refresh at a time for each session. | Sign-in shows that it isn't possible now. An open session goes on until its access token ends. |
| portled-ui → portled-api, reads | 2 s to connect, 15 s in all | Once more after a failed connection | The page says that the ledger can't be reached, and offers to try again |
| portled-ui → portled-api, changes | 2 s to connect, 30 s in all, 120 s for a commit | Never repeated by itself. See [below](#changes-whose-outcome-is-unknown). | The form keeps its content and says that nothing is known to be saved |
| portled-ui → portled-api, files | Upload: 120 s in all. Download: 30 s to the first byte, because portled-api checks the whole file first, then 30 s without progress. | An upload carries an `Idempotency-Key` | The same, or for `503 object_store_unavailable` that files can't be stored or opened now |

### Changes whose outcome is unknown

After a timeout, a lost connection or any `5xx` but a `503` with a reason, portled-ui doesn't know whether a change was saved.

- **With an `Idempotency-Key`**, which `POST /operations`, `POST /operations/{id}/corrections`, `POST /imports` and `POST /imports/{id}/commit` take: the person can send the same form again. It carries the same key, so nothing is recorded twice. The key stays the same until the form succeeds, also when the content is corrected after a refusal: portled-api forgets the key of a refused change. If the lost answer was a success and the content has changed since, portled-api answers `409 idempotency_key_reused`. portled-ui then sends the earlier content once more with that key, which repeats the stored answer and records nothing, and shows what was saved.
- **Without one**, for accounts, institutions, assets, balances, rates, settings and review decisions: portled-ui says that it doesn't know, and reads the current state again before it offers to repeat. A review decision also carries `expected_revision`, so one that was saved can't be applied twice.

### Refusals

portled-ui turns each answer of portled-api into words by its `reason`, never by its `message`. It places a field's reason beside the field that `fields[].path` names.

| Answer | What portled-ui does |
|---|---|
| `401` | Renews the access token once and repeats the request, which portled-api refused before it did anything. A second `401` ends the session and leads to sign-in. |
| `403 access_denied`, `403 account_disabled` | A page that says so, whom to ask, and how to sign out |
| `404` | "Not found", with no hint whether it exists for someone else |
| `409` | Explains the conflict where the person is: the shortfall, the newer revision, the items that need a decision. What was typed stays. |
| `413`, `422` | Stands beside the field, or at the top of the form if no field is named |
| `503` with a reason | Says what isn't available, and offers to try again, after the time in `Retry-After` if it was sent |
| `5xx` but a `503` with a reason | For a read: the ledger can't be reached. For a change: [the outcome is unknown](#changes-whose-outcome-is-unknown). |
| Any other reason or status | A general message with the time, so that the operator can find it in the log |

## The client `portled-ui`

Both sides rely on these values. The realm file in portled-api defines the client, and portled-ui is configured to match.

| | Value |
|---|---|
| Client ID | `portled-ui` |
| Kind | Confidential, with a secret that Keycloak generates |
| Grants | Authorization code with PKCE `S256`, and refresh. No device grant, no client credentials, no password grant. |
| Redirect URI | `<PORTLED_UI_PUBLIC_URL>/auth/callback`, exactly one |
| Address after signing out | `<PORTLED_UI_PUBLIC_URL>/signed-out`, exactly one |
| Signing out | portled-ui ends its own session, revokes the refresh token at the revocation endpoint with the client's secret, and sends the browser to the end-session endpoint with `client_id` and `post_logout_redirect_uri`, without an `id_token_hint`. Keycloak asks the person only if another application shares the session ([ADR-0002](decisions/0002-portled-ui-is-a-backend-for-frontend.md)). |
| `PORTLED_UI_PUBLIC_URL` | `http://127.0.0.1:3000` by default. The same value in the environment of `keycloak`, which fills it into the import, and of portled-ui. |
| Access token | `typ` `at+jwt`, `portled-api` among its `aud`, the realm roles as a flat `roles` claim, five minutes |
| Scopes asked for | `openid profile`. The ID token gives the name that the interface shows. With Keycloak's default scopes it also holds the email address and the user name. It stays on the server, and nothing of it is logged. |
| In portled-api | `portled-ui` is in the default of `PORTLED_OIDC__USER_CLIENTS` |

**Addresses.** Every token names the public issuer, `http://localhost:8080/realms/portled`, and the browser uses that address. portled-ui's server reaches Keycloak at `http://portled-keycloak:8080` and portled-api at `http://portled-api:8000`, both on `portled-link`. It checks that the issuer of the discovery document and of the ID token is the public one.

## What portled-ui needs from the public API

Each row is an addition to `/api/v1` that breaks nothing. portled-api owns the exact shape and writes it in its `docs/api.md` and in the contract file.

| Step | Addition | Why it belongs to portled-api |
|---|---|---|
| `portled-api 5.1.1` | The contract file lists the reason codes that a program can meet: of an error, of a field, of a failed import, and of an import item's issue. | Only the API knows every code it can give. portled-ui proves that it has words for each. |
| `portled-api 5.3` | `GET /portfolio/summary` can return each holding with everything `GET /positions` says of it, its value, the available part of that value, or the reason why it has none, its key in the chosen `group_by`, and its latest statement on or before the date with the difference that the API found. All of it comes from the same reading and the same quotes as the totals. | Valuation, grouping and reconciliation are accounting rules, and two answers could lie on both sides of a change. |
| `portled-api 5.4` | `GET /operations` and `GET /imports` can list the newest first, with the same pagination. The operations of an account can include the voided ones, which today only the unfiltered list has. | Only the API can page from the end, and only it knows where a voided operation belonged. |
| `portled-api 5.5` | The currencies and countries that the API accepts, with their names, and for a currency its minor units. | The API refuses every other code, and the two lists must not differ. |
| `portled-api 5.5.1` | A person can record a balance, an exchange, income, a fee, a tax and a rate in a currency they have never used. Today these take only the ID of an asset that exists already, and nothing makes one. | The API makes and owns the asset of each currency. |
| `portled-api 5.5.2` | `GET /operations/{id}` gives the facts of the current revision in the form that a correction's `replace` takes, and for a voided operation the facts it stated last. | Otherwise every client would translate twelve kinds of operation, and a mistake there would change a recorded fact. |
| `portled-api 5.6` | `GET /imports` and `GET /imports/{id}` tell how many items there are, how many are clear and how many need a decision, which accounts the document names, and the period it covers. Each item tells whether it is clear, and the items that need a decision can be asked for alone. | "Clear" is the rule that the commit applies. |
| `portled-api 5.6.1` | One item of an import can be read by its ID. A list of items can start after a given place in the document. An item of a recorded import names the record that it created or was linked to. | A statement can have thousands of items, and the interface opens them one at a time. |

`portled-api 5.1` makes the contract a file, `portled-api 5.2` defines the [client](#the-client-portled-ui), and `portled-api 5.7` makes the controlled extractor runnable for the tests of portled-ui. None of the three changes what `/api/v1` does.

## Open points for the extractor's design

- **The box of a citation.** `BoundingBox` in `document-extraction-v1.yaml` is in PDF points from the page's bottom left. It doesn't say what that means on a page that is rotated or whose visible part is cropped. portled-ui assumes coordinates before rotation, counted from the corner of the visible part. The design of portled-doc-extractor confirms this or changes it, through a step of portled-api that writes it into the contract.
