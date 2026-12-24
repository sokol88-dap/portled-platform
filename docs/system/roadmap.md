# Roadmap

The order of work across services. Each step is described in the plan of its own service, `docs/development-plan.md`. A step that waits for another service names it on its `Waits for` line, and this document says the same.

## Where things stand

On 2026-12-24:

- **portled-api** is built and merged up to step 4.4. What remains of its steps 4.2 to 4.4 waits for the extractor's image and gets steps of its own then.
- **portled-ui** has a vision and a plan, and no code.
- **portled-doc-extractor** has no design yet. portled-api hands over its requirements in `docs/extractor-requirements.md`.
- **portled-platform** holds these documents.

## First release of portled-ui

| Order | Steps | What a person can do afterwards | Waits for |
|---|---|---|---|
| 1 | portled-ui 0.1 | Nothing yet. The agent skills are complete, work in every tool and are guarded by a check. Every later step follows them. | — |
| 2 | portled-ui 0.2 to 0.5.1 | Nothing yet: the project, its image and its basic components exist | — |
| 3 | portled-api 5.1 and 5.1.1 | Nothing new. The public contract is a file, and lists every reason code. | — |
| 4 | portled-ui 1.1 and 1.1.1 | Nothing new. The interface can call the API with checked types. | portled-api 5.1.1 |
| 5 | portled-api 5.2 | Nothing new. Keycloak knows the interface. | — |
| 6 | portled-ui 1.2 to 1.3.1 | Sign in, sign out, and see a plain list of what they hold | portled-api 5.2 |
| 7 | portled-api 5.3 to 5.5, then portled-ui 2.1 and 2.2 | See every holding on any date, in groups, with its value, and open an account | portled-api 5.3, portled-api 5.4, portled-api 5.5 |
| 8 | portled-api 5.5.1 and 5.5.2, then the rest of portled-ui stage 2 | Ask why a number is what it is, and complete a partial total with rates | portled-api 5.5.1, portled-api 5.5.2 |
| 9 | portled-ui stage 3 | Start from nothing, record everything by hand, and correct it | — |
| 10 | portled-api 5.6 to 5.7, then portled-ui stage 4 | Upload a statement, review it beside its source, and record it | portled-api 5.6, portled-api 5.6.1, portled-api 5.7 |
| 11 | portled-ui stage 5 | Use all of it on a phone's width and with a keyboard, from a README that starts from nothing | — |

portled-api 5.7 makes its controlled extractor runnable against a local stack, with synthetic statements. So the review can be built, tested and tried out before portled-doc-extractor exists. Real statements wait in the queue until it does.

## Afterwards

In this order, each with a design of its own:

1. **The statement calendar** of portled-ui: which months of which account a statement confirms. It needs nothing new from portled-api.
2. **portled-doc-extractor**, which can also be built beside the interface. Nothing in portled-ui waits for it.
3. **Automatic rates and prices** in portled-api, and after them a chart of value over time.
4. **The shared stack in portled-platform**, and with it HTTPS and opening Portled from another device.

## What only the user can do

| When | What |
|---|---|
| After the design is reviewed | Merge the design pull requests: portled-platform, portled-api, then portled-ui |
| After portled-api 5.2, on a stack that already exists | Add the client `portled-ui` to the realm once, as portled-api's `docs/operations.md` then says. Keycloak never imports a realm again. |
| Before the first start of portled-ui | Copy the client's secret from Keycloak into portled-ui's `.env` |
