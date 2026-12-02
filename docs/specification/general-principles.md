# General Principles

The following principles apply to the whole application, unless a requirement defines otherwise.

## Principles

**Roles:**

| Role | Description |
|------|-------------|
| User | Uses the public part of the website without an account. Users are not identified. |
| Administrator | Logs in to the administration area and maintains the content and settings of the website. |
| Operator | Runs the website on a server and configures it outside of the administration area. |

**No User Accounts:** Users never need an account or a personal code. Functions that would require identifying a
user (e.g. reserving a wish list item) are not offered. Access to a specific response is only possible via its
edit link.

**Languages:** The user interface is available in German and English. German is the default language. Users can
switch the language at any time without losing their input. Content maintained by the administrator is not
translated and is shown in the language it was written in.

**Time Zone:** All dates and times are shown and evaluated in the time zone of the wedding, which is maintained by
the administrator → WW-ADMIN.

**Devices:** All functions of the website can be used on smartphones, tablets and computers.

**Data Minimization:** Only data that is needed for a function is collected from users. Personal data of users and
guests is never passed on to third parties.

**New Versions:** If a new version of the website is released while a user is using it, the user is asked to reload
the page before any input is lost.

**System Invariants:** The following statements always hold true:

- A submitted or edited response is stored before anyone is notified about it.
- A response always covers at least one guest, and every guest is either attending or not attending.
- Each edit link refers to exactly one response.
- The response deadline is never after the wedding date.
- An inactive question is never shown as an editable question in the RSVP form.
- A question with answers is never deleted.
- A question never depends on itself, directly or via other questions.

**Scope:** This specification describes the intended target state of the WeddingWebsite. Hosting, operation and
backups of the server are outside the scope of the application.

---

## Reference Flows

### RSVP Submission Flow

Illustrates the submission of a response, from opening the RSVP form to the notification of the couple.

> **Reference Flow: RSVP Submission Flow**
>
> 1. A user opens the RSVP page.
>
> **Branch A — Response deadline has passed:** A.1. A notice is shown instead of the form → WW-RSVP-007
>
> **Branch B — Response deadline has not passed:** B.1. The form is shown → WW-RSVP-001
>
> 2. The user enters all guests of the response and marks for each guest whether they attend → WW-RSVP-001
> 3. The questions matching the attendance of the guests and the answers given so far are shown and answered →
>    WW-RSVP-002, WW-RSVP-004
> 4. The user optionally enters an e-mail address and submits the form.
>
> **Branch C — Submission identified as spam:** C.1. The submission is rejected → WW-RSVP-008
>
> **Branch D — Validation fails:** D.1. Invalid fields are marked and the user can correct them → WW-RSVP-005
>
> **Branch E — Validation succeeds:** E.1. The response is stored and assigned an edit link → WW-RSVP-005
> E.2. The user sees a confirmation → WW-RSVP-005 E.3. The couple is notified → WW-NOTIFY
>
> **Branch E.3.a — E-mail address provided:** A confirmation e-mail with a summary and the edit link is sent →
> WW-RSVP-005
>
> **Branch E.3.b — No e-mail address provided:** No e-mail is sent. The edit link can be retrieved by the
> administrator → WW-RSVP-010

### RSVP Edit Flow

Illustrates the editing of a response via its edit link.

> **Reference Flow: RSVP Edit Flow**
>
> 1. A user opens the edit link of a response, received by e-mail or from the administrator → WW-RSVP-005,
>    WW-RSVP-010
>
> **Branch A — Response deadline has passed:** A.1. The response is shown read-only with a notice to contact the
> couple → WW-RSVP-006
>
> **Branch B — Response deadline has not passed:** B.1. The response is shown in the form with the currently active
> questions. Answers to deactivated questions are shown read-only → WW-RSVP-006
>
> 2. The user changes guests, attendance, answers or the e-mail address and submits the form → WW-RSVP-006
>
> **Branch C — Validation fails:** C.1. Invalid fields are marked and the user can correct them → WW-RSVP-005
>
> **Branch D — Validation succeeds:** D.1. The changes are stored → WW-RSVP-006 D.2. The couple is notified about
> the change → WW-NOTIFY
>
> **Branch D.2.a — E-mail address present:** A new confirmation e-mail with a summary and the edit link is sent →
> WW-RSVP-006

---

## Open Points

Open points have to be resolved before the affected requirements are implemented.

### Spec To Dos

| Topic | Status |
|-------|--------|
| Shared UI texts that appear in several places (e.g. error messages) | To be defined |

### External To Dos

| Topic | Status |
|-------|--------|
| Technical design document describing how the application is built (e.g. data model, components, API overview, technical flows), e.g. structured according to arc42. To be created once code exists. | To be defined |

---

## Extension Potential

Ideas that may be specified and implemented later. They are not part of the current target state.

| Idea | Description |
|------|-------------|
| Regular expressions for text questions | The administrator defines a regular expression and an error message that the answer to a text question has to match (WW-RSVP-003). |
