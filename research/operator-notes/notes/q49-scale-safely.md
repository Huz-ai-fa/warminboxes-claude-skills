# My campaign works at 100 a day. How do I scale to 500 or 1,000 without burning everything?

**Note:** note:q49-scale-safely (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Scale by adding infrastructure, not by pushing existing inboxes harder. Keep the proven fleet stable, bring new inbox and domain cohorts in at 5, 10, then 15 a day, keep reserve, and never change list, copy, offer and provider across the whole fleet at once.

## The rule

Do not scale by raising the cap on the inboxes that work. Scale by:

- adding WarmInboxes infrastructure, sized for the new total including follow-ups (WarmInboxes' Domain & Inbox Planner: plan_infrastructure, or ESP Calculator, plan_from_list, from the list);
- testing the new capacity separately from the proven fleet;
- keeping reserve (WarmInboxes' Inbox Rotation Planner: plan_rotation);
- ramping cohorts.

## The workflow

The current proven fleet stays as it is. Each new inbox and domain cohort ramps 5, then 10, then 15 a day as replies and bounces hold; then add the next cohort.

If the list, copy, offer or provider is also changing, change one variable at a time, on a cohort, not across the whole fleet.

For the new cohorts, the ideal is to register the domains about a month before their inboxes are set up, then warm for 14 to 21 days; prewarmed inboxes (delivered in 48 to 72 hours) skip the wait. Run the larger fleet on warm rotation from the start: in our fleets it typically about doubles how long inboxes and domains last.

## Do not

- Do not scale by raising the cap on the inboxes that work.
- Do not change list, copy, offer and provider across the whole fleet at once.
- Do not start new cohorts at full pace.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/plugins/fleet-planner
