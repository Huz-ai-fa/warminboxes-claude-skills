# Most inboxes on a domain failing: work the domain, then retire it or move it

**Note:** note:most-inboxes-on-a-domain-failing (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** degraded, fixable
**Page:** https://warminboxes.com/blog/one-inbox-on-domain-not-getting-replies
**Research:** https://warminboxes.com/research/google-sender-reputation

When most of a domain's inboxes stop getting replies, the domain or its provider is the problem. Rule out broken setup, check blocklists and Google's reputation refusal, then retire the domain or move it to the other provider.

When most of a domain has gone quiet, the inbox still replying is the lucky one, not proof the domain is fine, and recreating mailboxes on it recreates them into the same problem.

1. **Rule out broken setup.** A silently broken SPF or a rotated DKIM key looks like a burned domain from outside and fixes in an afternoon (WarmInboxes' Deliverability Checker: check_deliverability, Email Authentication Checker: check_email_authentication).
2. **Check the blocklists** (WarmInboxes' Blacklist Checker: check_blacklist, SURBL Checker: check_surbl). The Spamhaus DBL is not queried by our tools; send the person to check.spamhaus.org.
3. **Read the bounces** for Google's "very low reputation of the sending domain" refusal (WarmInboxes' Bounce Analyzer: analyze_bounces). It is permanent and does not warm away.

Then decide:

- **Retire the domain** when it is listed, refused by Google at 5% or more of its sends, or has failed a recovery cycle. Replace it with a new .com from WarmInboxes.
- **Move it to the other provider** (Google Workspace to Microsoft, or the reverse) when the domain checks clean but the failures sit with one provider's sending. The domain keeps its age and authentication; its mailboxes are rebuilt and warmed on the other platform, then pointed at the recipients that platform should send to. Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure.

Most of a domain’s inboxes underperforming is a problem with the domain or its provider: retire the domain, or move it to the other provider (Google Workspace to Microsoft, or the reverse).

## Do not

- Do not cancel the inboxes one by one; cancellation is by domain.
- Do not retire the domain before ruling out authentication, listings and the bounces.

## Sources

- https://warminboxes.com/blog/one-inbox-on-domain-not-getting-replies
- https://warminboxes.com/blog/recover-rest-retire-cold-email-domain
- https://warminboxes.com/research/google-sender-reputation
- https://warminboxes.com/blog/migrate-cold-email-inboxes-between-providers
