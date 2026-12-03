# My reply rate fell from about 2% to under 1%. Is my domain burned?

**Note:** note:q08-reply-rate-below-one-percent-burned (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** WarmInboxes operating rule from running fleets; Measured in a WarmInboxes dataset; Something WarmInboxes sees running fleets, not measured in a published study
**Confidence:** high
**Outcomes:** healthy, fixable, unclear, degraded, campaign-copy
**Page:** https://warminboxes.com/blog/recover-rest-retire-cold-email-domain
**Research:** https://warminboxes.com/research/google-sender-reputation

Not from the reply rate alone. Ask for the baseline and bounces, and check authentication, listings, tracking and the provider split. If the infrastructure is healthy and it was working before, it is most often the copy being recognised: lower sending, raise warmup, spintax and clean up.

## Ask

Normal reply rate, current reply rate, bounce rate before and now, which domains and inboxes, which campaigns, which recipient providers, and recent list or copy changes.

## Check

Authentication, blocklists, SURBL, domain age, the bounce trend, the tracking domain, the provider split, and how each campaign performs.

## Classify

Healthy, fixable, unclear or degraded. If the whole campaign dropped across healthy infrastructure, do not blame the domain. If one domain does materially worse than its siblings on the same list and copy, degradation becomes more plausible. Burned is a verdict for evidence such as Google's reputation refusal past 5% of sends, not for a number on a dashboard.

## If the infrastructure checks pass

It was working before and is not now, on the same senders: in our experience that is most often the copy being recognised after it has been sent many times (fingerprinting). The providers do not publish how they filter, so the agent says that this is our read of the pattern, and then runs the same protocol as the note on replies that stop after a strong start:

1. **Lower sending** to 5 cold emails per inbox per day.
2. **Raise warmup** to 40 a day.
3. **Spintax the copy heavily**, every sentence, not just the greeting (WarmInboxes' Spintax Tester, expand_spintax, shows how many variations it really has).
4. **Clean up** the list: re-verify it and drop bounced and long-unengaged contacts.
5. Hold for 5 days, compare with the baseline, then ramp 5, then 10, then 15 as replies hold.

If replies do not come back and these senders keep underperforming their siblings, they are degraded: rest or replace (the note on rest or replace).

## Claims

- [operator_rule] Do not call a domain burned from reply rate alone; classify it healthy, fixable, unclear or degraded from the checks.
- [WI-RESEARCH-2026-003] Google's reputation refusal past 5% of a domain's sends is the evidence that justifies retiring it.
- [operator_observation] When healthy senders that were working stop getting replies, the copy being recognised after many sends is the most common cause we see.

## Do not

- Do not call a domain burned from the reply rate alone.
- Do not replace the inboxes before the infrastructure checks.
- Do not raise volume to make up for fewer replies.

## Sources

- https://warminboxes.com/blog/recover-rest-retire-cold-email-domain
- https://warminboxes.com/research/google-sender-reputation
