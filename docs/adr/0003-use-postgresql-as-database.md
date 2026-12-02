---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Use PostgreSQL as database

## Context and Problem Statement

The application stores relational data, e.g. the content of the landing page, FAQ entries, the wish list, the
questions and responses of the RSVP form and the metadata of uploaded media. The amount of data is small (about
50 guests). Some data has a structure that varies between entries, e.g. the answers to the configurable questions
of the RSVP form.

Which database is used?

## Decision Drivers

- The setup should be close to professional projects, as gaining experience is a goal of the project.
- Data with a varying structure should be storable without a large number of tables or columns.
- Tests should run against the same database as production.
- The database runs as a Docker container on the server.

## Considered Options

- SQLite
- H2
- MySQL / MariaDB
- PostgreSQL

## Decision Outcome

Chosen option: "PostgreSQL", because it is the common choice for new Spring Boot projects, supports data with a
varying structure with `jsonb` and can be used in tests with Testcontainers.

### Consequences

- Good, because data with a varying structure can be stored as `jsonb`, while all other data is stored in regular
  tables.
- Good, because integration tests run against a real PostgreSQL with Testcontainers.
- Good, because PostgreSQL is widely used in professional projects.
- Bad, because an additional container has to be operated, which needs more resources than an embedded database.
- Bad, because backups require a database dump instead of copying a single file.
- Bad, because the application is bound to PostgreSQL, as PostgreSQL specific features are used.

### Confirmation

The application, the integration tests and the local development environment use PostgreSQL.

## Pros and Cons of the Options

### SQLite

- Good, because the database is a single file without an additional container.
- Good, because backups are simple.
- Bad, because it is rarely used with Spring Boot in professional projects.
- Bad, because the support for JSON data and concurrent writes is limited.

### H2

- Good, because it runs embedded in the application and is often used in tests.
- Bad, because it is not intended for production.
- Bad, because it behaves differently than the production database in details, so tests against H2 can hide errors.

### MySQL / MariaDB

- Good, because it is widely used and supported by Spring Boot and Testcontainers.
- Neutral, because it offers a JSON type, but with fewer capabilities than `jsonb` of PostgreSQL.
- Bad, because it is used less often for new Spring Boot projects than PostgreSQL.

### PostgreSQL

- Good, because it is the common choice for new Spring Boot projects.
- Good, because `jsonb` can be queried and indexed.
- Good, because Testcontainers provides a dedicated module for it.
- Bad, because it needs more resources than SQLite.

## More Information

- Database migrations are described in [ADR-0004](0004-use-flyway-for-database-migrations.md).
- The rules for naming and using `jsonb` are defined in the
  [code conventions](../conventions/code-conventions.md#database-and-migrations).
