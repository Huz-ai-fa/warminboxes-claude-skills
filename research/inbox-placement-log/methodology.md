# Method: Every placement test we ran on prewarmed inboxes

WI-RESEARCH-2026-002. Cut from https://warminboxes.com/research/inbox-placement-log, which is the authoritative text.

## How to read this

- Tested before deployment, not after. Each test runs on a month’s new batch of prewarmed domains and inboxes before any of it is sold. Every inbox is scored individually and joins the pool only if it clears 95%, so these figures are acceptance scores for a whole batch, not a report on live customer sending.
- Seed tests, not campaigns. These measure where a message lands in a panel of monitored inboxes. They do not measure reply rate, and a high placement rate is not a promise of replies.
- Prewarmed infrastructure only. Every test ran on [prewarmed inboxes](https://warminboxes.com/). Fresh inboxes and bought-in stock behave differently and are not in this log. Our [SURBL study](https://warminboxes.com/research/surbl-blocklist-study) measures that gap from the blocklist side, where bought-in domains came back listed more than twice as often as the ones we build.
- Received, not sent, is the denominator. In May and June the seed list accepted about 72% of what was sent. That is a separate failure from spam placement and it is shown rather than absorbed.
- Category is zero throughout. The platform reports a Promotions-style category column and it read zero in every test, so it is left out of the tables rather than printed as a column of zeroes.
- A 0% from the platform is an absence, not a result. Where the results screen prints 0% against a sender-recipient pair it means nothing was sent down that pair. It is the same thing as a blank cell, written differently, so it is shown here as n/a with the reason under the table. The two sub-1% figures that remain, 0.49% and 0.22%, both Azure into Google, are real: mail went, almost none of it landed.
- A live log. A new batch is built and tested every month, and the result is added here when it completes. The series is the closest read we have on the state of inboxing month to month.
- 8 months is a trend, not a law. Placement moves with what the receivers are doing, and this is a short window on one fleet.

Proof
