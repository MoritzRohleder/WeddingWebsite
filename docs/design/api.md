# API

The frontend communicates with the backend via a REST API. The complete API is described by the OpenAPI specification,
which is generated from the backend, and used through the generated API client →
[ADR-0010](../adr/0010-generate-api-client-from-openapi.md). This file is the map of the API: which resources exist
and which requirements they serve. Requests and responses in detail are defined by the OpenAPI specification.

The rules for URLs, methods, status codes and data formats are defined in the
[Code Conventions](../conventions/code-conventions.md#api). In addition:

- The current event is addressed as `/events/current`, as the public website always relates to it → WW-HOST-004.
- Links with tokens (edit, upload and gallery links) are addressed by their token. An invalid token results in
  `404 Not Found`, also for deactivated links of other kinds → WW-PAGE-005.
- The API is cut into information packages, not into pages of the frontend. A page that shows information of several
  packages (e.g. the dashboard of the host area → WW-HOST-006) combines several endpoints in the frontend. The number
  of endpoints is kept as small as possible.
- Single entries (e.g. a question, a response or an FAQ entry) are addressed by their ID.
- The content blocks of the landing page are replaced as a whole with `PUT`, as the hosts edit them together with a
  preview and save them at once → WW-LAND-006.

## Public API

Public endpoints are located under `/api` and can be used without login. Endpoints that create data are protected
against automated submissions → WW-RSVP-008.

| Resource | Endpoints | Purpose | Requirements |
|----------|-----------|---------|--------------|
| Current event | `GET /api/events/current` | Data of the current event and the availability of the functions, e.g. whether the RSVP form, the wish list or the FAQ are shown | WW-HOST-004, WW-PAGE-002 |
| Content blocks | `GET /api/events/current/content-blocks` | Visible content blocks of the landing page | WW-LAND-001 to 004 |
| Assets | `GET /api/assets/{id}` | The image of an asset | WW-LAND-005 |
| Questions | `GET /api/events/current/questions` | Active questions of the RSVP form | WW-RSVP-001 to 004 |
| Responses | `POST /api/responses` | Submitting a response | WW-RSVP-005 |
| Response by edit link | `GET`, `PUT /api/responses/{editToken}` | Reading and editing a response via its edit link | WW-RSVP-006 |
| Wish list | `GET /api/events/current/wishlist` | Introduction text and visible items | WW-WISH-001, 002 |
| FAQ | `GET /api/events/current/faq-entries` | Visible FAQ entries | WW-FAQ-001 |
| Upload links | `GET /api/upload-links/{token}` | Name, state and allowed formats and file size of an upload link | WW-MEDIA-001 to 003 |
| Duplicate check | `POST /api/upload-links/{token}/duplicate-checks` | Checks by the checksum of a file whether it already exists and returns the preview of the existing file | WW-MEDIA-005 |
| Uploads | `/api/uploads` (tus) | Resumable uploads → [ADR-0006](../adr/0006-upload-guest-media-via-tus-through-backend.md) | WW-MEDIA-002, 004 |
| Gallery links | `GET /api/gallery-links/{token}` | Name and state of a gallery link | WW-MEDIA-008 |
| Gallery files | `GET /api/gallery-links/{token}/files` (paginated), `GET …/files/{id}/preview`, `GET …/files/{id}/content` | Files of the gallery, their previews and downloads | WW-MEDIA-009 |
| Gallery archive | `GET /api/gallery-links/{token}/archive` | All files of the gallery as one archive | WW-MEDIA-009 |
| Messages | `POST /api/messages` | Contact form for the hosts | WW-CONTACT-004 |
| Developer contact | `POST /api/developer-messages` | Contact page of the developers, transmitted to GitHub | WW-CONTACT-001, 002 |
| Legal information | `GET /api/legal-information` | Legal notice and privacy information of the hosts | WW-LEGAL-001 to 003 |
| Version | `GET /api/versions/current` | Version of the running application, to detect new versions | General Principles (New Versions) |

## Host API

Host endpoints are located under `/api/host` and require a login → WW-HOST-001. Every request counts as activity of
the session → WW-HOST-003.

| Resource | Endpoints | Purpose | Requirements |
|----------|-----------|---------|--------------|
| Session | `POST /api/host/sessions`, `GET`, `DELETE /api/host/sessions/current` | Login, state of the session and logout | WW-HOST-001 to 003 |
| Password | `PUT /api/host/accounts/current/password` | Changing the own password | WW-HOST-001 |
| Events | `GET`, `POST /api/host/events`, `GET`, `PATCH /api/host/events/{id}`, `POST …/{id}/reactivate` | Events, creating a new event and reactivation | WW-HOST-004 |
| Questions | `GET`, `POST /api/host/events/{id}/questions`, `GET`, `PATCH`, `DELETE /api/host/questions/{id}`, `PUT /api/host/events/{id}/question-order` | Managing the questions of an event | WW-RSVP-002 to 004, 009 |
| Responses | `GET /api/host/events/{id}/responses` (paginated), `GET`, `DELETE /api/host/responses/{id}`, `POST …/{id}/edit-link/regenerate` | Reviewing and deleting responses, retrieving and regenerating edit links | WW-RSVP-010 |
| Statistics | `GET /api/host/events/{id}/statistics` | Statistics of the responses | WW-RSVP-011 |
| Export | `GET /api/host/events/{id}/responses/export` | CSV export of the responses | WW-RSVP-010 |
| Content blocks | `GET`, `PUT /api/host/events/{id}/content-blocks` | Editing the landing page as a whole | WW-LAND-002, 006 |
| Assets | `POST /api/host/assets` | Uploading an image | WW-LAND-005 |
| Wish list | `GET`, `PATCH /api/host/events/{id}/wishlist` | Activation and introduction text | WW-WISH-001, 003 |
| Wish list items | `GET`, `POST /api/host/events/{id}/wishlist-items`, `GET`, `PATCH`, `DELETE /api/host/wishlist-items/{id}`, `PUT /api/host/events/{id}/wishlist-item-order` | Managing the items | WW-WISH-002, 003 |
| FAQ entries | `GET`, `POST /api/host/events/{id}/faq-entries`, `GET`, `PATCH`, `DELETE /api/host/faq-entries/{id}`, `PUT /api/host/events/{id}/faq-entry-order` | Managing the FAQ entries | WW-FAQ-002 |
| Upload links | `GET`, `POST /api/host/upload-links`, `PATCH /api/host/upload-links/{id}`, `POST …/{id}/regenerate`, `GET …/{id}/qr-code` | Managing upload links and their QR codes | WW-MEDIA-001 |
| Gallery links | `GET`, `POST /api/host/gallery-links`, `PATCH /api/host/gallery-links/{id}`, `POST …/{id}/regenerate`, `GET …/{id}/qr-code` | Managing gallery links and their QR codes | WW-MEDIA-008 |
| Media files | `GET /api/host/media-files` (paginated), `PATCH`, `DELETE /api/host/media-files/{id}`, `POST …/{id}/release`, `GET …/{id}/content`, `GET /api/host/media-files/archive` | Managing files: hiding, removing the uploader name, deleting, releasing from the quarantine and downloading | WW-MEDIA-006, 007, 010 |
| Storage | `GET /api/host/storage` | Used storage and storage space | WW-MEDIA-011 |
| Media settings | `GET`, `PUT /api/host/media-settings` | Settings of the media | WW-SET-002 |
| Notification settings | `GET`, `PUT /api/host/notification-settings` | Mail server, language, frequencies, summaries and retries | WW-NOTIFY-001, 003, 004, 006 |
| Notification recipients | `GET`, `POST /api/host/notification-recipients`, `DELETE /api/host/notification-recipients/{id}` | Recipients of the channels and of the alert channel | WW-NOTIFY-001, 005 |
| Test messages | `POST /api/host/notification-tests` | Sending a test message to a channel | WW-NOTIFY-001 |
| Failed notifications | `GET /api/host/failed-notifications`, `POST …/{id}/resend`, `DELETE …/{id}` | Sending failed notifications again or acknowledging them | WW-NOTIFY-006 |
| Messages | `GET /api/host/messages` (paginated), `PATCH`, `DELETE /api/host/messages/{id}` | General requests and privacy requests, marking them as done | WW-CONTACT-004 |
| Legal information | `GET`, `PUT /api/host/legal-information` | Legal notice and privacy information of the hosts | WW-LEGAL-001, 003 |

## Other Endpoints

| Endpoint | Purpose | Requirements |
|----------|---------|--------------|
| `/.well-known/security.txt` | Security contact, delivered as a static file of the frontend | WW-CONTACT-003 |
| `/actuator/health` | Health check of the application for the container runtime, without details | – |
