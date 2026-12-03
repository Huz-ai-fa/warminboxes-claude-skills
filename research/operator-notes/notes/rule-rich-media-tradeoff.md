# Personalised video and rich media: they can work, at a cost in volume and domain life

**Note:** note:rule-rich-media-tradeoff (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** medium
**Outcomes:** campaign-copy, capacity
**Page:** https://warminboxes.com/blog/when-to-add-link-cold-email

Heavily personalised video or link campaigns can work well in our experience, but run them at very low cold volume with much higher warmup, monitor the domains closely, and expect the infrastructure to wear faster. Personalisation does not make a link safe.

We have seen heavily personalised video campaigns work. They are a different operating model from ordinary cold email, and a deliberate trade:

**more personalisation and value per prospect, in exchange for lower scale and faster infrastructure wear.**

Run them as:

- very low cold volume per inbox;
- warmup materially higher than cold volume;
- close monitoring of the sending and linked domains;
- reserve infrastructure ready (WarmInboxes prewarmed inboxes), because domains may need replacing every few months even when it is done well.

Check the video host or landing domain, the tracking and redirect chain, SURBL status (WarmInboxes' SURBL Checker: check_surbl, Tracking Domain Checker: check_tracking_domain, CNAME Checker: check_cname, SSL Checker: check_ssl), domain age, and the cold and warmup volumes. Never promise that personalisation makes a link safe; it makes the link worth its cost, which is a different thing.

## Do not

- Do not promise personalisation makes a link safe.
- Do not run rich-media campaigns without reserve infrastructure.

## Sources

- https://warminboxes.com/blog/when-to-add-link-cold-email
- https://warminboxes.com/surbl-checker
- https://warminboxes.com/tracking-domain-checker
