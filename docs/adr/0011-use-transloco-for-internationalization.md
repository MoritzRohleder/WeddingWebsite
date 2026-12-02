---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Use Transloco for internationalization

## Context and Problem Statement

The website is only required in German. Nevertheless, the maintainer wants to learn how to internationalize an
Angular application, so the user interface is additionally provided in English. Content maintained in the
administration area (e.g. FAQ entries) is not translated and is shown in the language it was written in.

How are the texts of the user interface translated?

## Decision Drivers

- Internationalization of the user interface is a learning goal.
- URLs must not change, as printed QR codes link to the upload page.
- Switching the language should not lose input, e.g. of a partially filled form.
- The effect on build, deployment and routing of the backend should be small.

## Considered Options

- No internationalization library (texts directly in German)
- Angular i18n (`@angular/localize`)
- Transloco

## Decision Outcome

Chosen option: "Transloco", because it translates the texts at runtime with a single build, keeps the URLs unchanged
and switches the language without reloading the page.

The translations are stored as JSON files with keys per feature. The usage of Transloco is limited to the pipe and
`translate()`, so that a later switch to Angular i18n remains possible.

### Consequences

- Good, because there is only one build and the URLs stay the same for all languages.
- Good, because the language is switched immediately without losing input.
- Good, because the backend does not need language-specific routing.
- Bad, because an additional dependency is used.
- Bad, because a missing or misspelled key is only noticed at runtime, unless it is checked by a tool.
- Bad, because the translations are loaded at runtime.

### Confirmation

Texts in templates and code are referenced by keys. Every key exists in the German and the English translation file.

## Pros and Cons of the Options

### No internationalization library

- Good, because it requires no additional effort.
- Bad, because the learning goal is not met.
- Bad, because adding a language later requires changing every text.

### Angular i18n

- Good, because it is the official solution of Angular.
- Good, because the texts are translated at build time, which is fast at runtime.
- Bad, because one build per language is created and every language needs its own URL prefix (e.g. `/de/`, `/en/`).
- Bad, because the backend has to route the language prefixes and redirect URLs without prefix, including the links
  of the QR codes.
- Bad, because switching the language reloads the page and loses unsaved input.

### Transloco

- Good, because translations are stored as JSON files with keys, which is easy to understand.
- Good, because one build serves all languages.
- Bad, because it is a third-party library.

## More Information

- [Transloco](https://jsverse.github.io/transloco/)
- The rules for keys and translations are defined in the
  [code conventions](../conventions/code-conventions.md#internationalization).
