# Each new lead batch performs worse than the last. Is it my infrastructure or my targeting?

**Note:** note:q28-new-batches-perform-worse (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** list-data, provider-specific, degraded
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Compare the new list with the previous ones first. ESP mix shifting on consistent infrastructure is the flag; same composition and falling results points at the infrastructure; the same people again and again is lead fatigue. Bring each batch in at 5, then 10, then 15 a day.

## Compare the lists first

Before blaming anything, compare the new batch with the previous ones: recipient provider mix (WarmInboxes' ESP Segmenter, segment_esp, on each), list source, ICP, company size, and how many contacts appeared in an earlier batch (WarmInboxes' Suppression Checker, check_suppression, against past sends).

## Read it

- **ESP mix shifting, infrastructure consistent:** that is the flag. A batch that is more Microsoft-hosted or more gateway-protected than the last will do worse from the same senders. Re-split it by provider and send each share from the right pool.
- **List composition the same, results falling:** then the infrastructure may be degrading. Check the senders domain by domain against their siblings.
- **The same people, again and again, and each pass replying less:** that is lead fatigue, not deliverability. A deliberate re-hit from different inboxes with new copy is a good strategy (the note on short sequences and re-hits); hitting the same people with the same message is not. Suppress repliers, opt-outs and bounces, and bring in new leads.

## What to do

Introduce each new batch at 5, then 10, then 15 cold emails per inbox a day as replies and bounces hold. A bad batch then costs a few days on a few senders, not the fleet.

## Do not

- Do not blame the infrastructure before comparing the lists.
- Do not launch a new batch across the whole fleet at once.
- Do not keep hitting the same people with the same message.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/blog/positive-reply-rate-cold-email
