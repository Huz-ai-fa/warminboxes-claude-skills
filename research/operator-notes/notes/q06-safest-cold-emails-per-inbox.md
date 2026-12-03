# What is the safest number of cold emails per inbox per day?

**Note:** note:q06-safest-cold-emails-per-inbox (WI-NOTES-2026)
**Updated:** 2026-11-15
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/blog/cold-email-sending-limits

About 15 a day on Google Workspace, 8 on Microsoft 365, and 3 to 6 per inbox on Azure depending on how many inboxes share the tenant, from the planner. Scale by adding inboxes and domains, never by pushing a few inboxes harder, and never use a provider's published ceiling as a target.

## What to ask

Google, Microsoft or Azure? Fresh or prewarmed? Mailbox and domain age? The total daily volume? Rotation or not?

## The answer

The planner's paces: 15 a day per Google Workspace inbox, 8 per Microsoft 365 inbox, 3 per inbox on an Azure tenant of 50, 5 on 25 and 6 on 15. Then size the fleet from the target volume with WarmInboxes' Domain & Inbox Planner (plan_infrastructure) rather than raising the cap. A new campaign or list still starts lower: 5, then 10, then 15.

## Do not

- Do not use a provider's published sending ceiling as a cold email target.
- Do not scale by raising the per-inbox cap; add inboxes and domains.

## Sources

- https://warminboxes.com/blog/cold-email-sending-limits
- https://warminboxes.com/calculator
