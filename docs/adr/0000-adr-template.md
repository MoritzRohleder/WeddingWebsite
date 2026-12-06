---
status: draft
date: YYYY-MM-DD
decision-makers: {GitHub usernames of the decision makers, separated by commas}
---

<!--
  Template for architecture decision records, based on MADR (https://adr.github.io/madr/).
  Copy this file to docs/adr/NNNN-title-in-kebab-case.md, fill in all sections and remove this comment as well as
  the hints in the sections. Sections marked as optional can be removed if they are not needed.
  Add the new record to the overview in docs/adr/README.md.
-->

# {Short title of the decision, in the form "Use X for Y"}

## Changes Compared to ADR-NNNN

<!-- only for records that supersede another record -->

{Summarize in a few bullet points what changes compared to the superseded record and why.}

- {Change and reason}

## Context and Problem Statement

{Describe the context and the problem that requires a decision in two to three sentences.
You may phrase the problem as a question.}

## Decision Drivers

<!-- optional -->

- {Requirement, quality or constraint that influences the decision}
- …

## Considered Options

- {Option 1}
- {Option 2}
- …

## Decision Outcome

Chosen option: "{Option 1}", because {justification, e.g. the only option that meets a decision driver or the
option that resolves the drivers best}.

### Consequences

- Good, because {positive consequence}
- Bad, because {negative consequence}
- …

### Confirmation

<!-- optional -->

{How is the implementation of the decision confirmed? E.g. by a review, an automated check or a test.}

## Pros and Cons of the Options

### {Option 1}

{Short description of the option, if necessary}

- Good, because {argument}
- Neutral, because {argument}
- Bad, because {argument}

### {Option 2}

…

## More Information

<!-- optional -->

{Links to related decisions, documents or sources, and conditions under which the decision should be revisited.}
