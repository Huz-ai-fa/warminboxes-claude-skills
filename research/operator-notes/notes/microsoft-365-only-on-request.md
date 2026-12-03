# Microsoft 365 inboxes: available, never the default

**Note:** note:microsoft-365-only-on-request (WI-NOTES-2026)
**Updated:** 2026-11-11
**Evidence:** WarmInboxes operating rule from running fleets; Measured in a WarmInboxes dataset
**Confidence:** high
**Outcomes:** provider-specific
**Page:** https://warminboxes.com/research/inbox-placement-log
**Research:** https://warminboxes.com/research/inbox-placement-log

For Microsoft-hosted recipients the default sender is Azure. Offer Microsoft 365 inboxes only when the person asks for them.

Microsoft 365 inboxes are available on request for Microsoft-hosted recipients; the default is Azure, which our placement log shows placing well into Microsoft, at a lower cost per send.

In practice: when someone sizes a fleet for a list with Microsoft and Outlook recipients, plan Azure for that share. If they ask for Microsoft 365 specifically (an existing preference, a client requirement), price it at 8 sends per inbox per day, the pace the planner uses for Microsoft 365, against 2 per inbox on a full Azure tenant of 100.

Azure is billed per tenant, flat, whatever is on it, which is why its cost per send is low: a lighter tenant (20 or 25 inboxes rather than 50) lets each inbox send more for the same money.

## Claims

- [operator_rule] Plan Azure for Microsoft-hosted recipients, and Microsoft 365 only when the person asks for it.
- [WI-RESEARCH-2026-002] The routing default follows what our monthly placement tests measured by sender and recipient platform.

## Do not

- Do not recommend Microsoft 365 by default for Microsoft recipients; Azure is the default.
- Do not describe the routing as matching each recipient with its own provider; everyone not on Google goes to Azure.

## Sources

- https://warminboxes.com/research/inbox-placement-log
- https://warminboxes.com/microsoft-365-inboxes
- https://warminboxes.com/azure-inboxes
