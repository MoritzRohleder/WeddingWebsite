# RSVP

Guests respond to the invitation with the RSVP form. The administrator defines additional questions and reviews the
responses in the administration area.

---

### WW-RSVP-001: RSVP Form

The RSVP form is part of the public website and can be used by every guest without login.

**Fields:** The form always contains the following fields:

| Field | Required | Description |
|-------|----------|-------------|
| Names | Yes | The names of all persons the response covers, as free text |
| Attendance | Yes | Whether the invitation is accepted or declined |
| Attending Persons | If the invitation is accepted | The number of persons attending, at least 1 |
| E-mail address | No | An e-mail address for questions of the couple |

**Additional Questions:** Below the fields, the form shows all active questions in the order defined by the
administrator → [WW-RSVP-002](#ww-rsvp-002-configurable-questions).

**Attendance:** Questions that are only relevant for attending guests are hidden as long as the invitation is
declined. The field Attending Persons is hidden as well.

> **Example:** A guest selects "decline". The question "Which menu do you choose?" is marked as only relevant for
> attending guests and is therefore hidden. The free text question "Do you want to tell us anything?" stays visible.

---

### WW-RSVP-002: Configurable Questions

*Dependencies: [WW-RSVP-003](#ww-rsvp-003-question-types)*

The administrator defines additional questions for the RSVP form. A question has the following properties:

| Property | Description |
|----------|-------------|
| Text | The question as shown in the form |
| Question Type | The kind of answer → [WW-RSVP-003](#ww-rsvp-003-question-types) |
| Options | The predefined answers in a defined order, only for the types single choice and multiple choice |
| Required | Whether the question has to be answered |
| Only if attending | Whether the question is only shown if the invitation is accepted |
| Order | The position of the question in the form |
| Active | Whether the question is shown in the form |

**Required Questions:** A required question that is only shown if the invitation is accepted is only required if the
invitation is accepted.

---

### WW-RSVP-003: Question Types

| Question Type | Answer |
|---------------|--------|
| Text | Free text |
| Yes/No | Yes or no |
| Single Choice | Exactly one of the options |
| Multiple Choice | Any number of the options. If the question is required, at least one option |
| Number | A whole number of at least 0 |

---

### WW-RSVP-004: Submitting a Response

*Dependencies: [WW-RSVP-001](#ww-rsvp-001-rsvp-form), [WW-RSVP-005](#ww-rsvp-005-response-deadline),
[WW-RSVP-006](#ww-rsvp-006-spam-protection)*

**Validation:** A response can only be submitted if all required fields and required questions are answered and all
answers match their question type. Invalid fields are marked in the form with a message describing the problem.

**Storage:** Every submitted response is stored before the couple is notified. A response is never lost because a
notification fails.

**Confirmation:** After the response has been stored, the guest sees a confirmation that the response was received.

**Notification:** The couple is notified about every new response → WW-NOTIFY.

**No Changes:** A submitted response cannot be changed or withdrawn by the guest. To change a response, the guest
submits a new response or contacts the couple.

**Question Texts:** A response keeps the text of each question as it was shown when the response was submitted, so
that later changes of a question do not change the meaning of existing answers.

---

### WW-RSVP-005: Response Deadline

The administrator can define a response deadline.

- Until the deadline has passed, responses can be submitted.
- After the deadline has passed, the RSVP form is no longer shown. Instead, guests see a notice that the deadline has
  passed and that changes can only be made by contacting the couple.
- If no deadline is defined, responses can be submitted at any time.
- The deadline is shown in the RSVP form.

---

### WW-RSVP-006: Spam Protection

As the RSVP form is public, it is protected against automated submissions:

- The form contains a field that is invisible to guests. A submission that fills this field is rejected without
  notice to the sender.
- The number of submissions from the same origin within a period of time is limited. Submissions beyond the limit
  are rejected with a notice to try again later.

---

### WW-RSVP-007: Managing Questions

*Dependencies: [WW-RSVP-002](#ww-rsvp-002-configurable-questions)*

The administrator can create, change, reorder, activate and deactivate questions in the administration area.

**Deletion:** A question without answers can be deleted. A question with answers cannot be deleted, it can only be
deactivated, so that existing answers remain readable.

**Changes:** Changes of a question only affect responses submitted afterwards →
[WW-RSVP-004](#ww-rsvp-004-submitting-a-response) (Question Texts).

---

### WW-RSVP-008: Reviewing Responses

*Dependencies: [WW-RSVP-004](#ww-rsvp-004-submitting-a-response)*

The administrator can review all responses in the administration area.

**Overview:** All responses are listed with their submission date, names, attendance and number of attending
persons. Each response can be opened to see all answers.

**Statistics:** The administration area shows:

- the number of responses accepting and declining the invitation,
- the total number of attending persons,
- for each question of the types single choice, multiple choice and yes/no, how often each answer was given by
  responses accepting the invitation.

**Export:** All responses with all answers can be exported as a CSV file.

**Deletion:** The administrator can delete a response, e.g. if a guest submitted a response twice.

> **Example:** Two responses accept the invitation with 2 and 3 attending persons, one response declines. The
> statistics show 2 acceptances, 1 decline and 5 attending persons.
