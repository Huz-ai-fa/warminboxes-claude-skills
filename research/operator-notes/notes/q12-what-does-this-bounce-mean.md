# I got a 550, 5.7.1, 421 or 4.7.x error. What does it mean and what do I do?

**Note:** note:q12-what-does-this-bounce-mean (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** WarmInboxes operating rule from running fleets; A mailbox provider or legal requirement
**Confidence:** high
**Outcomes:** list-data, degraded, capacity, fixable
**Page:** https://warminboxes.com/blog/cold-email-bounce-codes
**Research:** https://warminboxes.com/research/google-sender-reputation

Paste the full bounce. It is classified as invalid recipient, mailbox full, authentication failure, reputation block, throttling, content block or configuration issue, with whether it is hard or soft, whether to retry, whether to remove the recipient or pause the sender, and what to fix.

Ask the person to paste the whole bounce message, not just the code: the text after the code carries the reason.

For each bounce, give:

- what it means;
- hard, soft or a block;
- whether to retry;
- whether to remove the recipient;
- whether to pause the inbox or domain;
- what to fix.

Two worth knowing on sight: "very low reputation of the sending domain" (550 5.7.1, Google) is a domain verdict, and "daily user sending limit exceeded" (550 5.4.5) is volume on that inbox, usually cold plus warmup over about 50 a day.

## Claims

- [provider_requirement] Google's 550 5.7.1 "very low reputation of the sending domain" is a verdict on the domain, and 550 5.4.5 "daily user sending limit exceeded" is a limit on the inbox.
- [operator_rule] Read the text after the code, never retry a hard bounce, and treat a daily-limit error as volume rather than reputation.

## Do not

- Do not diagnose from the code alone; read the text after it.
- Do not retry a hard bounce.
- Do not treat a daily-limit error as a reputation problem.

## Sources

- https://warminboxes.com/blog/cold-email-bounce-codes
- https://warminboxes.com/bounce-analyzer
