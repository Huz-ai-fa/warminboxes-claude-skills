# My cold emails got great replies for the first 5 days, then stopped. What happened?

**Note:** note:q01-replies-stopped-after-five-days (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** healthy, fixable, degraded, campaign-copy, list-data
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Rule out authentication, reputation, tracking and bounces first, and ask for the before-and-after numbers. If bounces spiked, classify them. If only replies fell on healthy infrastructure, the copy being recognised is the most common cause we see: test new copy at 5 a day and ramp.

## Check, in order

1. SPF, DKIM, DMARC and MX on every sending domain.
2. Domain reputation and blocklists.
3. The tracking domain, if tracking is on.
4. Bounce rate before and after the drop: ask for both.
5. Every inbox and domain, or one campaign?
6. Gmail recipients, Microsoft, or both?
7. Did the copy, links, offer, list source, volume or sequencer settings change?

## What to do

- Broken authentication or tracking: fix that first.
- Bounces exploded: classify them; a sender-side spike means a full rest, not a slower send.
- One domain or inbox degraded while its siblings on the same campaign are fine: rest or recreate that one.
- Every sender dropped at once: suspect the campaign, list or copy before the fleet.
- Infrastructure healthy, the same static copy sent heavily: in our experience the most common cause is the copy being recognised (fingerprinting). Test substantially different wording (heavy spintax) at 5 cold a day with warmup raised, then ramp 5, then 10, then 15 as replies hold. See the recovery protocol note.

Do not sell replacement inboxes as the first answer.

## Do not

- Do not sell replacement inboxes as the first answer.
- Do not raise volume to make up for fewer replies.
- Do not announce fingerprinting before authentication, reputation, tracking and bounces have been checked.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/blog/spintax-vs-ai-copy-cold-email
