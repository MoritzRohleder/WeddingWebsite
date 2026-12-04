# Page Structure

All pages of the public website share the same structure of header, main area and footer. Pages that are opened via
a link (e.g. the upload page) have their own addresses and a reduced header.

---

### WW-PAGE-001: Page Layout

Every page of the public website consists of:

| Area | Content |
|------|---------|
| Header | The name of the current event. At the right edge, a small language switcher and a button that opens the menu → [WW-PAGE-002](#ww-page-002-menu) |
| Main Area | The content of the page, e.g. the content blocks configured by the hosts on the landing page |
| Footer | Links to the legal notice, the privacy policy, the accessibility statement and the contact overview → [WW-PAGE-004](#ww-page-004-contact-overview) |

Header and footer are always visible on all devices.

---

### WW-PAGE-002: Menu

The menu contains the navigation of the public website. It is closed by default and opened via the menu button in the
header, on all devices.

| Entry | Shown |
|-------|-------|
| Landing page | Always |
| RSVP | Always. After the response deadline, the page shows the corresponding notice → [WW-RSVP-007](rsvp.md#ww-rsvp-007-response-deadline) |
| Wish list | If the wish list is activated and has visible items → [WW-WISH-001](wishlist.md#ww-wish-001-wish-list) |
| FAQ | If the FAQ has visible entries → [WW-FAQ-001](faq.md#ww-faq-001-faq) |

---

### WW-PAGE-003: Link Pages

*Dependencies: [WW-MEDIA-001](media.md#ww-media-001-upload-links), [WW-MEDIA-008](media.md#ww-media-008-gallery-links),
[WW-RSVP-006](rsvp.md#ww-rsvp-006-editing-a-response)*

Pages that are opened via a link are not part of the menu and have addresses separate from the pages of the menu:

| Page | Address |
|------|---------|
| Upload page | `/gallery/upload/<upload link>` |
| Gallery | `/gallery/<gallery link>` |
| Editing a response | `/rsvp/<edit link>` |

**Reduced Header:** The header of these pages only contains a name and the language switcher, but no menu button. The
name is

- on the upload page: the name of the event of the upload link and the name of the upload link,
- in the gallery: the name of the gallery link,
- when editing a response: the name of the event of the response.

The footer is shown as on all other pages.

---

### WW-PAGE-004: Contact Overview

The contact overview is linked in the footer and shows all ways to get in contact, so that users can choose the right
one:

| Contact | Purpose | Target |
|---------|---------|--------|
| Hosts | Questions about the event, changes of a response and requests regarding personal data | Contact form for the hosts → [WW-CONTACT-004](contact.md#ww-contact-004-contact-form-for-the-hosts) |
| Developers | Problems with the website, feedback, accessibility barriers and security issues | Contact page → [WW-CONTACT-001](contact.md#ww-contact-001-contact-page) |

---

### WW-PAGE-005: Error Pages

If a page does not exist or a link is invalid, an error page is shown. Invalid upload, gallery and edit links (e.g.
after their address was regenerated) show the same error page as addresses that never existed, so that it cannot be
recognized whether a link was valid once. Deactivated upload and gallery links show their own notice instead →
[WW-MEDIA-001](media.md#ww-media-001-upload-links), [WW-MEDIA-008](media.md#ww-media-008-gallery-links).

An error page always offers a way back, e.g. to the landing page. The texts of the error pages are shared UI texts →
[General Principles](general-principles.md#principles) (Shared UI Texts).
