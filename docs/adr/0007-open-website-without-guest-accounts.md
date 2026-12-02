---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Open website without guest accounts

## Context and Problem Statement

About 50 guests use the website to read information, respond to the invitation and upload photos and videos. Many
guests are not experienced with technology. The administrator maintains the content in a protected administration
area. A guest list is not to be maintained on the website.

How do guests access the website, and how is the administration area protected?

## Decision Drivers

- Guests should be able to use the website without any barrier.
- No guest list should have to be maintained on the website.
- As little personal data as possible should be stored.
- The administration area must be protected reliably.

## Considered Options

- Accounts for guests
- Personal invitation codes per household
- Open website, login only for the administrator

## Decision Outcome

Chosen option: "Open website, login only for the administrator", because it has no barrier for the guests and
requires no guest list.

- All public pages can be used without login.
- The administration area is not linked on the website and is protected by a login. Its URL is not considered a
  security measure.
- Uploading and viewing media is possible via separate secret links (e.g. as QR code) that the administrator can
  regenerate and deactivate.

### Consequences

- Good, because guests can use the website without registration or code.
- Good, because no guest list has to be maintained and less personal data is stored.
- Bad, because anyone who knows the URL can submit a response, so spam protection (e.g. honeypot field and rate
  limiting) is required.
- Bad, because guests cannot change a submitted response, they have to submit a new one.
- Bad, because it is not visible which guests have not responded yet.
- Bad, because wish list items cannot be reserved by a specific guest (see
  [ADR-0009](0009-wish-list-without-reservations.md)).

### Confirmation

Only the endpoints under `/api/admin` require a login. The security configuration and its tests confirm that all
administration endpoints are protected.

## Pros and Cons of the Options

### Accounts for guests

- Good, because responses and reservations can be assigned to a guest and changed later.
- Bad, because guests have to register, which is a high barrier.
- Bad, because the most personal data is stored.

### Personal invitation codes per household

- Good, because responses can be changed later and it is visible who has not responded yet.
- Good, because only invited guests can respond.
- Bad, because a guest list with households has to be maintained on the website.
- Bad, because codes have to be printed on the invitations and can be lost.

### Open website, login only for the administrator

- Good, because there is no barrier for the guests.
- Good, because no guest list is needed.
- Bad, because responses cannot be assigned to invited guests and spam has to be prevented.

## More Information

- Responses and notifications are described in [ADR-0008](0008-store-responses-and-notify-via-mail-and-webhook.md).
