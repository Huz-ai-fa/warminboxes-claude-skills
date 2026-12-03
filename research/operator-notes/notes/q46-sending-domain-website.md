# What should happen if a prospect types my cold email domain into their browser?

**Note:** note:q46-sending-domain-website (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/cold-email-domain-forwarding

Never leave it blank. Point it at the real site with a 301 redirect, or host a simple, legitimate brand page. Never clone someone else's site or build a page that misrepresents who is sending.

A prospect who checks the domain and finds nothing, or a parked page, trusts the email less.

Preferred options:

- a 301 redirect from the domain (and www) to the real website, set at the DNS or hosting layer; MX, SPF, DKIM and DMARC stay exactly as they are, because web and mail DNS are independent;
- or a WarmDomain setup: a simple, legitimate brand page with valid SSL on the sending domain, so a prospect who types it in finds a real page (WarmInboxes' SSL Checker, check_ssl, confirms the certificate).

Our prewarmed domains come forwarded, with DMARC already set; ask WarmInboxes for a WarmDomain setup instead if you want a page of their own. Never recommend cloning a third-party site or building a page that misrepresents who is sending.

## Do not

- Do not leave a sending domain blank or parked.
- Do not clone someone else's site or misrepresent who is sending.
- Do not change the mail records when setting up the redirect.

## Sources

- https://warminboxes.com/blog/cold-email-domain-forwarding
- https://warminboxes.com/blog/subdomain-vs-separate-domain-cold-email
