# Settings

This file is the single source of all settings of the website, together with their default values and allowed
values. Other files of the specification refer to it instead of naming values themselves. Settings are values that
change the behavior of a function and have a default value, e.g. limits, periods, schedules or formats. Content (e.g.
events, questions, texts, recipients or the privacy information of the hosts) is not a setting.

**Default Values:** A setting has its default value until it is changed. A new installation starts with the default
values of all settings.

**Allowed Values:** A setting only accepts its allowed values. In the host area, another value is rejected with a
message stating the allowed values. An invalid value of the operator prevents the website from starting, and the
invalid setting is named in the log.

**Effect:** Changes of the hosts take effect as soon as they are saved.

---

### WW-SET-001: Operator Settings

The operator configures the following settings when running the website on the server. They cannot be changed in the
host area.

| Setting | Default | Allowed values | Used by |
|---------|---------|----------------|---------|
| Failed login attempts before the lock | 5 | 3 to 10 | [WW-HOST-002](host-area.md#ww-host-002-login-protection) |
| Duration of the login lock | 15 minutes | 1 to 60 minutes | [WW-HOST-002](host-area.md#ww-host-002-login-protection) |
| Session timeout without activity | 30 minutes | 5 to 480 minutes | [WW-HOST-003](host-area.md#ww-host-003-session-timeout) |
| Submissions per origin within the spam period | 5 | 1 to 50 | [WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection), [WW-CONTACT-001](contact.md#ww-contact-001-contact-page), [WW-CONTACT-004](contact.md#ww-contact-004-contact-form-for-the-hosts) |
| Spam period | 10 minutes | 1 to 60 minutes | [WW-RSVP-008](rsvp.md#ww-rsvp-008-spam-protection), [WW-CONTACT-001](contact.md#ww-contact-001-contact-page), [WW-CONTACT-004](contact.md#ww-contact-004-contact-form-for-the-hosts) |
| Maximum file size of images (assets) | 10 MB | 1 to 50 MB | [WW-LAND-005](landing-page.md#ww-land-005-images), [WW-WISH-002](wishlist.md#ww-wish-002-wish-list-items) |
| Access to GitHub | Not configured, so the contact page only shows links to GitHub | Not configured, or access to the repository of the project | [WW-CONTACT-001](contact.md#ww-contact-001-contact-page), [WW-CONTACT-002](contact.md#ww-contact-002-transmission) |

---

### WW-SET-002: Host Settings

The hosts configure the following settings in the host area. The column "Menu item" names where the setting is found
→ [WW-HOST-005](host-area.md#ww-host-005-structure).

| Menu item | Setting | Default | Allowed values | Used by |
|-----------|---------|---------|----------------|---------|
| Event | Response deadline | Not defined, so the date of the event is the response deadline | Not defined, or a date up to the date of the event | [WW-RSVP-007](rsvp.md#ww-rsvp-007-response-deadline) |
| Content | Wish list activation for a new event | Deactivated | Activated, deactivated | [WW-WISH-001](wishlist.md#ww-wish-001-wish-list) |
| Media | Maximum size of a media file | 2 GB | 1 MB to 10 GB | [WW-MEDIA-003](media.md#ww-media-003-supported-formats-and-limits) |
| Media | Allowed formats | All supported formats (JPEG, PNG, MP4, MOV) | At least one of the supported formats | [WW-MEDIA-003](media.md#ww-media-003-supported-formats-and-limits) |
| Media | Storage limit | None, so only the available storage limits the uploads | None, or 1 GB up to the available storage | [WW-MEDIA-011](media.md#ww-media-011-storage) |
| Media | Storage warning threshold | 80 % | 50 to 95 % | [WW-MEDIA-011](media.md#ww-media-011-storage) |
| Media | Alert for files pending after | 24 hours | 1 to 168 hours | [WW-MEDIA-006](media.md#ww-media-006-malware-scan-and-quarantine) |
| Notifications | Mail server | Not configured, so no e-mails are sent and the e-mail field of the RSVP form is not shown | Not configured, or server, port, user name, password and sender address | [WW-NOTIFY-001](notifications.md#ww-notify-001-notification-channels), [WW-RSVP-001](rsvp.md#ww-rsvp-001-rsvp-form) |
| Notifications | Language of the notifications | The default language of the first event | German, English | [WW-NOTIFY-001](notifications.md#ww-notify-001-notification-channels) |
| Notifications | Frequency of new and changed responses, per channel | Immediately | Off, immediately, daily, weekly, monthly | [WW-NOTIFY-003](notifications.md#ww-notify-003-events-and-frequency) |
| Notifications | Frequency of uploaded media, per channel | Daily | Off, daily, weekly, monthly | [WW-NOTIFY-003](notifications.md#ww-notify-003-events-and-frequency) |
| Notifications | Frequency of general requests to the hosts, per channel | Immediately | Off, immediately, daily, weekly, monthly | [WW-NOTIFY-003](notifications.md#ww-notify-003-events-and-frequency) |
| Notifications | Time of day of summaries | 08:00 in the time zone of the event of the summary | Every quarter of an hour from 00:00 to 23:45 | [WW-NOTIFY-004](notifications.md#ww-notify-004-summaries) |
| Notifications | Day of the week of weekly summaries | Monday | Monday to Sunday | [WW-NOTIFY-004](notifications.md#ww-notify-004-summaries) |
| Notifications | Day of the month of monthly summaries | 1 | 1 to 31 | [WW-NOTIFY-004](notifications.md#ww-notify-004-summaries) |
| Notifications | Number of retries | 3 | 0 to 5 | [WW-NOTIFY-006](notifications.md#ww-notify-006-delivery-and-failures) |
| Notifications | Interval between retries | 5 minutes | 1 to 60 minutes | [WW-NOTIFY-006](notifications.md#ww-notify-006-delivery-and-failures) |
