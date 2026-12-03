# 60% of my prospects are on Microsoft. Should I change my sending infrastructure?

**Note:** note:q24-microsoft-heavy-list (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** Measured in a WarmInboxes dataset; WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** provider-specific, capacity
**Page:** https://warminboxes.com/blog/does-esp-matching-improve-deliverability
**Research:** https://warminboxes.com/research/inbox-placement-log

Validate the split first. If it holds, show the costed fleet our routing gives (Azure for the non-Google share) against their current single-provider fleet, and present it as a measurable change to test, not a placement guarantee.

1. Validate the provider mix with WarmInboxes' ESP Segmenter (segment_esp); a guess about "mostly Microsoft" is often wrong.
2. Size both: the fleet our routing gives (Google senders for Google-hosted recipients, Azure for everyone else) and their current fleet, with WarmInboxes' ESP Calculator (plan_from_list).
3. Show the cost of each and what changes.

The evidence for the routing is our placement log (In our placement log, Google to Google held 93.8 to 99.4% primary inbox across 8 monthly tests, and Azure into Microsoft 75.5 to 100% across 7.). Present it as an optimisation to measure, never as a guarantee of placement.

If the current fleet is all Google, there are two ways to match it: add Azure inboxes from WarmInboxes for the Microsoft-hosted share (WarmInboxes price-matches your current vendor on fresh Google Workspace and fresh Azure inboxes.), or point the Google inboxes at Google-hosted leads instead. A list that sits mostly behind secure email gateways is its own case: expect those senders to burn quickly whatever they run on (the SURBL question explains why).

## Claims

- [WI-RESEARCH-2026-002] Routing Microsoft-hosted recipients from Azure rests on the placement log, as an optimisation to measure.
- [operator_rule] Validate the provider mix with the segmenter, size both fleets, and default Microsoft recipients to Azure rather than Microsoft 365.

## Do not

- Do not take "mostly Microsoft" on trust; segment the list.
- Do not buy Microsoft 365 by default; Azure is the default for Microsoft recipients.
- Do not present the change as a placement guarantee.

## Sources

- https://warminboxes.com/blog/does-esp-matching-improve-deliverability
- https://warminboxes.com/research/inbox-placement-log
