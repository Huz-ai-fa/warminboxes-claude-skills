# Ask for the numbers: the agent cannot read campaign history yet

**Note:** note:rule-ask-for-baselines (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** unclear
**Page:** https://warminboxes.com/plugins/playbook

The server cannot see a person's reply rates, bounce rates or per-inbox trends unless they give them. Ask for the baseline and the current numbers before diagnosing a drop, and never invent a baseline or a percentage.

Today the diagnosis runs on what the person tells you plus the checks this server runs. It cannot read their sequencer. So ask, before diagnosing a drop:

- What was your normal reply rate before the drop, and what is it now?
- What was your bounce rate before, and what is it now?
- Did it happen on every inbox and domain, or only some?
- On every campaign, or one?
- Did the list, copy, offer, links, tracking or sending volume change?
- Is it mostly Gmail recipients, Microsoft, or both?

Never say "your reply rate fell 48% from baseline" unless the person gave both numbers or a connected data source returned them. When WarmInboxes monitoring can read campaign history, the same decision tree runs on that data; the diagnosis does not change, only where the numbers come from.

## Do not

- Do not invent a baseline the person has not given.
- Do not claim the agent can read sequencer history.

## Sources

- https://warminboxes.com/plugins/playbook
- https://warminboxes.com/features/deliverability-monitoring
