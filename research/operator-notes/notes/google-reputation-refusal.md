# Google's domain-reputation refusal: what it costs and when to retire

**Note:** note:google-reputation-refusal (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** Measured in a WarmInboxes dataset
**Confidence:** high
**Outcomes:** degraded
**Page:** https://warminboxes.com/research/google-sender-reputation
**Research:** https://warminboxes.com/research/google-sender-reputation

Google's permanent 550 5.7.1 'very low reputation of the sending domain' refusal lands on the domain, does not warm away, and costs replies. Retire a domain at 5% of its sends refused.

From our study of 3,415,449 cold email sends over 30 days to 8 October 2026:

- The refusal hit 0.177% of all sends, concentrated on 127 of 3,493 domains: it is a verdict on particular domains, not a fleet-wide tax.
- A domain that draws it replies about 43% worse than a clean one.
- It names the sending domain, not the mailbox or the tenant, and warming does not clear it. There is nothing to appeal.
- The best predictor was the top-level domain: .link drew it 16× as often as .com.

The rule we run: a domain at 5% or more of its sends refused is retired, because nursing it costs more replies than replacing it. Below that, keep sending at the survivable pace and watch the rate.

How to spot it: the bounce text says "very low reputation of the sending domain" with a 550 5.7.1 code. WarmInboxes' Bounce Analyzer (analyze_bounces) finds it. Only mail to Gmail and Google Workspace recipients can carry it, so a domain sending mostly to Microsoft can be refused by Google without much showing up.

## Do not

- Do not expect a domain past the retirement line to rest its way back.
- Do not retire a domain on one refusal; measure the share of its sends refused.

## Sources

- https://warminboxes.com/research/google-sender-reputation
- https://warminboxes.com/blog/cold-email-bounce-codes
