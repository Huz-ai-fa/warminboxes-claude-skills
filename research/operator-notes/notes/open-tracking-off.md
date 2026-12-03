# Open tracking off, everywhere

**Note:** note:open-tracking-off (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/cold-email-open-tracking

We run open tracking off across the whole fleet. The pixel is a filtering signal and open data is unreliable since Apple MPP and security scanners. Optimise on replies.

We run open tracking off across every client and every campaign, and published the result.

- The tracking pixel and its redirect domain are a fingerprint filters see; in our fleets it acts as a strong fingerprint, and Microsoft in particular is quick to junk it.
- The numbers it returns are unreliable: Apple Mail Privacy Protection and security scanners open mail that nobody read. High opens with no replies is usually machines, not people declining.
- Optimise on replies, and positive replies above all.

Open tracking is what a tracking domain is mainly for; the one good use left is click tracking, when a later link's clicks matter. If someone will not give up opens: use a custom tracking domain per campaign group (one shared tracking domain re-joins the reputations of every domain under it), and read the numbers as a rough trend. WarmInboxes' Tracking Domain Checker (check_tracking_domain) shows whether a sender is on a shared platform host.

The first email of a sequence goes out plain: no links, no tracking.

## Do not

- Do not optimise on open rate.
- Do not track opens; if someone insists, never on a shared platform tracking host.

## Sources

- https://warminboxes.com/blog/cold-email-open-tracking
- https://warminboxes.com/tracking-domain-checker
