# Azure tenants bouncing 5.7.237 or 5.7.708, or blocked, since late October 2026

**Note:** note:azure-5-7-237-tenant-restrictions (WI-NOTES-2026)
**Updated:** 2026-11-10
**Evidence:** Measured in a WarmInboxes dataset; WarmInboxes operating rule from running fleets; Something WarmInboxes sees running fleets, not measured in a published study
**Confidence:** medium
**Outcomes:** provider-specific, capacity
**Page:** https://warminboxes.com/research/microsoft-azure-tenant-crackdown
**Research:** https://warminboxes.com/research/microsoft-azure-tenant-crackdown

Since late October 2026 Microsoft has been restricting Azure tenants used for cold email: a new 550 5.7.237 bounce, and on the worst hit 550 5.7.708, outbound refused for about two weeks. Young tenants and dense tenants sending 200+ a day were hit. Start on established, prewarmed tenants.

From 29 October 2026, vendors and senders across sequencers reported Microsoft restricting Azure tenants used for cold email, and a bounce code nobody had seen before: 550 5.7.237. Microsoft has not documented what it means. The worst-hit accounts saw 550 5.7.708 "Service unavailable. Access denied, traffic not accepted from this IP": the tenant's outbound mail refused outright, not one message.

What the study's three segments showed:

- **Segment 1, 1,500+ established customer tenants at 25 users each:** no tenant blocks and no licence wipes, at about 76 sends per tenant on an active day (the busiest tenant's busiest day was 162), bouncing 1.4% to 2.1%.
- **Segment 2, 142 dense customer tenants at 50 or 100 users sending 200+ a day:** Microsoft refused their outbound with 550 5.7.708 from at least 20 October 2026. On Oct 27–30, 49.0% of everything they sent bounced; by Nov 1–2 it was 0.94%, and from 3 November no 550 5.7.708 was seen. No licence was suspended.
- **Segment 3, our own Microsoft fleet:** bounce rate stepped from 0.62% to 1.09%; domains with 100 inboxes bounced at 1.08% against 0.55% on 50-inbox domains.

The diagnosis from the affected accounts: Microsoft appears to be restricting cold outbound on tenants younger than about 10 to 14 days. Domains on older tenants kept performing on the same sequencer IPs, which points at the tenant, not the IP pool. Prewarmed tenants with a month or more of warmup were not affected.

So: start cold volume on established, prewarmed tenants rather than brand-new ones; age sending domains before they carry cold mail; keep Azure tenants at about 25 users and each tenant's daily volume in the range the unaffected fleet ran at. WarmInboxes' prewarmed pool is tenants already past that age, warmed before they are sold.

When 550 5.7.237 shows up in waves on one tenant, treat it as a tenant-level warning: cut that tenant's volume and users before it becomes a block. When a tenant bounces 550 5.7.708, its outbound is blocked: stop sending from it and move the volume to older tenants.

## Claims

- [WI-RESEARCH-2026-004] Established customer tenants at 25 users sending about 76 a day had no tenant blocks or licence wipes, while 142 tenants at 50 or 100 users sending 200+ a day were refused with 550 5.7.708, 49.0% bouncing at worst, and recovered to 0.94% without losing their licences.
- [operator_observation] The restriction appears to fall on tenants younger than about 10 to 14 days; domains on older tenants kept sending on the same sequencer IPs. This is a diagnosis from the affected accounts, not a counted split by tenant age.
- [operator_rule] Start cold volume on established, prewarmed tenants, keep Azure tenants at about 25 users, and stop sending from a tenant that bounces 550 5.7.708.

## Do not

- Do not start cold volume on a tenant younger than about two weeks.
- Do not treat 550 5.7.237 as an invalid address and keep sending at the same volume.
- Do not keep retrying from a tenant that bounces 550 5.7.708; its outbound is refused.
- Do not say what 550 5.7.237 means; Microsoft has not published it.
- Do not present the tenant-age line as measured; it is our diagnosis from the affected accounts.
- Do not pack 50 or more users into a tenant sending 200+ a day while this lasts.

## Sources

- https://warminboxes.com/research/microsoft-azure-tenant-crackdown
- https://warminboxes.com/azure-inboxes
