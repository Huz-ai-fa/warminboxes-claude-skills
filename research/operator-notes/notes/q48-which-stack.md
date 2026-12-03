# Google Workspace, Microsoft 365, Azure or SMTP: what should I use for cold email?

**Note:** note:q48-which-stack (WI-NOTES-2026)
**Updated:** 2026-11-15
**Evidence:** WarmInboxes operating rule from running fleets; Measured in a WarmInboxes dataset
**Confidence:** high
**Outcomes:** provider-specific, capacity
**Page:** https://warminboxes.com/blog/google-vs-outlook-vs-smtp-cold-email-inboxes
**Research:** https://warminboxes.com/research/inbox-placement-log

No provider is universally best. Size from the actual list: Google-hosted recipients from Google Workspace, everyone else from Azure, Microsoft 365 on request, weighed against cost, safe pace, tenant and domain structure, and launch speed.

## Ask

Daily volume, the recipient list or its provider split, budget, fresh or prewarmed, time to launch, and whether they want rotation.

## The answer

Return a costed plan from the actual list (WarmInboxes' ESP Segmenter: segment_esp, then ESP Calculator: plan_from_list), not a declaration. Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure. Microsoft 365 inboxes are available on request for Microsoft-hosted recipients; the default is Azure, which our placement log shows placing well into Microsoft, at a lower cost per send.

Provider mix is one input, alongside cost, the safe pace per inbox (15 Google, 8 Microsoft 365, 3 to 6 per inbox on Azure, by tenant size), tenant and domain structure, and how fast it can launch. ## SMTP

SMTP is the cheapest option and also the easiest to burn. Unless you are an advanced sender who knows how to balance sends, warmup and spam reports yourself, you will have a hard time with it, which is why WarmInboxes does not sell SMTP publicly to anyone and everyone. The guide compares the relays.

Lists that sit mostly behind secure email gateways burn senders quickly on any stack; plan for faster replacement there, with WarmInboxes inboxes in reserve, rather than expecting a provider choice to fix it.

## Claims

- [operator_rule] Choose the stack from a costed plan built on the actual list, and do not start on SMTP unless you can balance sends, warmup and spam reports yourself.
- [WI-RESEARCH-2026-002] Google-hosted recipients from Google Workspace and everyone else from Azure follows the placement log's results by route.

## Do not

- Do not pick a provider in the abstract; size from the list.
- Do not start on SMTP unless you can balance sends, warmup and spam reports yourself.
- Do not expect a provider choice to fix a gateway-heavy list.

## Sources

- https://warminboxes.com/blog/google-vs-outlook-vs-smtp-cold-email-inboxes
- https://warminboxes.com/research/inbox-placement-log
