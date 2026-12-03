# My bounce rate jumped from under 1% to 4%. Should I pause everything?

**Note:** note:q11-bounce-rate-jumped (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** list-data, degraded
**Page:** https://warminboxes.com/blog/cold-email-bounce-rate-pause-rules

Classify the bounces first; often both kinds are in the mix. Hard (invalid addresses): pause the list, verify it twice, and change verification tool. Sender-side (policy or reputation blocks): rest the inboxes, improve the copy, cut follow-ups, since recipient spam complaints drive these.

## Classify first

Paste the bounces into WarmInboxes' Bounce Analyzer (analyze_bounces). Invalid recipients and policy or reputation blocks need opposite responses.

## What to do

Both kinds are often in the same spike, so act on each share.

- **Hard bounces (invalid addresses, unknown users):** pause the affected list or source. Verify it twice before it sends again, and change your verification tool: the one that passed these addresses is part of the problem (WarmInboxes' Waterfall Calculator, plan_verification_waterfall, lays out a two-step check).
- **Sender-side bounces (policy, reputation or throttling blocks):** rest those inboxes, warmup kept on, no new cold mail. These come from recipients' providers reacting to spam complaints, so improve the copy before the inboxes return, and lower the number of follow-ups: each extra follow-up to someone who did not want the first email is another chance of a spam report or block. Retest at low volume; the 5, then 10, then 15 ramp waits until the bounces are under control.

Our pause rules on hard bounces: under 2% healthy, 2 to 3% watch, 3 to 5% investigate, 5% stop.

## Do not

- Do not answer a sender-side bounce spike with a slower send; rest the senders.
- Do not replace domains for a list problem.
- Do not re-send to a list that hard-bounced until it has been verified twice.

## Sources

- https://warminboxes.com/blog/cold-email-bounce-rate-pause-rules
- https://warminboxes.com/blog/cold-email-bounce-codes
