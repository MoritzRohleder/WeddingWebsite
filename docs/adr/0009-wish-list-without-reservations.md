---
status: accepted
date: 2026-12-02
decision-makers: MoritzRohleder
---

# Wish list without reservations

## Context and Problem Statement

The website contains a wish list that gives guests inspiration for gifts. Originally, guests should be able to
reserve an item, so that it is not bought twice, while the administrator should not see the reservations. As the
website is open and guests are not identified (see [ADR-0007](0007-open-website-without-guest-accounts.md)), a
reservation cannot be assigned to a guest.

Can guests reserve items of the wish list?

## Decision Drivers

- The wish list should give guests inspiration.
- Reservations must not be visible to the administrator.
- Guests are not identified on the website.
- Misuse (e.g. reserving items for fun) should be prevented.

## Considered Options

- Reservations with personal invitation codes
- Anonymous reservations with a token stored in the browser
- Wish list for inspiration only, without reservations

## Decision Outcome

Chosen option: "Wish list for inspiration only, without reservations", because reservations cannot be assigned to
guests on an open website, and anonymous reservations are prone to misuse.

### Consequences

- Good, because the wish list is simple to implement and to use.
- Good, because no misuse of reservations is possible.
- Bad, because the same gift can be bought more than once.

### Confirmation

The wish list offers no reservation function.

## Pros and Cons of the Options

### Reservations with personal invitation codes

- Good, because reservations are assigned to a household and can be cancelled by it.
- Bad, because it requires personal invitation codes, which were rejected in
  [ADR-0007](0007-open-website-without-guest-accounts.md).

### Anonymous reservations with a token stored in the browser

- Good, because guests can reserve items without identification.
- Bad, because anyone can reserve items, e.g. by mistake or for fun.
- Bad, because a reservation can no longer be cancelled if the browser data is deleted or another device is used.

### Wish list for inspiration only, without reservations

- Good, because it is the simplest solution without misuse.
- Bad, because gifts are not coordinated between guests.

## More Information

- The decision should be revisited if guests are identified on the website in the future.
