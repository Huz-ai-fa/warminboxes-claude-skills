# I add 200 new leads a day but send 700 or more emails. Are follow-ups causing this?

**Note:** note:q33-follow-ups-inflate-volume (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** capacity
**Page:** https://warminboxes.com/blog/cold-email-sending-limits

Yes: new leads a day is not daily cold volume. Every active sequence step sends too, so the infrastructure must be sized for first emails plus follow-ups, never from new prospects a day alone.

## Calculate

New leads a day, the number of follow-up steps, the gaps, the active sequence population, total daily sends, and the inbox count.

## The answer

At steady state, a sequence sends roughly its step count times the new-lead count each day once every step is running: a 4-step sequence is how 200 new leads becomes 700 or more sends, and a 2-step one is about 400. That load is one reason we run one or two steps. Size the fleet for initial emails plus follow-ups: that total, divided by 15 a day per Google inbox, is the inbox count. WarmInboxes' Domain & Inbox Planner (plan_infrastructure) sizes from the total, not from new prospects.

Under our warm rotation a resting inbox stops new first-touch mail but its follow-ups keep going, so the follow-up load does not vanish when an inbox rotates out. WarmInboxes' Inbox Rotation Planner (plan_rotation) sizes the pools with that in mind.

## Do not

- Do not size infrastructure from new leads a day.
- Do not assume follow-up load stops when an inbox rotates out to rest.

## Sources

- https://warminboxes.com/blog/cold-email-sending-limits
- https://warminboxes.com/calculator
