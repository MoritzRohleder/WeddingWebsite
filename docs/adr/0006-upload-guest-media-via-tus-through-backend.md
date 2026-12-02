---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Upload guest media via tus through the backend

## Context and Problem Statement

During the wedding, guests upload photos and videos with their smartphones via a QR code. Videos can be several
hundred megabytes large, and the mobile network at the location may be slow or unstable. The object storage is only
reachable from within the internal Docker network (see [ADR-0005](0005-use-garage-as-object-storage.md)).

How do the media get from the smartphones of the guests into the object storage?

## Decision Drivers

- Uploads of large files must survive interrupted connections without starting over.
- The object storage should not be reachable from the internet.
- File types, sizes and access tokens are validated centrally by the backend.
- The server is operated in a home network with a single public entry point.

## Considered Options

- Simple multipart upload to the backend
- Presigned URLs for direct uploads to the object storage
- Resumable uploads with the tus protocol through the backend

## Decision Outcome

Chosen option: "Resumable uploads with the tus protocol through the backend", because it is the only option that
resumes interrupted uploads while keeping the object storage internal.

The frontend uploads the files in chunks using [Uppy](https://uppy.io/) with its tus plugin. The backend receives the
chunks, validates the file once it is complete and transfers it to the object storage with a multipart upload.

### Consequences

- Good, because interrupted uploads are resumed instead of starting over.
- Good, because the object storage is not exposed to the internet and needs no CORS configuration.
- Good, because validation and limits are applied in one place.
- Bad, because all uploads pass through the backend, which needs temporary disk space for incomplete uploads.
- Bad, because additional libraries are needed in the frontend and the backend.
- Bad, because the tus endpoints do not follow the REST conventions of the API.

### Confirmation

The upload endpoints are implemented with the tus protocol. The object storage has no published ports. The end-to-end
tests cover the upload of media.

## Pros and Cons of the Options

### Simple multipart upload to the backend

- Good, because it is supported by Spring Boot without additional libraries.
- Bad, because an interrupted upload has to start over, which is likely for large videos on mobile networks.

### Presigned URLs for direct uploads to the object storage

- Good, because the uploads do not pass through the backend.
- Good, because presigned URLs are an important concept of the S3 API.
- Bad, because the object storage has to be reachable from the internet, including a CORS configuration.
- Bad, because the files can only be validated after they have been uploaded.
- Neutral, because resumable uploads are possible with S3 multipart uploads, but require more logic in the frontend.

### Resumable uploads with the tus protocol through the backend

- Good, because tus is an open standard for resumable uploads with libraries for the frontend and Java.
- Good, because the object storage stays internal.
- Bad, because the backend has to handle the complete upload traffic.

## More Information

- [tus protocol](https://tus.io/protocols/resumable-upload)
- Downloads from the gallery are also served through the backend. Presigned URLs only authorize a request, they do
  not make the internal object storage reachable. Direct downloads with presigned URLs would therefore require a new
  record that supersedes [ADR-0005](0005-use-garage-as-object-storage.md).
