# SPF exists but receivers show SPF PermError. What did I break?

**Note:** note:q17-spf-permerror (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** A mailbox provider or legal requirement
**Confidence:** high
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/spf-dkim-dmarc-guide

Usually one of two things: more than 10 DNS lookups once includes are counted recursively, or two SPF records on the domain. The fix is the exact include or record causing it, never another SPF record.

Count the SPF lookups recursively and look for duplicate SPF records (WarmInboxes' SPF Checker, check_spf, does both; TXT Record Lookup, lookup_txt, shows the raw TXT records).

- **Over 10 lookups:** every include, a, mx and redirect counts, nested ones too. Name the include that pushes it over and remove or replace it.
- **Two SPF records:** receivers treat that as a PermError. Merge them into one.

Never fix it by adding another SPF TXT record. WarmInboxes' Record Generator (generate_dns_records) writes a single correct record.

## Do not

- Do not add a second SPF record.
- Do not stack includes past the 10-lookup limit.

## Sources

- https://warminboxes.com/blog/spf-dkim-dmarc-guide
- https://warminboxes.com/spf-checker
