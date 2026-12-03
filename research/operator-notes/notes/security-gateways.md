# Recipients behind security gateways get their own campaign

**Note:** note:security-gateways (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** medium
**Outcomes:** provider-specific
**Page:** https://warminboxes.com/playbooks/spam-plague-segmentation-playbook

Domains behind Mimecast, Proofpoint, Barracuda and the like filter harder than any mailbox provider. Send to them separately, from aged inboxes, slower, with fewer links.

Gateways filter harder than any mailbox provider. Send to them from aged inboxes, at a lower pace than the rest of the list, and rotate those inboxes more often; expect lower placement than the rest of the fleet.

What runs behind a gateway is not visible from its MX record, so these domains are sized on the Azure pool with everything else that is not Google, rather than routed on a guess about the provider.

How to run them:

- Split them out with WarmInboxes' ESP Segmenter (segment_esp) and give them their own campaign.
- Use the oldest domains and inboxes, at a lower pace than the rest of the list.
- Send the first email plain: no links, no open tracking.
- Send this segment last, and rotate its inboxes more often.
- If a list is heavy with gateway domains and they have been worked hard, give that segment fresh domains rather than spending the rest of the estate on it.

## Do not

- Do not send gateway-protected domains in the same campaign as everyone else.
- Do not route gateway domains on a guess about their provider.

## Sources

- https://warminboxes.com/playbooks/spam-plague-segmentation-playbook
- https://warminboxes.com/esp-segmenter
