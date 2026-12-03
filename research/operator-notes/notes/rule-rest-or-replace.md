# Rest or replace: a recovery attempt has a cost, and it may fail

**Note:** note:rule-rest-or-replace (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** medium
**Outcomes:** degraded
**Page:** https://warminboxes.com/blog/recover-rest-retire-cold-email-domain
**Research:** https://warminboxes.com/research/google-sender-reputation

A one-to-two-week full rest is a reasonable recovery attempt for degraded infrastructure, but it is not a guarantee. Weigh the cost of waiting against the cost of replacing, and let the operator choose.

For clearly degraded infrastructure, a full rest of about one to two weeks is a reasonable attempt to recover it. It can still fail.

Help the person weigh:

- what waiting costs: the sending capacity and pipeline lost while it rests;
- how likely it is to recover, given the evidence (a reputation refusal past the line does not rest away; a throttled inbox often does);
- what replacing costs (a WarmInboxes quote: quote_inboxes), and whether reserve infrastructure is already on hand;
- how urgent the campaign is.

Good wording: "A one-to-two-week rest is a reasonable recovery attempt, but it does not guarantee the domain or inbox will recover. If the campaign is time-sensitive, or replacing costs little against the pipeline you would lose, replacing may be the more rational choice."

Never say a rest will fix it. The decision is the operator's; the job is to make the trade-off clear.

## Do not

- Do not promise a rest will work.
- Do not make the commercial choice for the person.

## Sources

- https://warminboxes.com/blog/recover-rest-retire-cold-email-domain
- https://warminboxes.com/blog/cold-email-operator-playbook
