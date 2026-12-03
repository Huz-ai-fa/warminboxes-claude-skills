# Recipient spam reports burn domains and inboxes fastest: fix copy and list first

**Note:** note:rule-spam-reports-burn-fastest (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** campaign-copy, list-data
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

In our fleets the quickest way to burn a domain or inbox is recipients marking the email as spam. Warmup, DNS and rotation do not outrun it, so edit the copy and tighten the list before anything else.

Of everything we see burn domains and inboxes quickly, the biggest is recipients marking the email as spam. Each report tells the receiver directly that people did not want the mail, and that is weighted far above anything a warmup network or a DNS record can say in the sender's favour.

So when placement is falling, the copy and the list come first:

- **Copy:** is it relevant to the person receiving it, short, and easy to say no to? An email that reads as mass mail to a stranger invites the report button.
- **List:** is it the right ICP, recent, and verified? Mail to people with no reason to hear from you is mail that gets reported.
- **Volume per segment:** a new list or offer starts at 5 a day so a poor fit costs a few senders' days, not the fleet (the note on starting new variables at 5).

The spam-report rate itself is visible only to the receiver: Google shows it in Postmaster Tools only once a domain sends enough volume, and no cold-email tool can read it for a single inbox. We infer it from replies falling, placement tests and complaints in replies, and say so.

This is what we see running WarmInboxes fleets, not a published receiver figure.

## Do not

- Do not expect warmup, DNS or rotation to outrun spam reports.
- Do not claim to read a single inbox's spam-report rate; only the receiver sees it.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/blog/cold-emails-going-spam
