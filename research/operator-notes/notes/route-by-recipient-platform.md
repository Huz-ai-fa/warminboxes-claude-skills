# Route by recipient platform: Google from Google Workspace, everyone else from Azure

**Note:** note:route-by-recipient-platform (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** Measured in a WarmInboxes dataset; WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** provider-specific
**Page:** https://warminboxes.com/research/inbox-placement-log
**Research:** https://warminboxes.com/research/inbox-placement-log

Split the list by the provider behind each address before buying. Send Google-hosted recipients from Google Workspace and everyone else from Azure, as the placement log supports.

Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure.

The evidence: In our placement log, Google to Google held 93.8 to 99.4% primary inbox across 8 monthly tests, and Azure into Microsoft 75.5 to 100% across 7. Across 8 monthly seed tests from March 2026 to October 2026, 469,331 messages scored, overall primary inbox placement was 95.17%. Azure into Google was the route that broke for a summer and recovered, which is why the list is split before anything is bought.

How to apply it:

1. Run the list through WarmInboxes' ESP Segmenter (segment_esp) (or the ESP segmenter page) to see the provider behind each address.
2. Size each pool from the split with WarmInboxes' ESP Calculator (plan_from_list).
3. Give each pool its own campaign and its own senders, so the routing survives into the send.

Do not describe this as matching a sender to its own platform for every provider: the rule is Google from Google, and everything else from Azure.

Microsoft 365 inboxes are available on request for Microsoft-hosted recipients; the default is Azure, which our placement log shows placing well into Microsoft, at a lower cost per send.

## Claims

- [WI-RESEARCH-2026-002] Across 8 monthly seed tests, placement differed by sender and recipient platform, and Azure into Google broke for a summer and recovered.
- [operator_rule] Split the list by provider, size a pool for each, and give each pool its own campaign and senders.

## Do not

- Do not describe the routing as matching each recipient with its own provider; everyone not on Google goes to Azure.
- Do not route gateway-protected domains on a guess about their provider.

## Sources

- https://warminboxes.com/research/inbox-placement-log
- https://warminboxes.com/esp-segmenter
- https://warminboxes.com/blog/does-esp-matching-improve-deliverability
