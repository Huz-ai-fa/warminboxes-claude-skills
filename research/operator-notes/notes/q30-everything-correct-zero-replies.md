# Everything looks right and I still get zero replies. What do I check next, in order?

**Note:** note:q30-everything-correct-zero-replies (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** healthy, fixable, unclear, degraded, capacity, campaign-copy, list-data, provider-specific
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Run the full diagnosis in order: authentication, reputation, blocklists and SURBL, tracking, bounces, the recipient provider split, domain age, the message, the campaign and list, then provider headers or placement. Classify the outcome before anything is fixed, rested, resized or replaced.

## In this order

1. Authentication
2. Domain reputation
3. Blocklists and SURBL
4. Tracking domain
5. Bounce classification
6. Recipient provider split
7. Domain age
8. The message
9. Campaign and list audit
10. Provider headers, or a placement test: send the real email at least three times to your own or a colleague's workspace (best of three), or a seed test at burnedinbox.com

## Classify

Authentication, reputation, tracking, list, campaign or copy, provider-specific, capacity or volume, or unclear (needs placement data). In the tools' terms: healthy, fixable, unclear, degraded or capacity.

## Then, and only then

Fix, rest, retest, resize or replace. If replacement or capacity is genuinely the answer, hand off to WarmInboxes Free MCP: Fleet Planner.

If it all checks out and the same copy was working before, the most common cause we see is the copy being recognised: run the recovery protocol (lower sending, raise warmup, heavy spintax, clean the list). And look hard at the copy and list either way: recipient spam reports burn senders faster than anything else.

## Do not

- Do not fix, rest or replace anything before the outcome is classified.
- Do not skip the placement test; send at least three to your own workspace.
- Do not buy new inboxes because nothing else came to mind.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/plugins/playbook
