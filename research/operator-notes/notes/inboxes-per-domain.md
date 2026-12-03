# Inboxes per domain: two or three

**Note:** note:inboxes-per-domain (WI-NOTES-2026)
**Updated:** 2026-11-15
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/blog/how-many-inboxes-per-domain-cold-email

Run two or three inboxes per sending domain. More saves a little on domains in exchange for a louder footprint and a bigger blast radius; fewer suits high-stakes segments.

Two or three inboxes per domain is the ratio we run, and our prewarmed Google and Microsoft inboxes come in packs of 3 per domain.

- **More per domain** (five and up) saves the cost of a few domains a year, in exchange for more mail on one reputation and more lost at once when the domain goes.
- **Fewer** (one) suits high-stakes segments and lists heavy with security gateways.
- **Azure** is different by design: a fresh tenant holds 15, 25 or 50 inboxes on one domain at a lower pace per inbox (3 a day on a tenant of 50).

More inboxes on one domain concentrate the risk, subdomains included: we have seen registrars ban whole domains for spam over that concentration, and one admin panel suspended takes every account in it. Our technicians build on main domains only, never subdomains.

Capacity comes from real mailboxes, not aliases: an alias shares one mailbox's quota, login and reputation, and adds no sending capacity.

## Do not

- Do not put five or more inboxes on one domain to save on domains.
- Do not count aliases as sending capacity; they share one mailbox.
- Do not build inboxes on subdomains.

## Sources

- https://warminboxes.com/blog/how-many-inboxes-per-domain-cold-email
- https://warminboxes.com/blog/google-workspace-aliases-cold-email
