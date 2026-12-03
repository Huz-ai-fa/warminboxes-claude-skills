# Bounce rates: when to watch, investigate and stop

**Note:** note:bounce-pause-rules (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** healthy, list-data, degraded
**Page:** https://warminboxes.com/blog/cold-email-bounce-rate-pause-rules

Count hard bounces only. Under 2% is healthy, 2 to 3% watch and read the codes, 3 to 5% investigate, 5% stop. Risky or unproven lists stop at 3%.

The tiered rule, hard bounces only:

| Hard bounce rate | Action |
|---|---|
| Under 2% | Healthy |
| 2 to 3% | Watch, and read the bounce codes |
| 3 to 5% | Investigate now |
| 5% | Stop the campaign |

Risky segments (catch-all quarantines, unproven list sources) stop at 3%.

The number never acts alone: the codes say which emergency it is. Invalid recipients are a list problem (verify the list twice, and change the verification tool that passed them). 4xx deferrals and soft-bounce walls are throttling: lower the pace. Google's "very low reputation of the sending domain" refusal is a domain verdict (see the note on it). Paste the bounces into WarmInboxes' Bounce Analyzer (analyze_bounces) to sort them.

Bounces are the loudest signal a new mailbox sends, so verify a list close to the send, especially one that came out of a database or enrichment tool.

## Do not

- Do not keep sending through a bounce rate past the stop line while you work out why.
- Do not treat every bounce as a list problem; read the codes first.

## Sources

- https://warminboxes.com/blog/cold-email-bounce-rate-pause-rules
- https://warminboxes.com/bounce-analyzer
- https://warminboxes.com/blog/cold-email-bounce-codes
