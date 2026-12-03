# I need to send 500, 1,000 or 3,000 cold emails a day. How much infrastructure do I need?

**Note:** note:q22-infrastructure-for-volume (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/plugins/fleet-planner

Size it: inboxes, domains, cold sends per inbox, rotation, the provider split and the monthly cost, from the target volume and, if they have one, the recipient list. This is a Fleet Planner job.

## Ask

The daily target, provider preference, fresh or prewarmed, rotation or not, and the recipient list if they have it.

## Which domains

Every domain in the plan is a separate sending (burner) domain, registered at the root and sending from the root: never the main company domain, and never a subdomain of anything. Two or three inboxes go on each.

## Return

Inboxes, domains, cold sends per inbox per day, the rotation pool, the provider split, and the monthly cost. With a list, size from its recipient providers (WarmInboxes' ESP Calculator: plan_from_list): Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure.

As a rough check, 1,000 a day is about 67 Google inboxes at 15 each, double that with a resting half. The sized plan is saved for 30 days at a link that carries it into the app.

## Do not

- Do not size the fleet from new leads a day; include follow-ups.
- Do not reach the volume by raising the per-inbox cap.
- Do not use the main company domain or subdomains for sending.

## Sources

- https://warminboxes.com/plugins/fleet-planner
- https://warminboxes.com/calculator
- https://warminboxes.com/blog/how-many-domains-cold-email-300-per-day
