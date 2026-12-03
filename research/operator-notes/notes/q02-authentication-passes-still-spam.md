# SPF, DKIM and DMARC all pass. Why am I still landing in spam?

**Note:** note:q02-authentication-passes-still-spam (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** WarmInboxes operating rule from running fleets; Measured in a WarmInboxes dataset
**Confidence:** high
**Outcomes:** provider-specific, campaign-copy, list-data, fixable
**Page:** https://warminboxes.com/blog/cold-emails-going-spam
**Research:** https://warminboxes.com/research/inbox-placement-log

Authentication is table stakes, not a placement guarantee. Once it passes, stop touching DNS. First check the senders match the recipients (Google to Google-hosted, Azure to everyone else), then reputation, SURBL, the tracking domain, pace, domain age, bounces, content, and Microsoft's SCL if Outlook is the problem.

## Check, in order

1. Which inboxes are sending, and to which recipients: run the list through WarmInboxes' ESP Segmenter (segment_esp) and compare it with the sending platform.
2. Domain reputation, SURBL and the tracking domain.
3. Sending pace, domain age and bounce patterns.
4. The message itself, and, if Outlook is the problem, Microsoft's SCL from a delivered message's headers.

## What to do

If authentication passes, leave DNS alone; rebuilding SPF or DMARC again changes nothing.

If the senders and recipients do not match our routing, reset that first: Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure. So Google inboxes sending to a Microsoft-hosted list either get Azure inboxes from WarmInboxes for those recipients, or are pointed at Google-hosted leads instead. In our placement log, Google to Google held 93.8 to 99.4% primary inbox across 8 monthly tests, and Azure into Microsoft 75.5 to 100% across 7. Move to reputation, content, tracking, the list and provider-specific diagnosis. If Gmail is fine and Outlook is not, read Microsoft's headers rather than editing records.

## Claims

- [operator_rule] Once SPF, DKIM and DMARC pass, rebuilding them changes nothing; routing, reputation, content and the list come next.
- [WI-RESEARCH-2026-002] Sending Google-hosted recipients from Google and everyone else from Azure follows the placement log's results by route.

## Do not

- Do not change SPF, DKIM or DMARC again once they pass.
- Do not buy new inboxes before checking the senders match the recipients.
- Do not treat passing authentication as a promise of the inbox.

## Sources

- https://warminboxes.com/blog/cold-emails-going-spam
- https://warminboxes.com/blog/spf-dkim-dmarc-guide
