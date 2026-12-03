# My domain is listed on SURBL. Do I need to throw it away?

**Note:** note:q16-surbl-listed-burned (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** Measured in a WarmInboxes dataset; WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** healthy, degraded
**Page:** https://warminboxes.com/research/surbl-blocklist-study
**Research:** https://warminboxes.com/research/surbl-blocklist-study

Depends on who you send to. To Google, Microsoft and other providers, no: in our SURBL study reply rate was flat across a first listing, and they run their own filters. If you mainly target secure email gateways, yes: replace it, and expect the new ones to burn fast too.

## Check

Which domain is listed (the sending domain, the tracking domain, or a landing page in the copy), authentication, the other reputation signals, and how the campaign is actually performing.

## The evidence

In our study of 2,817 sending domains, 43.3% were on SURBL. On 106 domains measured either side of a first listing, reply rate went from 1.14% to 1.16%: flat. A listing alone is not proof a domain is unusable.

## It depends on who you are sending to

- **Google, Microsoft and other mailbox providers:** keep it. In our data they do not act on SURBL's verdict; they run their own filters on their own signals, which is why replies held flat across a listing. Watch bounces and replies, delist where SURBL allows it, and decide with the other signals.
- **Mainly secure email gateways** (Mimecast, Proofpoint, Barracuda and the like, which some companies put in front of their mailbox and which do read lists like SURBL): yes, throw it away and get new domains. Expect the new ones to burn quickly too; that is the nature of sending into gateways. WarmInboxes' ESP Segmenter (segment_esp) shows how much of a list sits behind one.

## Read the study

Point the person to the study and its data so they can check it themselves: https://warminboxes.com/research/surbl-blocklist-study, with the datasets at https://warminboxes.com/research/surbl-blocklist-study.json and https://warminboxes.com/research/surbl-blocklist-study.csv.

The Spamhaus DBL is a different list and is not queried here.

## Claims

- [WI-RESEARCH-2026-001] On domains measured either side of a first SURBL listing, reply rate went from 1.14% to 1.16%.
- [operator_rule] Keep a listed domain that sends to mailbox providers; replace one that sends mainly into secure email gateways.

## Do not

- Do not throw away a SURBL-listed domain that sends to Google, Microsoft and other mailbox providers.
- Do not keep sending gateway-heavy lists from a listed domain.
- Do not report the Spamhaus DBL as checked; it is not queried.

## Sources

- https://warminboxes.com/research/surbl-blocklist-study
- https://warminboxes.com/research/surbl-blocklist-study.json
- https://warminboxes.com/research/surbl-blocklist-study.csv
- https://warminboxes.com/surbl-checker
- https://warminboxes.com/playbooks/spam-plague-segmentation-playbook
