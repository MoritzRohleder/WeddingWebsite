# Contact

The contact page allows users to report problems with the website and security issues to the developers of the
website. It is a service of the developers and not related to the hosts or the event.

---

### WW-CONTACT-001: Contact Page

*Dependencies: [WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection)*

**Purpose:** The contact page states clearly that it is a service of the developers of the website and not related
to the hosts. Questions about the event are referred to the hosts and the FAQ.

**Access:** The contact page is not part of the navigation. It is linked from the privacy policy and the legal
notice.

**Form:**

| Field | Required | Description |
|-------|----------|-------------|
| Category | Yes | Problem with the website, security issue or other |
| Message | Yes | The description of the request |
| E-mail address | No | An e-mail address for questions of the developers. The form points out that providing it is recommended, as the developers cannot answer otherwise. |

**Spam Protection:** The form is protected against automated submissions in the same way as the RSVP form →
[WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection).

**Availability:** If the website is not able to transmit messages to the developers, e.g. because the access to
GitHub is not configured by the operator, the contact page shows a notice that the contact form is not available and
refers to the repository of the project.

---

### WW-CONTACT-002: Transmission

*Dependencies: [WW-CONTACT-001](#ww-contact-001-contact-page)*

Messages are transmitted directly to the repository of the project on GitHub and are not stored by the website.

| Category | Target | Visibility |
|----------|--------|------------|
| Security issue | A private vulnerability report | Only the maintainers of the project |
| Problem with the website, other | A discussion | Public |

**Public Discussions:** Before a message of a public category is sent, the form informs the user that the message and
the e-mail address will be publicly visible in the repository of the project. The user has to confirm this before
sending. After the request has been concluded, the developers remove the e-mail address from the discussion
manually.

**Failures:** If the transmission fails, it is retried. If it still fails, the user sees a notice that the message
could not be sent and should be sent again later. The entered message remains in the form.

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
