# The daily pace per inbox, and why volume is an inbox count

**Note:** note:sending-pace-per-inbox (WI-NOTES-2026)
**Updated:** 2026-11-15
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/blog/cold-email-sending-limits

Google Workspace inboxes send about 15 cold emails a day, Microsoft 365 about 8, and Azure 3 to 6 per inbox depending on how many inboxes share the tenant. Scale by adding inboxes and domains, never by raising the cap.

The paces the Fleet Planner sizes on:

| Platform | Cold emails per inbox per day |
|---|---|
| Google Workspace | 15 |
| Microsoft 365 | 8 |
| Azure, 50 per tenant | 3 |
| Azure, 25 per tenant | 5 |
| Azure, 15 per tenant | 6 |
| Azure prewarmed, full tenant of 100 | 2 |

Provider limits (2,000 a day on Google Workspace) are ceilings for ordinary mail, not survivable cold email numbers. Cold mail is judged on engagement and complaints, which collapse long before the ceiling.

So volume is a mailbox count: a target of 1,000 a day is about 67 Google inboxes at 15, or double that with a resting half for rotation. It is never 20 inboxes at 50. When the list is bigger than the fleet can send to at this pace, the list waits.

The daily cap is for cold email; warmup runs on top of it, at least 2 warmup emails for every cold one (1:2), and 1:3 is the best ratio we have seen. Keep a Google inbox under 50 emails a day in total, cold and warmup together: past that, Google starts refusing sends with daily-limit errors. At 15 cold a day, 1:2 puts an inbox at 45; the 1:3 ideal fits at 12 cold or fewer.

When a domain's results slip, the first move is to bring each inbox back to this pace and raise warmup's share for one to two weeks, before replacing anything.

## Do not

- Do not raise the per-inbox pace to reach a volume.
- Do not treat a provider ceiling as the pace.

## Sources

- https://warminboxes.com/blog/cold-email-sending-limits
- https://warminboxes.com/calculator
- https://warminboxes.com/blog/how-many-inboxes-per-domain-cold-email
