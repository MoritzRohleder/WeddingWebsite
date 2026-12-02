---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Generate the API client from the OpenAPI specification

## Context and Problem Statement

The Angular frontend calls the REST API of the Spring Boot backend. The DTOs and endpoints are defined in Java in the
backend and have to be used with matching types in TypeScript in the frontend. If the backend changes, the frontend
has to be adjusted accordingly.

How does the frontend access the API?

## Decision Drivers

- Types of requests and responses should not be defined twice.
- Changes of the API should be detected when compiling the frontend, not at runtime.
- The effort for adding new endpoints should be low.

## Considered Options

- Handwritten Angular services and TypeScript interfaces
- Client generated from the OpenAPI specification of the backend

## Decision Outcome

Chosen option: "Client generated from the OpenAPI specification of the backend", because it defines the API only once
in the backend and detects changes when compiling the frontend.

The backend generates its OpenAPI specification with springdoc. The frontend generates its services and interfaces
from this specification with openapi-generator.

### Consequences

- Good, because DTOs and endpoints are only defined once.
- Good, because the TypeScript compiler detects every place in the frontend that is affected by a change of the API.
- Good, because the OpenAPI specification documents the API.
- Bad, because the generation is an additional build step.
- Bad, because the names of controller methods and tags in the backend determine the names in the generated client,
  so they have to be chosen carefully.
- Bad, because generated code has to be excluded from formatting, linting and test coverage.

### Confirmation

Components and services of the frontend access the API only through the generated client. The only exceptions are
the resumable upload endpoints, which are accessed by Uppy with the tus protocol (see
[ADR-0006](0006-upload-guest-media-via-tus-through-backend.md)). The CI builds the frontend with a client generated
from the current backend.

## Pros and Cons of the Options

### Handwritten Angular services and TypeScript interfaces

- Good, because no additional build step and no generator configuration is needed.
- Good, because the services can be designed freely.
- Bad, because every DTO is defined twice, in Java and in TypeScript.
- Bad, because differences between backend and frontend are only detected at runtime.

### Client generated from the OpenAPI specification of the backend

- Good, because the API is defined once and the client always matches it.
- Good, because the approach is common in professional projects.
- Bad, because the generator has to be configured and integrated into the build.

## More Information

- [springdoc-openapi](https://springdoc.org/)
- [OpenAPI Generator](https://openapi-generator.tech/)
- The naming rules for controllers are defined in the [code conventions](../conventions/code-conventions.md#openapi).
