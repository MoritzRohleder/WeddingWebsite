---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Store responses and notify via e-mail and Discord webhook

## Context and Problem Statement

Guests respond to the invitation with a form that contains configurable questions. The couple wants to be informed
about new responses quickly and needs an overview of all responses, e.g. the number of guests and the choice of menu.

How are responses processed and how is the couple notified?

## Decision Drivers

- No response may get lost.
- The administrator needs an overview and an export of all responses.
- The couple should be notified quickly about new responses.
- The effort for operation and implementation should be low.

## Considered Options

- Send responses only by e-mail
- Store responses and notify by e-mail
- Store responses and notify by e-mail and Discord webhook
- Store responses and notify by a Discord bot

## Decision Outcome

Chosen option: "Store responses and notify by e-mail and Discord webhook", because storing the responses first
ensures that no response gets lost, while the notifications inform the couple on the channels they use.

- Every response is stored in the database before any notification is sent.
- Notifications are sent asynchronously, so the guest does not have to wait for them. Failed notifications are
  marked and retried.
- E-mails are sent via SMTP of an existing mail provider. No own mail server is operated.
- Discord notifications are sent via a webhook of a Discord channel.
- Each notification channel is implemented behind a common interface and can be enabled or disabled.

### Consequences

- Good, because responses are never lost, even if a notification fails.
- Good, because the administration area can show an overview, statistics and an export of all responses.
- Good, because further notification channels can be added behind the common interface.
- Bad, because the application depends on an external mail provider.
- Bad, because the webhook URL and the SMTP credentials are secrets that have to be managed.
- Bad, because failed notifications have to be retried.

### Confirmation

Integration tests verify that a response is stored and that the notifications are sent, using a test mail server and
a test web server for the webhook.

## Pros and Cons of the Options

### Send responses only by e-mail

- Good, because it is the simplest implementation.
- Bad, because responses get lost if an e-mail is not delivered or ends up in spam.
- Bad, because there is no overview or export of all responses.

### Store responses and notify by e-mail

- Good, because no response gets lost.
- Neutral, because e-mails are not always noticed quickly.

### Store responses and notify by e-mail and Discord webhook

- Good, because no response gets lost.
- Good, because a webhook requires only an HTTP request and no bot.
- Bad, because two notification channels have to be implemented and configured.

### Store responses and notify by a Discord bot

- Good, because a bot can offer interactions, e.g. commands to query responses.
- Bad, because a bot has to be registered, operated and secured, which is not needed for notifications.

## More Information

- [Discord webhooks](https://discord.com/developers/docs/resources/webhook)
