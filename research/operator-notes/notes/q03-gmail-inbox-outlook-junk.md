# My emails land in Gmail but Outlook puts them in junk. Why?

**Note:** note:q03-gmail-inbox-outlook-junk (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** WarmInboxes operating rule from running fleets; Measured in a WarmInboxes dataset
**Confidence:** high
**Outcomes:** provider-specific
**Page:** https://warminboxes.com/blog/cold-email-outlook-spam-gmail-inbox
**Research:** https://warminboxes.com/research/inbox-placement-log

Confirm it is provider-specific, then read a raw Outlook-delivered header: SCL, BCL and Microsoft's authentication verdicts. Check domain age and how Microsoft-heavy the list is. Gmail placement is no evidence Microsoft will behave the same.

## Check, in order

1. Confirm the problem is Outlook-only.
2. Ask for the full headers of a message delivered to an Outlook mailbox, and read the SCL, BCL and Microsoft's authentication verdicts (WarmInboxes' Outlook SCL Analyzer: analyze_microsoft_headers).
3. Check the sending domain's age.
4. Run the list through WarmInboxes' ESP Segmenter (segment_esp): how much of it is Microsoft-hosted?
5. Check content and tracking separately.

## What to do

Read what Microsoft said before changing anything. For a list with a large Microsoft share, our routing sends everything that is not Google-hosted from Azure: Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure. The evidence is our placement log. Present it as an optimisation to test, not a fix that is certain to work.

## Claims

- [operator_rule] Read Microsoft's verdict in a delivered message's headers before changing anything.
- [WI-RESEARCH-2026-002] Sending non-Google recipients from Azure rests on the placement log; it is an optimisation to measure, not a certain fix.

## Do not

- Do not edit DNS records because Outlook junks mail that Gmail inboxes.
- Do not take Gmail placement as evidence Microsoft will behave the same.
- Do not present Azure routing as a certain fix; it is an optimisation to measure.

## Sources

- https://warminboxes.com/blog/cold-email-outlook-spam-gmail-inbox
- https://warminboxes.com/blog/outlook-scl-score-cold-email
- https://warminboxes.com/scl-analyzer
