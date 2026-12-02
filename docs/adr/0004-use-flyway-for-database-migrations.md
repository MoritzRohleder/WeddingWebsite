---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Use Flyway for database migrations

## Context and Problem Statement

The database schema evolves with every feature. The changes have to be applied reproducibly to the local development
environment, the tests and production, and they have to be reviewable in pull requests.

How is the database schema created and changed?

## Decision Drivers

- Schema changes are versioned together with the code and applied automatically at startup.
- The exact SQL executed on the database should be visible in the review.
- PostgreSQL specific features (e.g. `jsonb`, `timestamptz`) are used, see
  [ADR-0003](0003-use-postgresql-as-database.md).
- The tool should be simple to learn and to use.
- Liquibase is already known to the maintainer, so a different tool offers additional learning.

## Considered Options

- Schema generation by Hibernate (`ddl-auto=update`)
- Liquibase
- Flyway

## Decision Outcome

Chosen option: "Flyway", because migrations are plain SQL files that are reviewed exactly as they are executed, it
uses PostgreSQL features without workarounds and it has fewer concepts than Liquibase.

### Consequences

- Good, because every migration is a plain SQL file, which is reviewed exactly as it is executed.
- Good, because the schema is reproducible in every environment.
- Good, because Hibernate only validates the schema (`ddl-auto=validate`) and never changes it.
- Bad, because the free version of Flyway does not support rollbacks. Errors are corrected with a new migration.
- Bad, because the migrations are bound to PostgreSQL.
- Bad, because migrations of parallel branches can use the same version number, which is detected by the CI and
  requires renumbering.

### Confirmation

The application applies the migrations at startup and validates the schema against the entities. Integration tests
run with the migrated schema.

## Pros and Cons of the Options

### Schema generation by Hibernate

- Good, because no migrations have to be written.
- Bad, because columns are never removed or renamed, which leaves outdated columns and data behind.
- Bad, because the changes applied to the database are not visible and not reviewable.
- Bad, because it is not used in production by professional projects.

### Liquibase

- Good, because it supports rollbacks and contexts (e.g. data only for development).
- Good, because changes can be described independently of the database.
- Neutral, because the maintainer already has some experience with it.
- Bad, because PostgreSQL specific features require plain SQL anyway, which removes the database independence.
- Bad, because it has more concepts (master changelog, changesets with ID and author).

### Flyway

- Good, because migrations are plain SQL files with the version in the file name.
- Good, because it has few concepts and is quick to learn.
- Good, because repeatable migrations (e.g. for views) are supported.
- Bad, because rollbacks are not supported in the free version.

## More Information

- The naming and organization of migrations is defined in the
  [code conventions](../conventions/code-conventions.md#migrations).
- The decision should be revisited if the application has to support a database other than PostgreSQL.
