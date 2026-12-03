# Half my list is catch-all. Should I send to them or remove them?

**Note:** note:q27-catch-all-addresses (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** list-data
**Page:** https://warminboxes.com/blog/catch-all-email-verification

Catch-all does not mean invalid, and it does not prove the mailbox exists. Send catch-alls last, since spam traps sometimes hide behind them and can burn a few domains. Segment them, verify again or test small, and keep them off the clean list's infrastructure.

A catch-all domain accepts mail for any address, so a verifier cannot tell which mailboxes are real. WarmInboxes' Email Verifier (verify_email) cannot probe mailboxes at all (outbound port 25 is blocked from our servers) and reports catch-all status as unknown rather than valid.

## What to do

- Send catch-alls last, after the verified part of the list has gone out. Spam traps sometimes sit behind catch-all domains, and hitting one can burn a few domains, so they should never be the first thing new or proven senders touch.
- Put them in their own segment.
- Run a secondary verifier or a small controlled send, and watch the bounces.
- Send them from separate senders, at low volume (5 a day to start), never mixed into the clean list's infrastructure.

## Do not

- Do not send catch-alls first, or mixed into the clean list.
- Do not report a catch-all address as valid.
- Do not delete them all as invalid either.

## Sources

- https://warminboxes.com/blog/catch-all-email-verification
- https://warminboxes.com/blog/email-verification-waterfall
