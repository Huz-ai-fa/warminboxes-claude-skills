# A bounce spike from the sender side means a full rest, not a slower send

**Note:** note:rule-bounce-spike-full-rest (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** list-data, degraded
**Page:** https://warminboxes.com/blog/cold-email-bounce-codes

Classify the bounces first. Bad addresses: pause the list, verify it twice, change verifier. Policy, reputation or throttling bounces at volume: stop cold sending entirely, keep warmup, fix the cause, and retest before any ramp.

An inbox or domain that is bouncing heavily should not go through the 5, then 10, then 15 ramp until the cause is understood. Sending less of what is bouncing is still sending it.

1. **Classify** the bounces (WarmInboxes' Bounce Analyzer: analyze_bounces).
2. **If it is the list** (invalid recipients, unknown users): pause the affected list, verify it twice, change the verification tool that passed it, and keep healthy infrastructure out of that segment. The infrastructure is fine; do not retire it.
3. **If it is the sender** (policy blocks, reputation refusals, sustained throttling):
   - stop cold sends;
   - full rest, with warmup kept running;
   - fix the root cause (authentication, pace, list, content): recipient spam complaints are usually behind these, so improve the copy and lower the number of follow-ups;
   - retest at low volume before ramping.

Google's "very low reputation of the sending domain" refusal is the exception that does not rest away: past the retirement line, retire the domain (see the note on it).

## Do not

- Do not answer a sender-side bounce spike with a slower send.
- Do not ramp back up before the bounces are understood.
- Do not retire infrastructure for a bad list.

## Sources

- https://warminboxes.com/blog/cold-email-bounce-codes
- https://warminboxes.com/blog/cold-email-bounce-rate-pause-rules
- https://warminboxes.com/bounce-analyzer
