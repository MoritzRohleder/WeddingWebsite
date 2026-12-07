# Wish List

The wish list gives users inspiration for gifts. Items cannot be reserved → see
[ADR-0009](../adr/0009-wish-list-without-reservations.md). The wish list belongs to the event →
[WW-HOST-004](host-area.md#ww-host-004-events).

---

### WW-WISH-001: Wish List

*Dependencies: [WW-HOST-004](host-area.md#ww-host-004-events), [WW-WISH-002](#ww-wish-002-wish-list-items)*

**Activation:** The hosts can activate or deactivate the wish list for the current event. A new event starts with an
empty wish list, which is activated or deactivated according to [WW-SET-002](settings.md#ww-set-002-host-settings).

**Page:** The wish list page shows an introduction text maintained by the hosts, followed by all visible items in the
order defined by the hosts.

**Availability:** If the wish list is deactivated or has no visible items, it is not shown in the navigation. If the
page is opened directly, a notice is shown that there is no wish list.

> **Example:** For a Christmas party, the hosts deactivate the wish list, as it is not needed.

---

### WW-WISH-002: Wish List Items

An item has the following fields:

| Field | Required | Description |
|-------|----------|-------------|
| Title | Yes | The name of the gift |
| Description | No | Formatted text, e.g. to explain a wish |
| Image | No | An image with a required alternative text. Images are assets → [WW-LAND-005](landing-page.md#ww-land-005-images) |
| Link | No | A link to a page where the gift can be found, e.g. an online shop |
| Price | No | A price hint as free text, e.g. "about 50 €" |

**Links:** Links are opened as described in the [general principles](general-principles.md#principles) (External
Links).

> **Example:** An item with the title "Honeymoon" and the description "We are saving for our honeymoon and are happy
> about any support." informs users about a monetary gift without any additional function.

---

### WW-WISH-003: Managing the Wish List

*Dependencies: [WW-WISH-001](#ww-wish-001-wish-list), [WW-WISH-002](#ww-wish-002-wish-list-items)*

The hosts manage the wish list of the current event in the host area: they activate or deactivate it, maintain the
introduction text, and create, change, reorder, show, hide and delete items. Hidden items are not shown to users.

Changes are not visible to users until the hosts save them. The wish lists of past events can be viewed in the host
area, but not changed.
