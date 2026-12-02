---
status: accepted
date: 2026-12-01
decision-makers: MoritzRohleder
---

# Record architecture decisions in MADR format

## Context and Problem Statement

During the planning of the project, many decisions with long-term impact were made, e.g. about the tech stack, the
storage of media and the development workflow. Most of them were made after weighing several alternatives.
Without documentation, the reasons for these decisions get lost, and it becomes unclear later whether a decision is
still valid or why an obvious alternative was not chosen.

How do we document architecture decisions, so that their context, the considered alternatives and their
consequences remain traceable?

## Decision Drivers

- The reasons and the rejected alternatives of a decision have to be traceable later.
- Decisions are versioned together with the code and reviewed in pull requests.
- Creating a record must be quick, otherwise it is skipped.
- The format should be an established standard.

## Considered Options

- No dedicated documentation (decisions only in code, commits and pull requests)
- Decisions in issues or a GitHub wiki
- Architecture decision records in the format of Michael Nygard
- Architecture decision records in the MADR format

## Decision Outcome

Chosen option: "Architecture decision records in the MADR format", because it documents the considered options with
their pros and cons, which is the most valuable information for later decisions, and it is versioned and reviewed
together with the code.

The following rules apply:

- Each record documents exactly one decision and is stored as `docs/adr/NNNN-title-in-kebab-case.md` with a
  consecutive four-digit number, starting at `0001`. New records are created from the
  [template](0000-adr-template.md).
- A record has one of the following statuses:

  | Status | Meaning |
  |--------|---------|
  | `draft` | The decision is being worked out, e.g. while the options are researched. The record can be changed freely |
  | `proposed` | The record is complete and reviewed by the affected code owners. It must not be changed |
  | `accepted` | The decision was accepted by the code owners and is valid |
  | `rejected` | The decision was rejected by the code owners |
  | `superseded by ADR-NNNN` | The decision was replaced by the decision of the referenced record |

- A record follows this workflow:
  1. Whoever faces an architecture decision creates a record with the status `draft`. The record can be merged and
     changed while the options are researched.
  2. Once the record is complete, its author sets the status to `proposed` in a pull request and requests a review
     from the code owners of the affected areas. From then on, the record is not changed, so the decision is made
     on a stable basis.
  3. The code owners set the status to `accepted` or `rejected`.
  4. After a rejection, the author can set the status back to `draft`, revise the record and start the workflow
     again.
- Only the following status transitions are allowed:

  | From | To | By |
  |------|----|----|
  | `draft` | `proposed` | Author |
  | `proposed` | `accepted` or `rejected` | Code owners of the affected areas |
  | `rejected` | `draft` | Author |
  | `accepted` | `superseded by ADR-NNNN` | Author of the superseding record, once that record is accepted |

  `superseded by ADR-NNNN` is a final status.
- A decision is never dropped without a new record. If a decision is no longer valid, e.g. because the affected
  feature is removed, a new record documents this and supersedes the old one.
- The decision makers are listed with their GitHub usernames, so it is clear who made a decision.
- Only records with the status `draft` can be changed.
- An accepted record is not changed anymore, except for its status and for corrections that do not change its
  meaning (e.g. typos or broken links). If a decision changes, a new record is created that supersedes the old one.
- A record is written for decisions that shape the architecture or the way of working, are hard to reverse or were
  made after weighing real alternatives. Smaller rules are documented in the
  [code conventions](../conventions/code-conventions.md) or the [contributing guidelines](../../CONTRIBUTING.md).
- Every record is listed in the [overview](README.md).
- Records are written in English and do not require a changelog entry.

### Consequences

- Good, because the reasons and the rejected alternatives of a decision remain traceable.
- Good, because decisions are reviewed in pull requests like code.
- Good, because the history of a decision is preserved when it is superseded.
- Bad, because writing a record takes additional time.
- Bad, because the overview has to be maintained manually.

### Confirmation

New records and status changes are checked in the review of the pull request that introduces them.

## Pros and Cons of the Options

### No dedicated documentation

- Good, because it requires no additional effort.
- Bad, because the reasons are scattered across commits and pull requests or not documented at all.
- Bad, because rejected alternatives are not documented anywhere.

### Decisions in issues or a GitHub wiki

- Good, because issues and wikis are easy to edit.
- Bad, because they are not versioned together with the code and not reviewed in pull requests.
- Bad, because the wiki was deliberately disabled for this repository, as the documentation is kept in the
  repository.

### Architecture decision records in the format of Michael Nygard

The original format with the sections title, status, context, decision and consequences.

- Good, because it is short and quick to write.
- Good, because it is a widely known standard.
- Bad, because the considered alternatives and their pros and cons have no dedicated section.

### Architecture decision records in the MADR format

Markdown Architectural Decision Records extend the format of Michael Nygard with decision drivers, considered
options and their pros and cons.

- Good, because the considered options and their evaluation are documented in a structured way.
- Good, because it is an established standard with a ready-to-use template.
- Neutral, because a record is slightly longer than in the format of Michael Nygard.

## More Information

- [MADR](https://adr.github.io/madr/)
- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
  by Michael Nygard
