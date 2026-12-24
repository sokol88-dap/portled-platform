# ADR-0003: portled-ui ships its own image and Compose project, and the shared stack stays in portled-api

- **Status:** Accepted, 2026-12-24
- **Impact:** critical
- **Decided by:** user

## Context

Portled runs on one PC with Docker. The Compose project of portled-api holds the API, PostgreSQL, Keycloak with its realm, and the object store. It creates the Docker network `portled-link`, on which the document extractor's own Compose project is designed to join it.

portled-platform exists for central deployment, but holds no deployment yet. The new interface needs a place to run, and a client in the realm.

The user chose to add portled-ui the way the extractor is added, and to leave the working stack where it is. Moving it is a task of its own, once several services run together.

## Decision

- portled-ui has its own image, its own Compose project named `portled-ui`, and its own `.env`. It joins `portled-link` as an external network.
- It publishes one port, on `127.0.0.1` only: `http://127.0.0.1:3000` by default. It uses `127.0.0.1` and not `localhost`, because cookies ignore ports, and Keycloak's own cookies belong to `localhost`.
- The realm, with the new client `portled-ui`, stays in `portled-api/deploy/keycloak`. portled-api makes every change to it.
- portled-platform holds the documents about the whole system, and no deployment files.

## Consequences

- An operator starts two projects: portled-api's first, because it creates the network, then portled-ui's. Either can be stopped or upgraded alone.
- A change that needs a new setting in the realm is a step of portled-api, even when only portled-ui needs it.
- A later move of the stack to portled-platform needs its own design and an ADR that supersedes this one.
- portled-api and the object store answer on `127.0.0.1` too, so a browser that opens one of them sends it the session cookie of portled-ui. portled-api ignores cookies and redacts them in its logs. No page of Portled leads to the store.
- Nothing is reachable from another device. Opening Portled there needs HTTPS, an address and a decision about hosting.

## Alternatives considered

- **Move the whole stack to portled-platform first.** It gives one place and one command. It changes a deployment that works, together with its CI, smoke tests and documentation, before anyone sees a screen.
- **Add portled-ui to portled-api's Compose file.** It gives one command, but ties the release of the interface to the API's repository, and portled-api's CI would have to build another service.
