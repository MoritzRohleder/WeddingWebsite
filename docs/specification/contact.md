# Contact

The contact page allows users to report problems with the website and security issues to the developers of the
website. It is a service of the developers and not related to the hosts or the event.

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
| Category | Yes | Problem with the website, security issue or other |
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
| Problem with the website, other | A discussion | Public |

**Public Discussions:** Before a message of a public category is sent, the form informs the user that the message and
the e-mail address will be publicly visible in the repository of the project. The user has to confirm this before
sending. After the request has been concluded, the developers remove the e-mail address from the discussion
manually.

**Access:** The operator configures the access to GitHub. The access only allows creating discussions and private
vulnerability reports in the repository of the project.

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
