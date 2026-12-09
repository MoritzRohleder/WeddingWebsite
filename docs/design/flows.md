# Technical Flows

This file describes the technical flows that are not obvious from the building blocks, the data model and the API.
The functional flows are described as reference flows in the
[general principles](../specification/general-principles.md#reference-flows) of the specification.

## Responses

```mermaid
sequenceDiagram
    participant Browser
    participant RSVP as Backend (rsvp)
    participant DB as Database
    participant Notification as Backend (notification)
    Browser->>RSVP: GET active questions
    Browser->>Browser: Apply display rules and conditions
    Browser->>RSVP: POST response
    RSVP->>RSVP: Validate deadline, guests and answers
    RSVP->>DB: Store response, guests, answers and edit token
    RSVP-->>Browser: Confirmation with edit link
    RSVP->>Notification: ResponseSubmittedEvent (after commit)
    Notification->>DB: Add notifications and confirmation e-mail to the outbox
```

1. The frontend loads the active questions of the current event and evaluates the display rules and conditions
   locally, so that the form reacts immediately → WW-RSVP-001, WW-RSVP-004.
2. On submission, the backend validates the response again with the same rules, as validation in the frontend is for
   usability only → [Code Conventions](../conventions/code-conventions.md#security). Answers to questions that are not
   shown are discarded → WW-RSVP-004.
3. The backend stores the response, its guests and answers in one transaction and generates the edit token.
4. After the transaction has been committed, `rsvp` publishes a `ResponseSubmittedEvent` or `ResponseChangedEvent`.
   As the event is only published after the commit, a notification is never sent for a response that was not stored
   → WW-RSVP-005.
5. `notification` handles the event as described in [Notifications](#notifications). If the response has an e-mail
   address, a confirmation e-mail is added to the outbox as well.

**Deadline:** Whether the deadline has passed is evaluated by the backend for every request with the end of the
deadline day in the time zone of the event → WW-RSVP-007. A request after the deadline is rejected with
`409 Conflict`; the frontend keeps the input of the form.

## Media Upload

```mermaid
sequenceDiagram
    participant Browser
    participant Backend
    participant Storage as Object storage
    participant Scanner as Malware scanner
    Browser->>Backend: GET upload link (formats, maximum size)
    Browser->>Browser: Compute SHA-256 of the file
    Browser->>Backend: POST duplicate check
    Browser->>Backend: tus upload in chunks
    Backend->>Backend: Store chunks in the temporary directory
    Backend->>Backend: Check format by content, size and storage space
    Backend->>Storage: Store original under a random key
    Backend->>Backend: Create media file with status PENDING
    Backend-->>Browser: Upload completed
    Backend->>Scanner: Scan original (background job)
    Scanner-->>Backend: Result
    Backend->>Storage: Store processed file and preview, delete original
```

1. **Preparation:** The frontend loads the upload link with the allowed formats and the maximum file size, so that
   files that are not allowed are rejected before the upload → WW-MEDIA-003. It computes the SHA-256 checksum of
   each file in the browser and asks the backend whether a file with this checksum exists → WW-MEDIA-005.
2. **Upload:** The file is uploaded with the tus protocol, using Uppy in the frontend →
   [ADR-0006](../adr/0006-upload-guest-media-via-tus-through-backend.md). The metadata of the upload contains the
   token of the upload link and the optional uploader name, never the file name as a path. The backend checks the
   upload link, the size and the storage space when the upload is created, so that an upload that is not allowed
   is rejected before any data is transferred.
3. **Completion:** The chunks are stored in a temporary directory of the backend. When the upload is complete, the
   backend determines the format by the content of the file, checks it against the allowed formats, stores the
   original in the object storage under a random key and creates the media file with the status `PENDING`. The
   temporary data is deleted. Incomplete uploads are deleted by a background job after a while.
4. **Scan:** A background job of `media` scans pending files with the malware scanner →
   [ADR-0014](../adr/0014-scan-uploaded-media-for-malware.md):
   - No malware found: the status becomes `CLEAN` and the file is processed.
   - Malware found, or a limit of the scanner exceeded: the status becomes `QUARANTINED`, and an alert is sent.
   - Scanner unavailable, timeout or error: the status stays `PENDING`, and the scan is repeated by the next run. If
     the file is still pending after the configured period, an alert is sent once → WW-MEDIA-006.
5. **Processing:** For clean files, `media` reads the metadata (capture time, dimensions, duration), writes the
   processed file without location data, generates a preview, stores both in the object storage and deletes the
   original → WW-MEDIA-007. Released quarantined files are processed in the same way.

**Downloads:** Files, previews and archives are streamed through the backend after the token or the login has been
checked, as the object storage is not reachable from the internet →
[ADR-0006](../adr/0006-upload-guest-media-via-tus-through-backend.md). Archives are created while they are streamed,
without temporary files.

## Notifications

```mermaid
sequenceDiagram
    participant Feature as Backend (feature)
    participant Notification as Backend (notification)
    participant DB as Database
    participant Job as Background jobs
    participant Channel as Mail server / Discord
    Feature->>Notification: Event (after commit)
    Notification->>DB: Add messages to the outbox (alerts and "immediately")
    loop Every minute
        Job->>DB: Read due messages
        Job->>Channel: Send message
        alt Sent
            Job->>DB: Delete message
        else Failed
            Job->>DB: Schedule retry or mark as failed
        end
    end
    loop Every quarter of an hour
        Job->>Feature: Ask for figures of due summaries
        Job->>DB: Add summaries to the outbox
    end
```

Notifications are sent via an outbox: every message is stored in `notification_delivery` before it is sent →
WW-NOTIFY-006.

1. **Event:** A feature publishes an event after its transaction has been committed, e.g. `ResponseSubmittedEvent`,
   `MediaQuarantinedEvent` or `PrivacyRequestReceivedEvent`.
2. **Decision:** `notification` handles the event:
   - Alerts → WW-NOTIFY-005 are added to the outbox for every recipient of the alert channel.
   - Other events are added to the outbox for every channel with the frequency "immediately" → WW-NOTIFY-003.
     Channels with a summary pick them up later, channels with "off" ignore them.
3. **Delivery:** A background job sends all pending messages whose time has come. A sent message is deleted. If
   sending fails, the number of attempts is increased and the next attempt is scheduled with the interval of this
   retry → WW-SET-002. After the last retry, the message is marked as failed and listed in the host area.
4. **Summaries:** A background job runs every quarter of an hour. For every channel, type and event whose summary is
   due in the time zone of the event → WW-NOTIFY-004, it asks the features for their figures since the end of the
   last summarized period, adds the summary to the outbox and stores the end of the period in `summary_state`.

As the outbox is stored in the database, no message is lost when the application is restarted. Messages that were
due during a downtime are sent after the start.

The content of a message is rendered in the language of the notifications. Notifications contain no personal data →
WW-NOTIFY-002. Confirmation e-mails to users are the only messages with personal data. They are deleted when they
were sent or acknowledged.

## Login and Session

```mermaid
sequenceDiagram
    participant Browser
    participant Auth as Backend (auth)
    participant DB as Database
    Browser->>Auth: POST session (user name, password)
    Auth->>DB: Check lock and password
    alt Valid
        Auth->>DB: Reset failed attempts
        Auth-->>Browser: Session cookie
    else Invalid or locked
        Auth->>DB: Increase failed attempts, lock if necessary
        Auth-->>Browser: Same error for every failure
    end
    loop While the host is active
        Browser->>Auth: Requests extend the session
    end
    Browser->>Browser: Warning two minutes before expiry
```

1. The host logs in with user name and password. The backend checks the lock and the password. On failure, it
   increases the failed attempts and locks the account after the configured number → WW-HOST-002. Every failure
   returns the same response.
2. On success, the backend creates a session with an `HttpOnly`, `Secure` and `SameSite` cookie and resets the failed
   attempts. Requests that change data require a CSRF token →
   [Code Conventions](../conventions/code-conventions.md#security).
3. With every request to the host API, the backend checks that the account still exists and that its password was
   not changed after the login (`password_changed_at`). Otherwise, it ends the session and answers with
   `401 Unauthorized` and the reason, and the frontend shows a notice that the access was removed or that the
   password was changed and the host has to log in again → [Configuration](configuration.md#host-account-commands).
4. Every request to the host API extends the session on the server. The frontend tracks the activity of the host
   (e.g. typing or clicking) → WW-HOST-003. If there was activity without a request, it sends a request to
   `GET /api/host/sessions/current` at most once per minute, so that typing in a form keeps the session alive.
5. The frontend knows the timeout from the session and shows the warning two minutes before it expires. "Stay logged
   in" sends a request that extends the session.

## New Versions

```mermaid
sequenceDiagram
    participant Browser
    participant Backend
    Browser->>Backend: Any API request
    Backend-->>Browser: Response with header X-Api-Version
    alt MAJOR version differs from the API client
        Browser->>Browser: Show notice to reload
        Browser->>Browser: Store form input without secrets in the session storage
        Browser->>Backend: Reload page
        Browser->>Browser: Restore form input
    end
```

Every response of the API contains its version in the header `X-Api-Version` → [API](api.md#api-version). The
frontend compares the MAJOR version with the one of its generated API client. If they differ, the open page is no
longer compatible with the backend, and the frontend shows the notice to reload the page → General Principles (New
Versions). New versions of the website without incompatible API changes do not show the notice. The API has one
version for all endpoints, so an incompatible change of the host API also shows the notice on public pages.

Before the page is reloaded, the frontend stores the input of the open form in the session storage of the browser,
without passwords, webhooks and other secrets, and restores it after the reload as far as the fields still exist.

## Legal Texts

```mermaid
sequenceDiagram
    participant Browser
    participant Backend
    Browser->>Browser: Load Markdown file of the selected language
    Browser->>Backend: GET legal information of the hosts
    Backend-->>Browser: Legal notice and privacy information
    Browser->>Browser: Fill placeholders, sanitize and render
```

The legal texts of the developers are Markdown files of the frontend →
[Building Blocks](building-blocks.md#legal-texts). The privacy policy contains placeholders, e.g. `{{controllerName}}`,
which the frontend fills with the privacy information of the hosts from `GET /api/legal-information`. Markdown is
sanitized when it is rendered → [Code Conventions](../conventions/code-conventions.md#security).

## Background Jobs

The application runs as a single instance, so background jobs run in this instance without coordination.

| Job | Package | Interval | Purpose |
|-----|---------|----------|---------|
| Scan of pending files | `media` | Every minute | Scans and processes pending files and sends the alert for files pending too long → WW-MEDIA-006 |
| Cleanup of incomplete uploads | `media` | Daily | Deletes incomplete uploads from the temporary directory |
| Delivery of the outbox | `notification` | Every minute | Sends pending messages and their retries → WW-NOTIFY-006 |
| Summaries | `notification` | Every quarter of an hour | Creates due summaries → WW-NOTIFY-004 |
| Deletion of privacy requests | `message` | Daily | Deletes privacy requests three years after they were handled → WW-CONTACT-004 |
| Cleanup of assets | `asset` | Daily | Deletes assets that are no longer referenced → [Data Model](data-model.md) |
