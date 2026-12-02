---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Enforce formatting with tools, a pre-commit hook and CI checks

## Context and Problem Statement

The code should be formatted consistently, independent of the IDE and the settings of each contributor. Formatting
should not be a topic in reviews.

How is a consistent formatting ensured?

## Decision Drivers

- Contributors can use any IDE and any settings.
- The code in the repository is always formatted consistently.
- Formatting is not discussed in reviews.
- The solution works with protected branches and pull requests from forks.
- The formatting rules should be adjustable to the preferences of the project.

## Considered Options

- Manual style guide with an IDE code style
- Formatter with automatic fixes committed by the CI
- Formatter with a pre-commit hook and a check in the CI

## Decision Outcome

Chosen option: "Formatter with a pre-commit hook and a check in the CI", because it formats the code automatically
when committing and guarantees a consistent formatting in the repository without the restrictions of automatic
commits by the CI.

- Java is formatted by Spotless with the Eclipse formatter, whose configuration is stored in the repository and can be
  adjusted.
- All other files (TypeScript, HTML, SCSS, JSON, YAML, Markdown) are formatted by Prettier. TypeScript is
  additionally checked by ESLint.
- An EditorConfig provides the basic settings for the IDE.
- A pre-commit hook formats the changed files. The CI checks the formatting and fails if a file is not formatted.

### Consequences

- Good, because contributors can work with any IDE.
- Good, because the formatting rules are documented by configuration files instead of text.
- Good, because the formatting is checked automatically and not in reviews.
- Bad, because the pre-commit hook has to be installed locally. Without it, formatting errors are only detected by
  the CI.
- Bad, because the configuration of the Eclipse formatter has to be maintained.
- Bad, because the formatting of IntelliJ IDEA differs slightly from the Eclipse formatter unless a plugin is used.

### Confirmation

The CI runs `spotless:check`, `prettier --check` and `eslint` for every pull request.

## Pros and Cons of the Options

### Manual style guide with an IDE code style

- Good, because no tools have to be set up.
- Bad, because the rules have to be followed manually and are checked in reviews.
- Bad, because the code style is bound to a specific IDE.

### Formatter with automatic fixes committed by the CI

- Good, because contributors do not have to run the formatter themselves.
- Bad, because the CI cannot push to protected branches without bypassing the rulesets.
- Bad, because the CI cannot push to branches of pull requests from forks.
- Bad, because commits of the CI do not trigger further workflows without an additional token.
- Bad, because the local branch diverges after every push.

### Formatter with a pre-commit hook and a check in the CI

- Good, because the code is formatted before it is committed.
- Good, because the check works with protected branches and forks.
- Bad, because the hook can be skipped, which is caught by the CI.

## More Information

- The formatting rules are defined in the [code conventions](../conventions/code-conventions.md#formatting).
- Within this option, fixed formatters (e.g. Google Java Format, Palantir Java Format) were also considered. The
  Eclipse formatter was chosen, because its rules can be adjusted.
