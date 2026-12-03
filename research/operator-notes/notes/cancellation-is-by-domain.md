# Cancellation is by domain, never a single inbox

**Note:** note:cancellation-is-by-domain (WI-NOTES-2026)
**Updated:** 2026-11-12
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** degraded
**Page:** https://warminboxes.com/blog/one-inbox-on-domain-not-getting-replies

In the WarmInboxes app a domain is cancelled with all its inboxes. A weak inbox on a healthy domain is recreated; a failing domain is retired or moved to the other provider.

Cancellation in the WarmInboxes app is by domain: a domain is cancelled together with all of its inboxes, and a single inbox on a domain is not cancelled on its own.

One inbox underperforming while the others on its domain reply is a problem with that mailbox, not the domain: we recreate it under a different name and warm it again rather than cancel it.

Most of a domain’s inboxes underperforming is a problem with the domain or its provider: retire the domain, or move it to the other provider (Google Workspace to Microsoft, or the reverse).

The reason is that reputation is judged mostly at the domain. Cancelling the one quiet inbox on a healthy domain gives up good capacity that a recreate would have restored; cancelling inboxes on a failing domain leaves the failing domain sending from the ones kept. When someone asks to cancel a single inbox, explain this, help them check which case they are in, and point them to support for a recreate or a domain decision.

Deliverability is not guaranteed, and poor placement is not a ground for a refund: The only ground for a refund is a licence that was never activated. Deliverability, inbox placement, reply rates and account suspensions are not grounds for a refund.

## Do not

- Do not tell anyone a single inbox can be cancelled and the rest of its domain kept.
- Do not cancel a healthy domain to fix one underperforming mailbox.

## Sources

- https://warminboxes.com/blog/one-inbox-on-domain-not-getting-replies
- https://warminboxes.com/terms
