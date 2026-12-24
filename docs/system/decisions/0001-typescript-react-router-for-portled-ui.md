# ADR-0001: portled-ui is built with TypeScript, React and React Router on Node.js

- **Status:** Accepted, 2026-12-24
- **Impact:** critical
- **Decided by:** user

## Context

portled-ui is a new service. Its [vision](https://github.com/sokol88-dap/portled-ui/blob/main/docs/vision.md) asks for dense tables that follow a date and a currency, entry forms for twelve kinds of operation, a review of statement items beside their source, PDF pages with highlighted places, and screens that work on a phone. [ADR-0002](0002-portled-ui-is-a-backend-for-frontend.md) also gives it a server part, which signs people in and calls portled-api.

The other services are written in Python. One team of agents and one operator maintain all of them, so a second language has to earn its place.

The user chose TypeScript with React and React Router from three candidates, because one service then holds both the screens and their server part, and because ready accessible components and PDF viewers exist for React.

Versions and support dates, looked up on 2026-12-24 in the npm registry, the Node.js release schedule and the projects' own pages:

| Part | Current | Support |
|---|---|---|
| Node.js 26 | 26.15.1 | Active LTS since 2026-10-28, end of life 2029-04-30 |
| React | 19.3.1 | — |
| React Router | 8.5.5 | A new major version each year. The previous major gets security fixes. |
| TypeScript | 7.1.2, and 6.0.3 of the 6 line | — |
| SvelteKit | 3.7.0 | Version 3 was released on 2026-10-01 |
| Next.js | 16.5.3 | Active LTS until the next major version |

## Decision

- **Language:** TypeScript in strict mode, for the browser and the server part.
- **Framework:** React 19 with React Router 8 in **framework mode**, with server rendering. Loaders and actions run on the server and are the only code that calls portled-api.
- **React Server Components stay off.** In React Router they are unstable. In the libraries that implement them, a remote code execution hole of the highest severity was published in December 2025 (CVE-2025-55182).
- **Runtime:** Node.js 26, the active LTS line. One process serves the pages and the assets.
- **TypeScript starts on the 6.0 line.** On 2026-12-24 typescript-eslint 8.77 accepts only versions below 6.1, and the common generators of types from OpenAPI don't run on version 7. Moving to 7 is a change of its own, once those tools support it.
- portled-ui picks its smaller libraries in its own ADRs. It takes no library whose maintainers have ended security fixes. That excludes `openapi-typescript`, which gets no updates [since 2026-09-19](https://github.com/openapi-ts/openapi-typescript/issues/2874).

## Consequences

- The system has a second language with its own tools, checks and skills. portled-ui keeps the process and the structure of portled-api's documents, so only the stack differs.
- One repository, one image and one process hold the interface. There is no separate backend to version against the pages.
- React Router needs an upgrade about once a year, and keeps up with the newest minor of an LTS line of Node.js.
- portled-ui holds no accounting rules. TypeScript numbers are binary floating point, so amounts stay decimal strings from the API to the screen.

## Alternatives considered

- **Python with FastAPI, HTML templates and HTMX.** It keeps one language and portled-api's tools. The review screen, the PDF highlighting and the forms would need hand-written JavaScript that no type checker sees, and accessible widgets such as a searchable account picker would have to be built by hand.
- **TypeScript with SvelteKit 3.** It needs less code for each screen and has the same server part. Its current major version is under three months old, and fewer accessible components are ready to use.
- **TypeScript with Next.js 16.** It is the most widely used, but its App Router is built on React Server Components. It brings caching and rendering modes that no requirement asks for.
- **A React single-page app with a FastAPI backend.** It would have two toolchains in one service, and a private API between them to keep in step.
