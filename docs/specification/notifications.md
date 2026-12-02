# Notifications

The website notifies the couple about events, e.g. new responses or uploaded media, via e-mail and Discord. The
administrator configures the channels, the recipients and how often notifications are sent.

---

### WW-NOTIFY-001: Notification Channels

The website supports two notification channels:

| Channel | Recipients |
|---------|------------|
| E-mail | A list of e-mail addresses |
| Discord | A list of Discord webhooks |

**Activation:** A channel is used if its list contains at least one entry. An empty list means that the channel is
not used.

**Configuration:** The administrator maintains in the administration area:

- the recipient e-mail addresses and the Discord webhooks,
- the access data of the mail server used for sending e-mails (server, port, user name, password) and the sender
  address,
- the events and frequencies per channel → [WW-NOTIFY-003](#ww-notify-003-events-and-frequency),
- the language of all notifications.

**Secrets:** Passwords and webhooks are stored encrypted and are never shown in full again after they have been
saved.

**Test Message:** For each channel, the administrator can send a test message to check the configuration. The result
of the test is shown immediately.

---

### WW-NOTIFY-002: Notification Content

Notifications never contain personal data of users or guests, as they are delivered via third parties (mail
providers and Discord). A notification contains:

- the kind of event,
- the relevant numbers (e.g. number of new responses),
- a link to the corresponding page of the administration area, where the details can be viewed after login.

Notifications are written in the language configured by the administrator →
[WW-NOTIFY-001](#ww-notify-001-notification-channels).

> **Example:** "New response: 2 guests attending, 1 guest not attending. Details: <link to the response in the
> administration area>"

---

### WW-NOTIFY-003: Events and Frequency

*Dependencies: [WW-NOTIFY-004](#ww-notify-004-summaries), [WW-NOTIFY-005](#ww-notify-005-malware-channel)*

For each channel, the administrator defines how often the following events are notified:

| Event | Available frequencies |
|-------|-----------------------|
| New and changed responses → [WW-RSVP-005](rsvp.md#ww-rsvp-005-submitting-a-response), [WW-RSVP-006](rsvp.md#ww-rsvp-006-editing-a-response) | Off, immediately, daily, weekly, monthly |
| Uploaded media → WW-MEDIA | Off, daily, weekly, monthly |

- **Immediately:** A notification is sent for every single event.
- **Daily, weekly, monthly:** A summary of all events of the period is sent →
  [WW-NOTIFY-004](#ww-notify-004-summaries).

Malware findings are not part of these settings and are always notified via the malware channel →
[WW-NOTIFY-005](#ww-notify-005-malware-channel).

> **Example:** Discord receives a notification immediately for every new or changed response, while the e-mail
> recipients receive a weekly summary of responses and uploads.

---

### WW-NOTIFY-004: Summaries

**Schedule:** The administrator defines when summaries are sent: the time of day for daily summaries, additionally
the day of the week for weekly summaries and the day of the month for monthly summaries. If the day of the month
does not exist in a month, the summary is sent on the last day of that month.

**Content of a Response Summary:**

- the number of new and of changed responses within the period,
- the current number of attending guests and of guests not attending,
- a link to the responses in the administration area.

**Content of an Upload Summary:**

- the number of uploaded files within the period, and how many of them were moved to the quarantine,
- a link to the media in the administration area.

**Empty Summaries:** If no event occurred within the period, a summary is sent anyway, stating that nothing new has
happened, so that it is clear that the notifications are working.

---

### WW-NOTIFY-005: Malware Channel

*Dependencies: [WW-NOTIFY-001](#ww-notify-001-notification-channels), WW-MEDIA*

Malware findings are notified via a separate malware channel, independent of the other recipients and settings.

**Recipients:** The malware channel consists of a list of e-mail addresses and a list of Discord webhooks. Together,
the lists must contain at least one entry, before the upload link for guests can be generated or activated →
WW-MEDIA.

**Notification:** A malware finding is always notified immediately to all recipients of the malware channel. It
cannot be turned off. The notification contains a link to the quarantine in the administration area and no personal
data → [WW-NOTIFY-002](#ww-notify-002-notification-content).

**Removing Recipients:** The last recipient of the malware channel cannot be removed while an upload link is active.
The attempt fails with an error message, which offers to deactivate the upload link directly.

---

### WW-NOTIFY-006: Delivery and Failures

*Dependencies: [WW-NOTIFY-001](#ww-notify-001-notification-channels)*

**Delivery:** Notifications are sent in the background, so users never wait for them. An event is always stored
before notifications about it are sent.

**Retries:** If sending a notification fails, it is retried. The administrator defines the number of retries
(0 to 5) and the interval between them.

**Failed Notifications:** A notification that has failed after the last retry is listed in the administration area
with the affected channel, the recipient and the reason. The administrator can send it again or acknowledge it. It
is removed from the list when it has been acknowledged or sent successfully.

> **Example:** With 0 retries, a notification is listed as failed in the administration area after the first failed
> attempt.
