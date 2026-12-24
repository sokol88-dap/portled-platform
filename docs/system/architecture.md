# System architecture

Portled keeps the portfolio ledger of a few people whose money sits in several countries, currencies and kinds of account. This document says which services there are, what each one owns, and how they work together. How they talk to each other in detail is in [contracts.md](contracts.md), and the order of work in [roadmap.md](roadmap.md).

**Scale.** A handful of people, one PC, one operator who also administers Keycloak. Nothing here is built for more, and each decision that depends on it says so.

## Services

| Service | Owns | Must never |
|---|---|---|
| **portled-ui** | The screens, the sign-in of a browser, its sessions, and the wording of every state and error a person sees. | Hold an accounting rule, store financial data, send a token to the browser, or call `/internal/v1`. |
| **portled-api** | Every fact: the catalog, the ledger, valuation, imports with their review and commit, the originals, the job queue. Local users and authorization. The public and the internal contract. The realm's definition. | Interpret a document's text, accept an owner from a client, or issue a token. |
| **portled-doc-extractor** | Reading a statement and extracting its facts, with their evidence. Not built yet. | Reach the database, write to the ledger, or name an owner. |
| **portled-platform** | The documents about the whole system. | Hold deployment files, until [ADR-0003](decisions/0003-each-service-ships-its-own-deployment.md) is superseded. |

Three components come from others and run in portled-api's Compose project: **Keycloak** keeps people, credentials, sessions and tokens, **PostgreSQL** the data of portled-api and Keycloak in two separate databases, and an **S3-compatible object store** the original documents.

**Where a rule belongs.** If two clients would have to agree on it, it belongs to portled-api. So the API decides which group a holding is in, what it is worth, whether an import item needs a decision, and how many decimals a currency has. portled-ui decides order, wording and layout.

## How it runs

```mermaid
flowchart LR
    B["Browser"] -->|"session cookie,<br/>same origin"| UI["portled-ui<br/>pages and their server part"]
    B -->|"sign-in and sign-out pages"| KC["Keycloak"]
    UI -->|"code flow with PKCE,<br/>refresh, client secret"| KC
    UI -->|"/api/v1<br/>the person's access token"| API["portled-api"]
    API -.->|"discovery and keys, cached"| KC
    X["portled-doc-extractor"] -->|"client credentials"| KC
    X -->|"/internal/v1<br/>service token and lease"| API
    X -->|"one original,<br/>presigned URL"| S3[("object store")]
    X -->|"fragments, with consent"| M["Model provider"]
    API --> DB[("PostgreSQL")]
    API --> S3
    KC --> DB
```

Everything runs on one PC, in three Compose projects that share the Docker network `portled-link`:

| Compose project | Repository | Services | Published on the PC |
|---|---|---|---|
| `portled` | portled-api | API, migrations, PostgreSQL, Keycloak, object store | `127.0.0.1:8000` (API), `localhost:8080` (Keycloak), `127.0.0.1:3900` (object store) |
| `portled-ui` | portled-ui | the interface | `127.0.0.1:3000` |
| `portled-doc-extractor` | portled-doc-extractor | the extractor | nothing |

`portled` starts first, because it creates the network. The other two start and stop on their own ([ADR-0003](decisions/0003-each-service-ships-its-own-deployment.md)).

## Three journeys

**Signing in.** A browser without a session is sent to Keycloak. Keycloak returns it to portled-ui with a code, and portled-ui's server exchanges the code for tokens and keeps them. The browser gets a cookie. portled-ui then asks portled-api who the person is, which creates their local user on the first visit.

**Seeing what you own.** portled-ui's server asks portled-api for the summary of a date and a currency, with the value of each holding. Opening an amount asks for its operations, and opening an operation for its evidence. Nothing is computed in portled-ui but the wording, the order and the format.

**Recording a statement.**

```mermaid
sequenceDiagram
    participant P as Person
    participant UI as portled-ui
    participant A as portled-api
    participant X as portled-doc-extractor
    P->>UI: choose a file (consent asked before the first one)
    UI->>A: POST /imports, streamed, Idempotency-Key
    A-->>UI: 202, queued
    Note over A,X: may wait for months
    X->>A: claim, chunks, complete
    P->>UI: open the import
    UI->>A: GET import, items and the original
    P->>UI: decide an item
    UI->>A: PATCH item, expected_revision
    P->>UI: record the file
    UI->>A: POST commit, expected_revision, Idempotency-Key
    A-->>UI: created, linked, skipped
```

## Trust boundaries

| Boundary | What crosses it | Control |
|---|---|---|
| Browser to portled-ui | Everything a person types, uploads and sees | An `HttpOnly` session cookie, and an `Origin` check on every request that changes something ([ADR-0002](decisions/0002-portled-ui-is-a-backend-for-frontend.md)). Cookies ignore ports, so a browser also sends the session cookie to portled-api and the object store on `127.0.0.1`. portled-api reads no cookie and never logs one, and the store is opened by nobody's browser. A strict content security policy, with every script, style and font from portled-ui itself. What a person has typed and not yet saved stays in that browser tab until it is saved, discarded or they sign out. |
| portled-ui to portled-api | The person's access token, and their data | portled-api validates each token itself and trusts nothing else from portled-ui. Owner isolation stays in PostgreSQL. A taken-over portled-ui reaches the data of the people with an open session, and no one else's. |
| portled-ui to Keycloak | The client secret, codes and refresh tokens | A confidential client with one registered redirect address |
| Document content to a person's screen | File names, excerpts, descriptions and PDF pages that a third party wrote | Always treated as text, never as markup. A PDF is drawn by a viewer with scripting off. An original is otherwise only offered as a download. |
| Portled to the outside | Fragments of a statement, to the extractor's model provider | Only with the person's consent, which portled-api checks. portled-ui sends nothing to anyone outside: no analytics, no external fonts, no error reporting service. |

No log of any service holds a token, a cookie, an amount, a file name or document text.

## When something is down

| Down | What a person still can do |
|---|---|
| **portled-ui** | Nothing in the interface. The API, its documentation page and the extractor go on. |
| **portled-api** | portled-ui stays up, says that the ledger can't be reached and keeps what was typed into an open form. No old figure is shown in place of a current one. |
| **portled-doc-extractor** | Everything but getting a new statement read. Uploads are accepted and wait, for months if need be. Earlier imports can be reviewed and recorded. |
| **Keycloak** | People with an open session go on until their access token ends, five minutes at most. Then portled-ui says that signing in isn't possible now. Someone who signs out is signed out of portled-ui. Keycloak's own session then ends by itself. |
| **Object store** | Everything but uploading and opening originals. |
| **PostgreSQL** | Nothing: portled-api and Keycloak both need it. portled-ui says that the ledger can't be reached. |
| **Model provider** | As with the extractor: jobs wait or are retried. |

portled-ui's own readiness depends on none of the others, so it can say what is wrong.

## Adding a service

1. Agree on what it owns. If it is a rule or a fact about a portfolio, it belongs in portled-api.
2. Create its repository, and design it before it is built. Its decisions that bind others go to [decisions/](decisions/).
3. Give it a client of its own in the realm, through a step of portled-api. A service that acts for itself gets client credentials and its own role. One that acts for people joins `PORTLED_OIDC__USER_CLIENTS`. No client does both.
4. It ships its own image and Compose project, and joins `portled-link`.
5. Add its row to the tables here, its interactions to [contracts.md](contracts.md), and its steps to [roadmap.md](roadmap.md).
