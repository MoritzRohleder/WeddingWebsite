---
status: accepted
date: 2026-12-01
decision-makers: MoritzRohleder
---

# Use Garage as S3-compatible object storage

## Context and Problem Statement

Guests upload photos and videos of the wedding, and the administrator uploads images for the landing page and the
wish list. For about 50 guests, an estimated 10 to 40 GB of media have to be stored. The application is self-hosted
with Docker, and the media are stored on a disk of the server.

Where and how are the media stored?

## Decision Drivers

- The storage must be actively maintained, as it is part of an application that is reachable from the internet.
- The storage runs self-hosted in a Docker container with few resources.
- Experience with the S3 API is a learning goal of the project, as S3 is the de facto standard for object storage.
- The storage should be replaceable later (e.g. by a hosted S3 service) without changing the application code.

## Considered Options

- MinIO
- Garage
- Local file system of the backend
- Hosted object storage (e.g. AWS S3, Hetzner Object Storage)

## Decision Outcome

Chosen option: "Garage", because it is an actively maintained, lightweight, self-hosted S3-compatible storage, which
allows to learn the S3 API and keeps the storage replaceable.

The storage is only reachable from within the internal Docker network. The backend accesses it with the AWS SDK for
Java behind a `StorageService` interface.

### Consequences

- Good, because the application only depends on the S3 API, so the storage can be replaced by any S3-compatible
  service.
- Good, because Garage is actively maintained and designed for self-hosting on small hardware.
- Good, because the S3 API (buckets, object keys, multipart uploads, presigned URLs) can be learned.
- Bad, because Garage has no web interface. Buckets and access keys are set up with its command line tool, which
  requires an initialization script.
- Bad, because there is no dedicated Testcontainers module for Garage. Integration tests start it as a generic
  container.
- Bad, because Garage supports fewer S3 features than MinIO or AWS S3 (e.g. no bucket policies), which are not
  needed by this project.

### Confirmation

The backend accesses the storage only through the `StorageService` interface. Integration tests run against a Garage
container.

## Pros and Cons of the Options

### MinIO

- Good, because it is widely used and offers a web interface.
- Good, because it supports a large part of the S3 API.
- Bad, because the community edition is no longer maintained: official Docker images are no longer published since
  October 2025, the project was set to maintenance mode in December 2025 and the repository was archived in 2026.
- Bad, because security fixes are no longer provided reliably, which is not acceptable for an application reachable
  from the internet.

### Garage

- Good, because it is actively maintained and open source.
- Good, because it runs as a single binary with low resource usage on a single node.
- Good, because it is S3-compatible.
- Bad, because it has no web interface and a smaller community than MinIO.

### Local file system of the backend

- Good, because it is the simplest solution without an additional container.
- Bad, because no experience with the S3 API is gained.
- Bad, because a later move to an object storage requires changes to the application code.

### Hosted object storage

- Good, because the storage does not have to be operated.
- Bad, because it causes ongoing costs, while the budget of the project is limited to the domain.
- Bad, because the photos and videos of the guests are stored with a third party.

## More Information

- [Garage](https://garagehq.deuxfleurs.fr/)
- [MinIO repository](https://github.com/minio/minio) (archived)
- The decision should be revisited if the media are to be stored outside of the server, e.g. for backups or
  scalability.
