# The daily cap is cold email; warmup runs on top, under about 50 a day per Google inbox

**Note:** note:google-daily-total-limit (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** WarmInboxes operating rule from running fleets; A mailbox provider or legal requirement
**Confidence:** high
**Outcomes:** capacity, fixable
**Page:** https://warminboxes.com/blog/cold-email-sending-limits

Cold email has its own daily cap and warmup runs on top of it at 1:2 to 1:3. Keep a Google inbox under 50 emails a day in total, cold plus warmup: past that Google returns daily-limit errors.

The daily cap is for cold email; warmup runs on top of it, at least 2 warmup emails for every cold one (1:2), and 1:3 is the best ratio we have seen. Keep a Google inbox under 50 emails a day in total, cold and warmup together: past that, Google starts refusing sends with daily-limit errors. At 15 cold a day, 1:2 puts an inbox at 45; the 1:3 ideal fits at 12 cold or fewer.

## Why the total matters

Google's published limits are far higher, but those are for ordinary mail. In our fleets, a Google Workspace inbox sending more than about 50 emails a day in total, cold and warmup together, starts getting sending errors and "daily user sending limit exceeded" refusals (550 5.4.5). Those read like a broken inbox and are really a volume problem.

## How the numbers fit together

| Cold a day | Total at 1:2 | Total at 1:3 |
|---|---|---|
| 15, the planner's pace | 45: under the line | 60: over it |
| 12 | under the line | 48: under the line |

The recovery protocol (5 cold with 40 warmup) totals 45, also under the line.

So at full pace run the 1:2 ratio; to run the 1:3 ideal, drop cold to 12 or fewer.

## What to do when the errors appear

Lower the inbox's total, cold first, and keep warmup's ratio. Scale volume by adding inboxes and domains, never by raising one inbox's cap. Paste the bounces into WarmInboxes' Bounce Analyzer (analyze_bounces) to confirm they are limit errors rather than reputation refusals.

## Claims

- [provider_requirement] Google refuses an inbox over its daily sending limit with 550 5.4.5, "daily user sending limit exceeded".
- [operator_rule] Count cold and warmup together and keep a Google inbox under about 50 a day in total, with warmup on top of the cold cap.

## Do not

- Do not count warmup inside the cold cap; it runs on top.
- Do not push a Google inbox past about 50 a day in total.
- Do not cut warmup below 1:2 to fit in more cold email.

## Sources

- https://warminboxes.com/blog/cold-email-sending-limits
- https://warminboxes.com/blog/cold-email-bounce-codes
- https://warminboxes.com/calculator
