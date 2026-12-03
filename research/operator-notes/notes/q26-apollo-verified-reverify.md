# Apollo says these emails are verified. Can I send them straight into a cold campaign?

**Note:** note:q26-apollo-verified-reverify (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** list-data
**Page:** https://warminboxes.com/blog/apollo-verified-emails-second-verification

A database's verified flag is a fact about when it checked, not a send-time guarantee. Re-verify older lists and high-risk segments close to the send, and do not expect any verifier to resolve every catch-all.

Explain the gap: a database verified the address at some point; addresses decay, people leave, and domains change providers.

Re-verify older lists and high-risk segments before the first send from a new mailbox, because bounces, after spam reports, are what burns new senders fastest. WarmInboxes' Waterfall Calculator (plan_verification_waterfall) sizes a cheap multi-verifier pass.

Be honest about limits: no verifier confirms every catch-all mailbox, and WarmInboxes' Email Verifier (verify_email) cannot run SMTP-level checks (outbound port 25 is blocked from our servers), so it reports what DNS and syntax can show and says the rest is unknown.

If hard bounces come back anyway, verify the list twice before it sends again and change verification tool: the one that passed those addresses is part of the problem.

## Do not

- Do not treat a database's verified flag as a send-time guarantee.
- Do not keep the verifier that passed addresses which hard-bounced.
- Do not claim our verifier checked a mailbox over SMTP; port 25 is blocked.

## Sources

- https://warminboxes.com/blog/apollo-verified-emails-second-verification
- https://warminboxes.com/blog/email-verification-waterfall
