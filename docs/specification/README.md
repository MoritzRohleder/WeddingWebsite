# Functional Specification

This specification defines **what** the WeddingWebsite does and **how it behaves from a functional point of view**.
It describes the intended target state of the application, not a current implementation.

How code is written in this project is defined in the [code conventions](../conventions/code-conventions.md). Why the
architecture looks the way it does is documented in the [architecture decision records](../adr/README.md).

## Structure

| File | Content | Requirement IDs |
|------|---------|-----------------|
| [Glossary](glossary.md) | Definitions of the terms used in this specification | – |
| [General Principles](general-principles.md) | Rules that apply to the whole application, reference flows, open points and extension potential | – |
| [RSVP](rsvp.md) | Responding to the invitation and managing the questions and responses | `WW-RSVP-NNN` |

## Reading the Specification

- All content in blockquotes (examples, notes and reference flows) is illustrative and serves as a reading aid. All
  other content is normative. If illustrative content differs from normative content, the normative content takes
  precedence.
- Every requirement has a unique ID in the format `WW-<AREA>-<NNN>`, e.g. `WW-RSVP-001`.
- A requirement may list other requirements it depends on under **Dependencies**.
- Reference flows illustrate complete processes across several requirements. They are described in the
  [general principles](general-principles.md#reference-flows).

## Changing the Specification

- The specification is changed via pull requests, usually together with the implementation of a feature, e.g. if a
  feature has to be implemented differently than specified.
- Changes of the specification do not require a changelog entry.
- As long as a requirement is not referenced (e.g. by an issue), it can be changed, deleted or renumbered freely.
- Once a requirement is referenced, it can be changed as long as its topic stays the same. A requirement that is no
  longer valid is not deleted, but marked as removed with the reason, and its ID is not reused. If the topic of a
  requirement changes, it is marked as removed and a new requirement with a new ID is created.
- Open points have to be resolved before the affected requirements are implemented. Extension potential lists ideas
  that may be specified later.
- Acceptance criteria are not part of the specification. They are defined in the issues that implement the
  requirements and reference the requirement IDs.
- Decisions with significant alternatives are documented additionally as an
  [architecture decision record](../adr/README.md).
