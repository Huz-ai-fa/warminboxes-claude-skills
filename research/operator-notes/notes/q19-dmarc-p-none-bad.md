# My DMARC policy is p=none. Is that why I am going to spam?

**Note:** note:q19-dmarc-p-none-bad (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** A mailbox provider or legal requirement; WarmInboxes operating rule from running fleets; Something WarmInboxes sees running fleets, not measured in a published study
**Confidence:** high
**Outcomes:** healthy
**Page:** https://warminboxes.com/blog/dmarc-none-quarantine-reject-cold-email

No. p=none meets the Google and Yahoo requirement, and it is what we recommend on new cold email domains. On older, aligned domains, moving to p=quarantine can help placement into more mature organisations. WarmInboxes inboxes arrive with DMARC already set.

Check the record, alignment, and that SPF or DKIM passes aligned on real mail.

Do not call p=none broken: it is a valid monitoring policy, and our DMARC check reports it as a pass. It satisfies the requirement to publish DMARC. It is rarely the reason cold email lands in spam.

## What we recommend

- **New domains:** p=none. It is fine, and it is what we recommend while cold emailing, especially when you do not own the full sending journey (other tools or senders on the domain that you cannot align yourself).
- **Older domains and accounts:** once every legitimate sender is aligned, the policy can move to p=quarantine. In our experience that can help placement into more mature organisations, whose filters give weight to an enforced policy.
- **WarmInboxes inboxes** arrive with DMARC already set correctly, so there is nothing to add on delivery.

## Claims

- [provider_requirement] p=none is a valid DMARC policy and satisfies the requirement to publish DMARC.
- [operator_rule] Run p=none on new cold email domains; move older domains to p=quarantine once every legitimate sender is aligned.
- [operator_observation] An enforced policy can help placement into more mature organisations, in our experience.

## Do not

- Do not call p=none broken.
- Do not jump a new cold email domain to p=reject.
- Do not enforce DMARC before every legitimate sender is aligned.

## Sources

- https://warminboxes.com/blog/dmarc-none-quarantine-reject-cold-email
- https://warminboxes.com/dmarc-checker
