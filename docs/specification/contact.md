# Contact

Users can contact the developers of the website via the contact page, e.g. to report problems, accessibility
barriers or security issues, and the hosts via the contact form for the hosts, e.g. for questions or requests
regarding their personal data. Both are reached via the contact overview →
[WW-PAGE-004](page-structure.md#ww-page-004-contact-overview).

---

### WW-CONTACT-001: Contact Page

*Dependencies: [WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection)*

**Purpose:** The contact page states clearly that it is a service of the developers of the website and not related
to the hosts. Questions about the event are referred to the hosts and the FAQ.

**Access:** The contact page is opened via the contact overview →
[WW-PAGE-004](page-structure.md#ww-page-004-contact-overview).

**Form:**

| Field | Required | Description |
|-------|----------|-------------|
| Category | Yes | Problem with the website, accessibility barrier, security issue or other |
| Message | Yes | The description of the request |
| E-mail address | No | An e-mail address for questions of the developers. The form points out that providing it is recommended, as the developers cannot answer otherwise. |

**Spam Protection:** The form is protected against automated submissions in the same way as the RSVP form →
[WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection).

**Availability:** The form is only shown if the operator has configured the access to GitHub →
[WW-CONTACT-002](#ww-contact-002-transmission). Otherwise, the contact page shows the purpose and links to GitHub
instead of the form: to the discussions for problems with the website and other requests, and to the private
vulnerability reporting for security issues. Using these links requires a GitHub account.

---

### WW-CONTACT-002: Transmission

*Dependencies: [WW-CONTACT-001](#ww-contact-001-contact-page)*

Messages are transmitted directly to the repository of the project on GitHub and are not stored by the website.

| Category | Target | Visibility |
|----------|--------|------------|
| Security issue | A private vulnerability report | Only the maintainers of the project |
| Problem with the website | A discussion in the category "Problem with the website" | Public |
| Accessibility barrier | A discussion in the category "Accessibility barrier" | Public |
| Other | A discussion in the category "Other" | Public |

**Discussion Categories:** The discussions of the repository have one category for each public category of the form.
Further categories (e.g. for announcements, ideas or questions) are only used on GitHub directly.

**Public Discussions:** Before a message of a public category is sent, the form informs the user that the message and
the e-mail address will be publicly visible in the repository of the project. The user has to confirm this before
sending. After the request has been concluded, the developers remove the e-mail address from the discussion
manually.

**Access:** The operator configures the access to GitHub → [WW-SET-001](settings.md#ww-set-001-operator-settings). The
access only allows creating discussions and private vulnerability reports in the repository of the project.

**Failures:** If the transmission fails, the user sees a notice that the message could not be sent, with the
recommendation to try again later or to use GitHub directly, and a link to the discussions or the private
vulnerability reporting, depending on the selected category.

---

### WW-CONTACT-003: security.txt

The website provides a `security.txt` file according to [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116) at
`/.well-known/security.txt`, so that security researchers find the contact for reporting vulnerabilities.

| Field | Content |
|-------|---------|
| Contact | The private vulnerability reporting of the repository. The contact page cannot be listed, as its address depends on the installation of the website |
| Expires | The date after which the information is considered outdated |
| Policy | The security policy of the project |
| Preferred-Languages | German and English |

The file is maintained in the repository and delivered unchanged by every installation of the website. The expiry
date is updated with every release.

---

### WW-CONTACT-004: Contact Form for the Hosts

*Dependencies: [WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection),
[WW-NOTIFY-003](notifications.md#ww-notify-003-events-and-frequency),
[WW-NOTIFY-005](notifications.md#ww-notify-005-alert-channel)*

Users can send messages to the hosts, e.g. general questions, changes of a response after the response deadline or
requests regarding their personal data. The form is opened via the contact overview →
[WW-PAGE-004](page-structure.md#ww-page-004-contact-overview).

**Form:**

| Field | Required | Description |
|-------|----------|-------------|
| Type | Yes | General request, or a privacy request for the access to, the correction or the deletion of personal data |
| Name | For privacy requests | The name of the sender |
| E-mail address | For privacy requests | The address to which the hosts send their answer. For general requests, the form points out that the hosts cannot answer without it |
| Message | Yes for general requests, otherwise no | The request, e.g. which data a privacy request refers to |

The form is protected against automated submissions in the same way as the RSVP form →
[WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection).

**Without Alert Channel Recipient:** As long as the alert channel has no recipient, the website does not process
personal data of users → [WW-NOTIFY-005](notifications.md#ww-notify-005-alert-channel). The form then only accepts
general requests and does not show the fields name and e-mail address. Instead, a notice states that

- the website does not process personal data in its current configuration, with a link to the privacy policy,
- therefore no privacy requests can be sent,
- users are asked not to enter personal data in the message,
- personal data entered nevertheless is provided on the user's own responsibility, without a guarantee that it can be
  viewed or deleted on request.

**Handling:** Every message is stored and shown in the host area, with general requests and privacy requests in
separate overviews. The hosts are notified without personal data:

- about privacy requests immediately via the alert channel, as they have to be answered within a legal period →
  [WW-NOTIFY-005](notifications.md#ww-notify-005-alert-channel),
- about general requests according to the notification settings →
  [WW-NOTIFY-003](notifications.md#ww-notify-003-events-and-frequency).

The hosts handle the messages manually and mark them as done afterwards, after a confirmation.

- **General requests** are deleted when they are marked as done.
- **Privacy requests** are kept as done, so that the hosts can prove how they were handled. The hosts can delete them
  manually at any time. Three years after a privacy request was marked as done, it is deleted automatically.
