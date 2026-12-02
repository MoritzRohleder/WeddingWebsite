# General Principles

The following principles apply to the whole application, unless a requirement defines otherwise.

## Principles

**Normative and Illustrative Content:** All content in blockquotes is illustrative and serves as a reading aid. All
other content is normative.

**Roles:**

| Role | Description |
|------|-------------|
| Guest | Uses the public part of the website without an account. Guests are not identified. |
| Administrator | Logs in to the administration area and maintains the content and settings of the website. |

**No Guest Accounts:** Guests never need an account or a personal code. Functions that would require identifying a
guest (e.g. changing a submitted response or reserving a wish list item) are not offered.

**Languages:** The user interface is available in German and English. German is the default language. Guests can
switch the language at any time without losing their input. Content maintained by the administrator is not
translated and is shown in the language it was written in.

**Time Zone:** All dates and times are shown in the time zone of the wedding location (Europe/Berlin).

**Devices:** All functions of the public website can be used on smartphones, as most guests use the website on their
phones.

**Data Minimization:** Only data that is needed for a function is collected from guests. Personal data of guests is
never passed on to third parties.

**New Versions:** If a new version of the website is released while a guest is using it, the guest is asked to reload
the page before any input is lost.

**System Invariants:** The following statements always hold true:

- A submitted response is stored before anyone is notified about it.
- An inactive question is never shown in the RSVP form.
- A question with answers is never deleted.

**Scope:** This specification describes the intended target state of the WeddingWebsite. The following are
explicitly outside the scope of the application:

- Accounts for guests and the maintenance of a guest list
- Reservations of wish list items
- Translation of content maintained by the administrator
- Hosting, operation and backups of the server

---

## Reference Flows

### RSVP Submission Flow

Illustrates the submission of a response, from opening the RSVP form to the notification of the couple.

> **Reference Flow: RSVP Submission Flow**
>
> 1. A guest opens the RSVP page.
>
> **Branch A — Response deadline has passed:** A.1. A notice is shown instead of the form → WW-RSVP-005
>
> **Branch B — Response deadline has not passed or is not defined:** B.1. The form is shown with all active
> questions → WW-RSVP-001, WW-RSVP-002
>
> 2. The guest fills in the form. Questions only relevant for attending guests are shown or hidden depending on the
>    attendance → WW-RSVP-001
> 3. The guest submits the form.
>
> **Branch C — Submission identified as spam:** C.1. The submission is rejected → WW-RSVP-006
>
> **Branch D — Validation fails:** D.1. Invalid fields are marked and the guest can correct them → WW-RSVP-004
>
> **Branch E — Validation succeeds:** E.1. The response is stored → WW-RSVP-004 E.2. The guest sees a
> confirmation → WW-RSVP-004 E.3. The couple is notified → WW-NOTIFY

---

## Open Points

### Spec To Dos

| Topic | Status |
|-------|--------|
| Answers per person: Should questions such as the choice of menu be answered once per response or once per attending person? | To be defined |
| E-mail address in the RSVP form: Is it only used for questions of the couple, or does the guest additionally receive a confirmation e-mail? | To be defined |
| Maximum number of attending persons per response | To be defined |
| Limits of the spam protection (number of submissions and period of time) | To be defined |
| Deleting responses by the administrator (WW-RSVP-008) | To be confirmed |
| Shared UI texts that appear in several places (e.g. error messages) | To be defined |

### External To Dos

| Topic | Status |
|-------|--------|
| – | – |
