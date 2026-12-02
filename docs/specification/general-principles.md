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
| Operator | Runs the website on a server and configures it outside of the administration area. |

**No Guest Accounts:** Guests never need an account or a personal code. Functions that would require identifying a
guest (e.g. reserving a wish list item) are not offered. Access to a specific response is only possible via its
edit link.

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

- A submitted or edited response is stored before anyone is notified about it.
- A response always covers at least one person, and every person is either attending or not attending.
- Each edit link refers to exactly one response.
- The response deadline is never after the wedding date.
- An inactive question is never shown as an editable question in the RSVP form.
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
> **Branch A — Response deadline has passed:** A.1. A notice is shown instead of the form → WW-RSVP-006
>
> **Branch B — Response deadline has not passed:** B.1. The form is shown → WW-RSVP-001
>
> 2. The guest enters all persons of the response and marks for each person whether they attend → WW-RSVP-001
> 3. The questions matching the attendance of the persons are shown and answered → WW-RSVP-002
> 4. The guest optionally enters an e-mail address and submits the form.
>
> **Branch C — Submission identified as spam:** C.1. The submission is rejected → WW-RSVP-007
>
> **Branch D — Validation fails:** D.1. Invalid fields are marked and the guest can correct them → WW-RSVP-004
>
> **Branch E — Validation succeeds:** E.1. The response is stored and assigned an edit link → WW-RSVP-004
> E.2. The guest sees a confirmation → WW-RSVP-004 E.3. The couple is notified → WW-NOTIFY
>
> **Branch E.3.a — E-mail address provided:** The guest receives a confirmation e-mail with the edit link →
> WW-RSVP-004
>
> **Branch E.3.b — No e-mail address provided:** No e-mail is sent. The edit link can be retrieved by the
> administrator → WW-RSVP-009

### RSVP Edit Flow

Illustrates the editing of a response via its edit link.

> **Reference Flow: RSVP Edit Flow**
>
> 1. A guest opens the edit link of a response, received by e-mail or from the administrator → WW-RSVP-004,
>    WW-RSVP-009
>
> **Branch A — Response deadline has passed:** A.1. The response is shown read-only with a notice to contact the
> couple → WW-RSVP-005
>
> **Branch B — Response deadline has not passed:** B.1. The response is shown in the form with the currently active
> questions. Answers to deactivated questions are shown read-only → WW-RSVP-005
>
> 2. The guest changes persons, attendance, answers or the e-mail address and submits the form → WW-RSVP-005
>
> **Branch C — Validation fails:** C.1. Invalid fields are marked and the guest can correct them → WW-RSVP-004
>
> **Branch D — Validation succeeds:** D.1. The changes are stored → WW-RSVP-005 D.2. The couple is notified about
> the change → WW-NOTIFY
>
> **Branch D.2.a — E-mail address present:** The guest receives a new confirmation e-mail → WW-RSVP-005

---

## Open Points

### Spec To Dos

| Topic | Status |
|-------|--------|
| Invitations: How invitations are sent may affect how responses are structured (WW-RSVP-001) | To be defined |
| Shared UI texts that appear in several places (e.g. error messages) | To be defined |

### External To Dos

| Topic | Status |
|-------|--------|
| – | – |
