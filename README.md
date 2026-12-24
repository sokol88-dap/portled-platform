# portled-platform

Centralized deployment, infrastructure, configuration, and release management for the Portled ecosystem.

Today it holds the design of the whole system. Each service still ships its own deployment, as [ADR-0003](docs/system/decisions/0003-each-service-ships-its-own-deployment.md) explains.

| Document | Read it to learn |
|---|---|
| [architecture.md](docs/system/architecture.md) | Which services there are, what each one owns, where they run, and what still works when one is down |
| [contracts.md](docs/system/contracts.md) | How the services talk to each other: authentication, versions, timeouts, retries and refusals |
| [roadmap.md](docs/system/roadmap.md) | The order of work across services, and what only the user can do |

## Decisions

| ADR | Decision | Impact |
|---|---|---|
| [0001](docs/system/decisions/0001-typescript-react-router-for-portled-ui.md) | portled-ui is built with TypeScript, React and React Router on Node.js | critical |
| [0002](docs/system/decisions/0002-portled-ui-is-a-backend-for-frontend.md) | portled-ui signs people in on its server and keeps their tokens in memory | critical |
| [0003](docs/system/decisions/0003-each-service-ships-its-own-deployment.md) | portled-ui ships its own image and Compose project, and the shared stack stays in portled-api | critical |
| [0004](docs/system/decisions/0004-public-api-contract-file.md) | portled-api publishes its public API as a versioned contract file | routine |

An accepted ADR is never edited. A new one supersedes it.

## Services

- [portled-api](https://github.com/sokol88-dap/portled-api): the portfolio ledger
- [portled-ui](https://github.com/sokol88-dap/portled-ui): the web interface
- [portled-doc-extractor](https://github.com/sokol88-dap/portled-doc-extractor): reads uploaded statements
