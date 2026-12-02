# RSVP

Guests respond to the invitation with the RSVP form. A response names all persons it covers and states for each
person whether they attend. Guests who provide an e-mail address can edit their response until the response
deadline. The administrator defines additional questions and reviews the responses in the administration area.

---

### WW-RSVP-001: RSVP Form

*Dependencies: [WW-RSVP-002](#ww-rsvp-002-configurable-questions), [WW-RSVP-006](#ww-rsvp-006-response-deadline)*

The RSVP form is part of the public website and can be used by every guest without login.

**Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| Persons | Yes | All persons the response covers, at least one. For each person, the name is entered and it is marked whether the person attends. |
| E-mail address | No | If provided, the guest receives a confirmation with an edit link → [WW-RSVP-004](#ww-rsvp-004-submitting-a-response) |

There is no maximum number of persons per response.

**Additional Questions:** Below the fields, the form shows the active questions that apply to the current
attendance of the persons, in the order defined by the administrator →
[WW-RSVP-002](#ww-rsvp-002-configurable-questions). The shown questions are updated immediately when a person is
added or removed or the attendance of a person changes.

**Response Deadline:** The response deadline is shown in the form → [WW-RSVP-006](#ww-rsvp-006-response-deadline).

> **Example:** A family responds for three persons. The parents are marked as attending, the son is marked as not
> attending. The question "Which menu do you choose?" is asked per person for attending persons and is therefore shown
> for both parents, but not for the son.

---

### WW-RSVP-002: Configurable Questions

*Dependencies: [WW-RSVP-003](#ww-rsvp-003-question-types)*

The administrator defines additional questions for the RSVP form. A question has the following properties:

| Property | Description |
|----------|-------------|
| Text | The question as shown in the form |
| Question Type | The kind of answer → [WW-RSVP-003](#ww-rsvp-003-question-types) |
| Options | The predefined answers in a defined order, only for the types single choice and multiple choice |
| Scope | Whether the question is answered once per person or once per response |
| Asked for | Whether the question is asked for attending persons, for persons not attending, or for both |
| Required | Whether the question has to be answered when it is shown |
| Order | The position of the question in the form |
| Active | Whether the question is shown in the form |

**Display Rules:**

- A question with the scope **per person** is shown once for every person whose attendance matches "Asked for".
- A question with the scope **per response** is shown once if at least one person of the response matches "Asked
  for".
- A required question is only required where it is shown.

> **Example:** The question "Do you need a parking space?" has the scope per response and is asked for attending
> persons. It is shown once as soon as at least one person of the response attends.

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

*Dependencies: [WW-RSVP-001](#ww-rsvp-001-rsvp-form), [WW-RSVP-006](#ww-rsvp-006-response-deadline),
[WW-RSVP-007](#ww-rsvp-007-spam-protection)*

**Validation:** A response can only be submitted if at least one person is entered, every person has a name and an
attendance, all shown required questions are answered and all answers match their question type. Invalid fields are
marked in the form with a message describing the problem.

**Storage:** Every submitted response is stored before anyone is notified. A response is never lost because a
notification fails.

**Edit Link:** Every response is assigned an edit link that refers uniquely to this response.

**Confirmation:** After the response has been stored, the guest sees a confirmation that the response was received.
If an e-mail address was provided, the guest additionally receives a confirmation e-mail containing a summary of the
response and the edit link. The e-mail is written in the language the guest used when submitting the response.

**Notification:** The couple is notified about every new response → WW-NOTIFY.

**Question Texts:** A response keeps the text of each question as it was shown when the question was answered, so
that later changes of a question do not change the meaning of existing answers.

---

### WW-RSVP-005: Editing a Response

*Dependencies: [WW-RSVP-002](#ww-rsvp-002-configurable-questions), [WW-RSVP-004](#ww-rsvp-004-submitting-a-response),
[WW-RSVP-006](#ww-rsvp-006-response-deadline)*

A guest who knows the edit link of a response can edit it until the response deadline has passed.

**Editable:** All fields of the response can be changed: persons can be added and removed, the attendance of each
person can be changed and the answers and the e-mail address can be changed. A response cannot be deleted via the
edit link.

**Questions:** The form shows the currently active questions. Existing answers are prefilled. Answers to questions
that have been deactivated since are shown read-only and remain unchanged.

**Validation:** The same validation as for submitting a response applies →
[WW-RSVP-004](#ww-rsvp-004-submitting-a-response).

**After a Change:** The couple is notified about every change of a response → WW-NOTIFY. If the response has an
e-mail address, the guest receives a new confirmation e-mail.

**After the Deadline:** When the response deadline has passed, the edit link shows the response read-only, together
with a notice that changes can only be made by contacting the couple.

---

### WW-RSVP-006: Response Deadline

*Dependencies: WW-ADMIN*

**Deadline:** The administrator can define a response deadline as a date. If no response deadline is defined, the
wedding date is the response deadline. The wedding date is maintained by the administrator → WW-ADMIN.

**Validity:** The response deadline must not be after the wedding date. Responses can be submitted and edited until
the end of the deadline day.

**After the Deadline:** The RSVP form is no longer shown. Instead, guests see a notice that the deadline has passed
and that changes can only be made by contacting the couple.

---

### WW-RSVP-007: Spam Protection

As the RSVP form is public, it is protected against automated submissions:

- The form contains a field that is invisible to guests. A submission that fills this field is rejected without
  notice to the sender.
- The number of submissions from the same origin within a period of time is limited. Submissions beyond the limit
  are rejected with a notice to try again later. The limit and the period of time are configured by the operator of
  the website.

---

### WW-RSVP-008: Managing Questions

*Dependencies: [WW-RSVP-002](#ww-rsvp-002-configurable-questions)*

The administrator can create, change, reorder, activate and deactivate questions in the administration area.

**Deletion:** A question without answers can be deleted. A question with answers cannot be deleted, it can only be
deactivated, so that existing answers remain readable.

**Changes:** Changes of a question only affect answers given afterwards →
[WW-RSVP-004](#ww-rsvp-004-submitting-a-response) (Question Texts).

---

### WW-RSVP-009: Reviewing Responses

*Dependencies: [WW-RSVP-004](#ww-rsvp-004-submitting-a-response)*

The administrator can review all responses in the administration area.

**Overview:** All responses are listed with the date of submission, the date of the last change and their persons
with their attendance. Each response can be opened to see all answers.

**Edit Link:** The administrator can retrieve the edit link of every response, e.g. to send it to a guest who has
lost it or did not provide an e-mail address.

**Deletion:** The administrator can delete a response, e.g. if a guest submitted a response twice.

**Export:** All responses with all persons and answers can be exported as a CSV file.

---

### WW-RSVP-010: Response Statistics

*Dependencies: [WW-RSVP-002](#ww-rsvp-002-configurable-questions), [WW-RSVP-009](#ww-rsvp-009-reviewing-responses)*

The administration area shows statistics of all responses, separated into attending persons and persons not
attending:

- the number of responses,
- the number of attending persons and of persons not attending,
- for each question of the types yes/no, single choice and multiple choice, how often each answer was given,
- for each question of the type number, the sum of all answers,
- for each question of the type text, the list of all answers.

Answers to questions with the scope per person are counted per person, answers to questions with the scope per
response are counted per response.

> **Example:** Two responses with 2 and 3 attending persons and one response with 1 person not attending result in
> 5 attending persons and 1 person not attending. If all attending persons answered the per-person question "Which
> menu do you choose?", its answers add up to 5.
