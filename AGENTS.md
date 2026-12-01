# AGENTS.md

This file contains the instructions that all AI coding agents working on this repository follow.

Agent-specific files (`.github/copilot-instructions.md`, `.claude/CLAUDE.md`) reference this file and may
add details depending on how the respective agent is used. If an agent-specific file contradicts this file,
the agent-specific file takes precedence for that agent.

## Project Overview

A self-hosted wedding website: landing page, RSVP form with configurable questions, gift wish list, FAQ,
photo and video sharing via QR code and a hidden administration area. Guests do not need an account.

See the [README](README.md) for features, tech stack and architecture.

## Mandatory Rules

1. **Do not write or change code unless the maintainer explicitly asks for it.**
   By default, agents help with documentation, planning, reviews and explanations.
   "Code" includes application code, tests, build files, CI workflows, Dockerfiles and configuration.
2. **Branch names follow `ai/<agent>/<name>`**, e.g. `ai/claude/init-repo-docs` or `ai/copilot/<name>`.
   - If the work belongs to an issue, suggest `ai/<agent>/<issue-number>-<short-name>`.
   - **Always ask the maintainer for the branch name before creating a branch.** The maintainer may override
     the suggested name, even if an issue exists.
   - Exceptions for agents that cannot ask questions while working are defined in their agent-specific
     instruction file (e.g. `.github/copilot-instructions.md`).
3. **Create branches from `develop`**, unless the maintainer names a different base branch.
4. **Push changes to the agent branch and open a pull request** into the base branch.
   - Never push directly to `develop` or `master`.
   - Never merge pull requests. The maintainer reviews and merges every change.
5. **Follow the project conventions** in [CONTRIBUTING.md](CONTRIBUTING.md), especially:
   - [Conventional Commits](CONTRIBUTING.md#commit-messages) for commit messages and pull request titles
   - a [changelog](CONTRIBUTING.md#changelog) entry for every notable change
   - the [Code Conventions](docs/conventions/code-conventions.md)
6. **Never commit secrets or personal data.** No passwords, tokens, keys or real data of guests or of the
   couple, including in test data, examples and screenshots. Use fictional data and `.env.example` placeholders.
7. **Language**: All repository content (code, comments, documentation, commits, pull requests) is written in
   English. Conversations with the maintainer may be in German.
8. **Stay within the scope of the task.** Do not change unrelated files. Suggest further improvements instead
   of implementing them.
