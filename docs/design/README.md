# Technical Design

The technical design describes **how** the WeddingWebsite is built: its building blocks, its data model, its API and
the technical flows between them. It contains everything that is too technical for the
[functional specification](../specification/README.md).

The design is independent of the hardware and of the hosting. It only describes which services the software needs,
not where or on which machine they run.

## Delimitation

| Document | Answers |
|----------|---------|
| [Functional specification](../specification/README.md) | **What** the website does from a functional point of view |
| [Architecture decision records](../adr/README.md) | **Why** a technical decision was made, with its alternatives |
| [Code conventions](../conventions/code-conventions.md) | **How** code is written |
| Technical design | **How** the software is structured and how its parts work together |

The technical design refers to requirements of the specification by their IDs (e.g. `WW-RSVP-001`) and to decisions by
their ADR number, instead of repeating them. It has no requirement IDs of its own.

## Structure

| File | Content |
|------|---------|
| [Building Blocks](building-blocks.md) | Packages of the backend and folders of the frontend, their responsibilities and dependencies |
| [Data Model](data-model.md) | Tables of the database, their columns and relations |
| [API](api.md) | Map of the REST API and the requirements its resources serve |
| [Flows](flows.md) | Technical flows, e.g. of uploads, notifications and sessions, and the background jobs |
| [Configuration](configuration.md) | Configuration and administration of the application by the operator |
| [Runtime Environment](runtime.md) | Services the application needs at runtime, their network and data |

## Changing the Technical Design

- The technical design is changed via pull requests, together with the code it describes or in advance for planned
  changes.
- If a change of the code affects the building blocks, the data model, the API or a technical flow, the technical
  design is updated in the same pull request.
- Changes of the technical design do not require a changelog entry.
