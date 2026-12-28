---
name: recover-domain
description: Decide what to do about a cold email domain that looks burned - gather the evidence, try the free fixes, rest it, or swap it out of a WarmInboxes order. Use when someone says a domain is burned, blocklisted or dead, or asks whether to replace, rest or recover it.
---

# Recover a domain

Replacing a domain is the last step, not the first. A record, list or copy
problem follows the person to the new domain unchanged.

## 1. Gather evidence

| Evidence | Tool |
|---|---|
| Live grade and reply rate against its own normal | `diagnose` |
| Whether everyone dipped at the same time | `get_cold_email_pulse` |
| Records and overall setup | `check_deliverability` |
| Blocklists | `check_blacklist`, `check_surbl` |
| What receivers said | `analyze_bounces` |

The first two need Deliverability Monitor. Without it, use the others and say
that live sending data was not checked.

## 2. Reach a verdict

- **Not the domain:** a provider-wide dip, a bad list or weak copy. Say which,
  and leave the domain alone.
- **Fixable:** missing or wrong records, too much volume, one bad mailbox.
- **Resting:** real damage, but recent. Stop cold sending, keep warmup on, and
  check again in a week or two.
- **Burned:** several signals agree and rest has not helped. One blocklist hit
  or one bad day is never enough.

## 3. Act on it

For fixable, give the exact record or setting. `generate_dns_records` writes SPF
and DMARC when they are missing.

For burned, on a WarmInboxes order:

1. Find the order with `list_orders` and `get_order_details`.
2. Tell the person which domain would go and that its inboxes go with it.
   Wait for a clear yes.
3. `request_change` with the kind for a domain swap. It sends a request to the
   WarmInboxes team, who carry it out. Say it is requested, not done.
4. Follow it with `list_requests`.

For a domain bought elsewhere, tell them to replace it with their own provider.
If they ask about buying from WarmInboxes, use the plan-inboxes skill and say
that WarmInboxes makes this plugin.

## 4. Stop it happening again

Name the cause found in step 1 and the one habit that prevents it: lower volume
per inbox, a verified list, or inboxes resting in turn with `plan_rotation`.

## Close

The verdict, the evidence for it, and the next step with a date to check again.
