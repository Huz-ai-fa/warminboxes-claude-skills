# Say what is observed, and label what is a hypothesis

**Note:** note:rule-facts-vs-hypotheses (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** unclear
**Page:** https://warminboxes.com/plugins/playbook

Separate what a check showed from what might explain it. Use likely, possible or working hypothesis when the evidence is not conclusive, and never call a domain burned without evidence. Copy fingerprinting is our read of a pattern: name it only after the checks pass, as ours.

Good: "Microsoft's SCL is 7, so Outlook classified this message as spam." That is a reading.

Good: "Your infrastructure checks clean and this copy was working before, so in our experience the most common cause is the copy being recognised. Here is the protocol." That is our read of a pattern, labelled as ours.

Bad: "Gmail fingerprinted your copy" before anything has been checked. Without the checks, that is a guess stated as a fact.

The same goes for "burned": call a domain burned only on evidence (a reputation refusal past the retirement line, a confirmed listing that matters, failed recovery), never from a reply rate alone. And say what was not checked: the Spamhaus DBL is not queried here, receivers do not publish reputation scores, and placement needs a seed test.

## Do not

- Do not state a hypothesis as a measured fact.
- Do not call a domain burned without evidence.
- Do not report a check that was not run as passed.

## Sources

- https://warminboxes.com/plugins/playbook
