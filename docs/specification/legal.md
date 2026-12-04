# Legal

The website provides a legal notice and a privacy policy, both consisting of a base part maintained by the developers
and an extension maintained by the hosts, as well as an accessibility statement. Users can send privacy requests to
the hosts, and they are informed about the data the website stores in their browser.

The legal information of the hosts is maintained for the whole website and not per event → see
[WW-HOST-004](host-area.md#ww-host-004-events).

---

### WW-LEGAL-001: Legal Notice

**Base Legal Notice:** The website always shows a base legal notice, which is maintained by the developers in the
repository and translated into all languages of the user interface. It names the project and refers to its repository
on GitHub as the developers of the website.

**Legal Notice of the Hosts:** The hosts can maintain an additional legal notice in the host area. It is optional and
extends the base legal notice. It is shown in the language it was written in.

---

### WW-LEGAL-002: Privacy Policy

*Dependencies: [WW-LEGAL-003](#ww-legal-003-privacy-information-of-the-hosts)*

**Base Privacy Policy:** The website always shows a base privacy policy, which is maintained by the developers in the
repository and translated into all languages of the user interface. It contains all information that can be given
without the operator and the hosts, e.g. which data is processed by which function, for which purpose, and which data
is passed on to third parties under which conditions. It states that the website does not delete data automatically
and that data is deleted by the hosts.

**Used Functions Only:** The base privacy policy only contains the sections of functions that are currently used, e.g.
the section on the wish list is omitted if the wish list is deactivated, and the section on the contact page is
omitted if the contact form is not available.

**Information of the Hosts:** The privacy policy includes the information maintained by the hosts →
[WW-LEGAL-003](#ww-legal-003-privacy-information-of-the-hosts), shown in the language it was written in.

**Privacy Requests:** The privacy policy refers to the contact overview for privacy requests →
[WW-PAGE-004](page-structure.md#ww-page-004-contact-overview).

---

### WW-LEGAL-003: Privacy Information of the Hosts

*Dependencies: [WW-RSVP-001](rsvp.md#ww-rsvp-001-rsvp-form), [WW-MEDIA-001](media.md#ww-media-001-upload-links)*

The hosts maintain the following information in the host area:

| Field | Required | Description |
|-------|----------|-------------|
| Name | Yes | The name of the person or persons responsible for the processing of personal data |
| Address | Yes | The postal address of the responsible persons |
| E-mail address | Yes | The e-mail address of the responsible persons |
| Retention | No | Information on how long data is kept, e.g. "All data is deleted six months after the event." |
| Further information | No | Additional information as free text |

**Prerequisite:** As long as not all required fields are filled, the RSVP form is not available and no upload link can
be activated → [WW-RSVP-001](rsvp.md#ww-rsvp-001-rsvp-form), [WW-MEDIA-001](media.md#ww-media-001-upload-links).

---

### WW-LEGAL-004: Privacy Requests

*Dependencies: [WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection),
[WW-NOTIFY-005](notifications.md#ww-notify-005-alert-channel)*

Users can send requests regarding their personal data to the hosts, e.g. to request access to, the correction or the
deletion of their data. The form is opened via the contact overview →
[WW-PAGE-004](page-structure.md#ww-page-004-contact-overview).

**Form:**

| Field | Required | Description |
|-------|----------|-------------|
| Type | Yes | Access, correction or deletion |
| Name | Yes | The name of the requesting person |
| E-mail address | Yes | The address to which the hosts send their answer |
| Message | No | Further details, e.g. which data the request refers to |

The form is protected against automated submissions in the same way as the RSVP form →
[WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection).

**Handling:** Every request is stored and shown in the host area. The hosts are notified immediately via the alert
channel, without personal data → [WW-NOTIFY-005](notifications.md#ww-notify-005-alert-channel). The hosts handle the
request manually and mark it as done afterwards. When a request is marked as done, it is deleted, after a
confirmation by the host.

---

### WW-LEGAL-005: Storage Notice

The website informs users about the data it stores in their browser.

**Notice:** On the first visit, a notice is shown that lists every entry stored in the browser together with its
purpose. The notice does not block the use of the website. It is closed with a button to confirm it.

**Stored Entries:** The confirmation of the notice is stored together with the selected language. The notice of the
public website lists these entries. The notice of the host area additionally lists the login of the hosts.

**No Consent Required:** As the website only stores entries that are necessary for its functions → General
Principles (No Tracking), the notice informs and does not ask for consent.

---

### WW-LEGAL-006: Accessibility Statement

The website always shows an accessibility statement, which is maintained by the developers in the repository and
translated into all languages of the user interface. It describes how the website supports accessibility, e.g. by
alternative texts for images, and refers to the contact overview for reporting barriers →
[WW-PAGE-004](page-structure.md#ww-page-004-contact-overview).
