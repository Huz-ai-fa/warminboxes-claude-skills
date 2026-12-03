# Warm rotation: two batches of inboxes, swapped on a cycle set by your sequence

**Note:** note:rotation-pools (WI-NOTES-2026)
**Updated:** 2026-11-10
**Evidence:** WarmInboxes operating rule from running fleets; Something WarmInboxes sees running fleets, not measured in a published study
**Confidence:** medium
**Outcomes:** capacity
**Page:** https://warminboxes.com/warm-rotation

Split your inboxes in half, tag them Batch 1 and Batch 2, put both on the campaign, and run one at full limits while the other sends follow-ups only. Swap weekly for a short sequence, every two weeks or monthly for longer ones. In our fleets it makes inboxes and domains last up to twice as long.

The method, the simplest way we have found:

1. Take your total inboxes and divide them in half. 2. Tag one half Batch 1 and the other Batch 2 in your sequencer. 3. Add both batches to the campaign. 4. Run the active batch at full daily limits and lower the resting batch to follow-ups only, by selecting its tag in the inboxes section and changing the limits. 5. At each swap, raise one tag and lower the other. Nothing is removed from the campaign, so the resting batch's follow-ups keep going out.

**How often to swap** follows the campaign, not the calendar, so a batch rests for at least one full pass of the sequence and its follow-ups finish: up to 7 days, weekly; up to 14 days, every 2 weeks; over 14 days, monthly.

While a batch rests it keeps warming and its follow-ups keep going out; it only stops new first-touch outreach. Because both batches stay on the campaign, someone who replies weeks later still reaches a live inbox, not one that was burned and deleted.

**Lead lists rotate the same way.** Rotate lead lists the same way: a list Batch 1 worked this month is worked by Batch 2 next month, from different senders, which reaches more of the list without the repeat contact that gets reported as spam.

**Where it matters most:** saturated niches (ecommerce, SaaS, healthcare) whose recipients sit behind strict filters and report spam often. Warm rotation is the go-to strategy there.

WarmInboxes' Inbox Rotation Planner (plan_rotation) builds the plan: pass the inboxes, the daily volume and the sequence length (sequenceDays) and it returns Batch 1 and Batch 2, the swap cycle and the setup steps. Sizing with a resting half doubles the inbox count for a volume; that is the cost, and it is why the fleet still works in month six.

## Claims

- [operator_rule] Split the inboxes into two tagged batches on the same campaign and swap them on a cycle set by the sequence length: up to 7 days, weekly; up to 14 days, every 2 weeks; over 14 days, monthly.
- [operator_observation] In our fleets warm rotation makes inboxes and domains last up to twice as long, and books more meetings because late replies still reach a live inbox; the 12-month study behind it is being written up.

## Do not

- Do not run an always-on fleet with no resting batch.
- Do not send new first-touch outreach from the resting batch; it sends follow-ups only.
- Do not remove the resting batch from the campaign; lower its limits, so its follow-ups keep going.
- Do not swap faster than one pass of the sequence.
- Do not present rotation as a placement guarantee.

## Sources

- https://warminboxes.com/warm-rotation
- https://warminboxes.com/inbox-rotation-planner
- https://warminboxes.com/blog/cold-email-inbox-rotation-system
