---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Use the Git Flow branching model

## Context and Problem Statement

The project is developed mainly by the maintainer, supported by AI coding agents and possibly external contributors.
Features are released in planned versions (tracked as milestones), and during the wedding, urgent fixes may have to
be released independently of the ongoing development.

Which branching model is used?

## Decision Drivers

- Releases are prepared and published deliberately, with a version and a changelog.
- Urgent fixes can be released without releasing unfinished features.
- The history of the main branches should be clear.
- The model should be established, as gaining experience is a goal of the project.

## Considered Options

- GitHub Flow
- Trunk-based development
- Git Flow

## Decision Outcome

Chosen option: "Git Flow", because it separates the released state on `master` from the development on `develop` and
supports release preparation and hotfixes explicitly.

- `develop` is the default branch. Features, bug fixes and documentation are merged into it with **squash merges**.
- Releases and hotfixes are merged into `master` and `develop` with **merge commits**, so both branches keep a shared
  history.
- Both branches are protected by rulesets: changes only via pull requests, no force pushes and no deletion. Release
  tags cannot be changed or deleted.

### Consequences

- Good, because `master` always contains the latest release and hotfixes can be based on it.
- Good, because releases are prepared on a separate branch without blocking the development.
- Good, because squash merges keep one commit per change on `develop`.
- Bad, because the model has more branches and steps than GitHub Flow, which is overhead for a small team.
- Bad, because the merge method has to be chosen correctly for each pull request, as rulesets cannot distinguish
  between source branches.
- Bad, because release and hotfix branches have to be merged back into `develop`.

### Confirmation

The rulesets for `develop`, `master` and release tags are exported to `.github/rulesets/`. The branching model is
described in the [contributing guidelines](../../CONTRIBUTING.md#branching).

## Pros and Cons of the Options

### GitHub Flow

- Good, because it only consists of `main` and short-lived branches.
- Bad, because there is no separation between released and developed state, so every merge is a potential release.
- Bad, because there is no dedicated process for preparing releases and hotfixes.

### Trunk-based development

- Good, because changes are integrated very frequently.
- Bad, because it requires feature flags and a high level of test automation to keep the trunk releasable.
- Bad, because it is designed for teams with continuous delivery, which does not match planned releases.

### Git Flow

- Good, because released and developed state are separated.
- Good, because releases and hotfixes have a defined process.
- Bad, because it has more branches and steps than the other options.

## More Information

- [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
- Commit messages, pull requests and releases are described in the [contributing guidelines](../../CONTRIBUTING.md).
