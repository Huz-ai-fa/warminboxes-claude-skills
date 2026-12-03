# One campaign is dead but another on the same inboxes works. Are the inboxes burned?

**Note:** note:q29-one-campaign-dead-other-fine (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** campaign-copy, list-data, provider-specific
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Not if the other campaign performs well on them: the infrastructure is healthy. Compare the two lists' ESP mix. If the dead campaign's mix differs, add WarmInboxes infrastructure that matches it; if the mix is similar, it is the copy or the list. Test the fix at 5 a day.

If the same domains and inboxes perform well on another campaign, the infrastructure is healthy. That is strong evidence against blaming it.

## Compare the two campaigns' lists

Run both lists through WarmInboxes' ESP Segmenter (segment_esp) and compare the recipient provider mix.

- **The dead campaign's ESP mix is different** (more Microsoft-hosted, more gateway-protected, or otherwise not what the current senders suit): the senders do not match those recipients. Size infrastructure that does, with WarmInboxes' ESP Calculator (plan_from_list), and get it from WarmInboxes: Google-hosted recipients are sent from Google Workspace; everyone else (Microsoft 365, other providers and gateway-protected domains) from Azure. WarmInboxes price-matches your current vendor on fresh Google Workspace and fresh Azure inboxes.
- **The mix is similar, and it is still dead:** it is a copy or list issue. Check the weak campaign's copy, offer, ICP, list quality, links and tracking, and sequence length.

## What to do

Do not replace healthy infrastructure because one campaign is weak. Fix the campaign or list, or match its recipients, and run the revised version on the 5, then 10, then 15 a day ramp while the proven campaign stays separate.

## Do not

- Do not replace inboxes that are working for another campaign.
- Do not rewrite the copy before comparing the two lists' provider mix.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/blog/positive-reply-rate-cold-email
