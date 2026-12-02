---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Deliver Spring Boot and Angular as a single container image

## Context and Problem Statement

The website consists of a public part for the guests, an administration area and a REST API that stores responses,
content and media. It is operated with Docker on a single server. Besides delivering the website, a goal of the
project is to gain experience with professional software development using technologies that are relevant in
practice.

Which technologies are used for the frontend and the backend, and how are they delivered?

## Decision Drivers

- The maintainer is familiar with Spring Boot and Angular and wants to deepen this experience.
- Frontend and backend should be clearly separated in the code.
- Deployment should be as simple as possible, ideally one artifact per release.
- Frontend and backend should be served from the same origin, so that no CORS configuration is needed.

## Considered Options

- Next.js as full-stack framework
- Spring Boot and Angular in separate containers
- Spring Boot and Angular in a single container image

## Decision Outcome

Chosen option: "Spring Boot and Angular in a single container image", because it matches the learning goal and keeps
the deployment simple: the Angular application is built in a multi-stage Docker build and served as static files by
the Spring Boot application.

### Consequences

- Good, because a release consists of exactly one image, so frontend and backend versions always match.
- Good, because frontend and API share the same origin, so no CORS configuration is needed.
- Good, because the API does not need to be versioned, as frontend and backend are always released together.
- Bad, because a frontend that is already loaded in a browser keeps running after a deployment. The frontend has to
  detect a new version and ask the user to reload the page, so that incompatible API changes do not break e.g. a
  partially filled form.
- Bad, because the backend has to forward all routes of the Angular application to its `index.html`.
- Bad, because every change of the frontend requires building the complete image.
- Neutral, because frontend and backend cannot be scaled independently, which is not needed for this project.

### Confirmation

The Dockerfile builds the Angular application and packages it into the Spring Boot application. The CI publishes one
image per build.

## Pros and Cons of the Options

### Next.js as full-stack framework

- Good, because frontend and backend are written in one language and one project.
- Good, because the maintainer is familiar with it.
- Bad, because the learning goal with Spring Boot and Angular is not met.
- Bad, because the separation between frontend and backend is less strict.

### Spring Boot and Angular in separate containers

- Good, because frontend and backend can be deployed and scaled independently.
- Bad, because an additional container (e.g. a web server for the frontend) has to be operated.
- Bad, because the versions of frontend and backend can diverge, which requires a versioned API.
- Bad, because frontend and API either need CORS or an additional routing configuration in the reverse proxy.

### Spring Boot and Angular in a single container image

- Good, because one artifact contains the complete application.
- Good, because frontend and API share the same origin.
- Bad, because the build of the image takes longer, as both parts are always built.
- Bad, because the backend has to forward the routes of the Angular application.

## More Information

- As frontend and backend are separated in the code, they can be split into separate containers later with
  moderate effort: the frontend is served by its own web server, and the reverse proxy routes `/api` to the backend
  and all other requests to the frontend, which keeps a single origin. This would require a new record that
  supersedes this one.
- The structure of frontend and backend is defined in the [code conventions](../conventions/code-conventions.md).
