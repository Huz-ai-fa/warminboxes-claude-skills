# A SURBL listing is common and, in our data, did not move replies

**Note:** note:surbl-listing-in-proportion (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** Measured in a WarmInboxes dataset
**Confidence:** high
**Outcomes:** healthy
**Page:** https://warminboxes.com/research/surbl-blocklist-study
**Research:** https://warminboxes.com/research/surbl-blocklist-study

Do not call a cold email domain broken because SURBL lists it. In our sweep reply rate was flat across a first listing; bounces rose a little. Watch the domain, do not panic.

From our SURBL study (30 days to 29 July 2026): 2,817 sending domains swept, 43.3% of them listed on SURBL.

On 106 domains measured either side of their first listing, reply rate went from 1.14% to 1.16%: flat. Bounce rate rose from 1.41% to 2.16%, and blocklist bounces were 0.025% of all sends.

Where the domains came from mattered more than the list: domains we built were 26.9% listed, bought-in stock 63.0%.

So: a SURBL listing is worth knowing and worth watching (bounces, replies), and worth delisting where SURBL allows it, but on its own it is not a reason to retire a domain or buy new inboxes. The exception is a pattern, such as the June 2026 mass-listing of .info domains on Microsoft and Azure infrastructure, where the TLD itself was the target: there, stop buying more of that TLD.

Say what was not checked: the Spamhaus DBL is not queried by our tools; send the person to check.spamhaus.org for it.

## Do not

- Do not retire a domain or buy inboxes on a SURBL listing alone.
- Do not report the Spamhaus DBL as checked.

## Sources

- https://warminboxes.com/research/surbl-blocklist-study
- https://warminboxes.com/blog/surbl-info-domains-microsoft-azure
- https://warminboxes.com/surbl-checker
