# ADR-0004: portled-api publishes its public API as a versioned contract file

- **Status:** Accepted, 2026-12-24
- **Impact:** routine
- **Decided by:** architect

## Context

portled-ui needs the types of `/api/v1` when it is built and tested, without a running API. Today the schema exists only at `GET /openapi.json` of a running portled-api. The internal contract with the extractor already works as a file that portled-api owns and the consumer copies unchanged.

## Decision

- portled-api commits the OpenAPI document of its public API as `docs/contracts/portled-api-v1.json`. It is generated from the code, and a test fails when the two differ.
- Its `info.version` is the version of the contract and starts at `1.0.0`. An addition raises the minor version. A change that would break a client that ignores unknown response fields is not made in v1: it needs `/api/v2` and a new ADR.
- portled-ui keeps an unchanged copy at the same path and generates its types from it. A step that needs an addition copies the newer file first.
- portled-ui ignores response fields it doesn't know, and shows a value it doesn't know, such as a new reason code, in a general form instead of failing.
- portled-api is upgraded before portled-ui, so a running API is never older than the contract the interface was built with.

## Consequences

- A change of the public API is visible as a diff in its pull request.
- Both sides can be tested alone: portled-ui against a stand-in that is checked against the contract.
- The file is large and generated. Reviewers read its diff, not the file.

## Alternatives considered

- **Generate the types from a running API during the build.** The build would need the API's whole stack, and would change without a commit in portled-ui.
- **A shared package of types.** It needs a registry and releases for one consumer.
- **Types written by hand.** They would drift from the API unnoticed.
