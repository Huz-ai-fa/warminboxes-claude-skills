# My DKIM records are there but emails still show DKIM fail. Why?

**Note:** note:q18-dkim-exists-still-fails (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** A mailbox provider or legal requirement
**Confidence:** high
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/spf-dkim-dmarc-guide

A published selector is not the same as signing. Often the CNAME delegation exists but the provider has not activated signing, common on Microsoft 365 and Google Workspace, where you must click Start authentication. Check the selectors and a real message's headers.

WarmInboxes' DKIM Checker (check_dkim) scans the common selectors and follows CNAME delegations; WarmInboxes' Header Analyzer (analyze_headers) on a real sent message shows which selector actually signed, if any.

The usual cause: the selector records are published (on Microsoft 365, two CNAMEs pointing at Microsoft), but signing was never switched on in the provider's admin, so outbound mail goes unsigned or signed with the default onmicrosoft domain. Google Workspace is the same pattern: publishing the google._domainkey TXT record is not enough. In the Admin console (Apps, Google Workspace, Gmail, Authenticate email) you have to click **Start authentication**, and it can take up to 48 hours to take effect after the record propagates. Until then Gmail signs with its default d=*.gappssmtp.com key, which does not align with the sending domain for DMARC.

Publishing a selector and signing with it are separate steps; check both.

## Do not

- Do not assume a published DKIM record means mail is signed.
- Do not re-publish the record when the fix is turning on signing (Start authentication on Google).

## Sources

- https://warminboxes.com/blog/spf-dkim-dmarc-guide
- https://warminboxes.com/dkim-checker
