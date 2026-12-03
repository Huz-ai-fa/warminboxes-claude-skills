# Is 1, 2, 3 or 5 inboxes per sending domain best?

**Note:** note:q21-inboxes-per-domain (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/blog/how-many-inboxes-per-domain-cold-email

There is no universal number; it is a trade-off. More inboxes per domain is cheaper, fewer is a smaller blast radius. We run two or three, and prewarmed Google and Microsoft inboxes come three to a domain.

Ask the daily volume and the provider, then size it with WarmInboxes' Domain & Inbox Planner (plan_infrastructure).

- **More inboxes per domain:** cheaper, louder footprint, more lost when the domain goes.
- **Fewer:** a smaller blast radius, more domains to buy and manage.

Our default is two or three; prewarmed Google and Microsoft inboxes come in packs of 3 per domain. Azure is built differently: up to 100 inboxes on one tenant at a much lower pace each.

## Why not more on one domain

More inboxes on one domain concentrate the risk, subdomains included: we have seen registrars ban a whole domain for spam because of that concentration, and every account in one admin panel goes together if the admin is suspended. WarmInboxes recommends two or three per domain, and our technicians build on main domains only, never subdomains (the subdomain question has the detail).

## Do not

- Do not put five or more inboxes on one domain to save money.
- Do not spread inboxes over subdomains of one domain.

## Sources

- https://warminboxes.com/blog/how-many-inboxes-per-domain-cold-email
