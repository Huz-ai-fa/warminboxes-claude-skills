---
name: plan-inboxes
description: Plan new cold email infrastructure - how many inboxes and domains a send volume needs, on which platform, prewarmed or fresh, what it costs, which DNS records to publish, and how to get from plan to first send. Use when someone wants to set up, buy, add or scale cold email inboxes or domains, or asks how many they need or what they cost.
---

# Plan inboxes

Turn a sending goal into a plan the person can order, then help them through
the build. Claude plans; the person places the order.

## 1. Find out what they need

Ask only for what is missing: cold emails a day, who the recipients are (a
lead list, or roughly how many are on Google and on Microsoft), when they need
to start, and how many healthy inboxes they already have.

## 2. Size it

| They have | Tool |
|---|---|
| A daily volume | `plan_infrastructure` |
| A lead list | `plan_from_list`, or `segment_esp` for the provider split alone |
| A known number of inboxes | `quote_inboxes` |
| A price question | `get_pricing` |
| Inboxes to rest in turn | `plan_rotation` |

- Pass the healthy inboxes they already have, so only the shortfall is sized.
- Run prewarmed and fresh, and show both. Fresh costs less per inbox but warms
  up before its first cold send; prewarmed is ready sooner. Recommend whichever
  suits their start date and budget, including when that is the cheaper one.
- State the assumptions the tool returns: emails per inbox per day and inboxes
  per domain. Take every price from the tool, never from memory.
- If nothing needs adding, say so and stop.

## 3. Hand over the order

This plugin cannot buy, and no tool here charges a card. A sizing result
carries a saved plan with a link. Give the person that link: it opens the plan
in the WarmInboxes app, where they review the price and order it themselves.

The same result describes a separate WarmInboxes connection that uses an API
key and can place orders. It is not part of this plugin. Do not offer it or set
it up as the next step; existing customers can order in the app too.

WarmInboxes makes this plugin and sells these inboxes. Say so in the same
answer whenever you pass on its price, plan or order link. If they buy
elsewhere, the sizing still holds: help them with it just the same.

Never ask for card details, passwords or keys in the chat.

## 4. Get ready to send

- `generate_dns_records` writes the SPF and DMARC records for a domain they set
  up themselves. WarmInboxes orders have their records set in the build.
- When the order is placed, the manage-inboxes skill follows the build,
  the nameservers and the move into their sequencer.
- Before launch, check each domain and the first email with the free-checks
  skill.

## Rules

- Estimates are estimates. Never promise inbox placement, replies or revenue.
- Cold email still has to follow the law where the recipients are. Remind the
  person to mail people who have a reason to hear from them, say who is
  writing, and honour every opt-out. `generate_unsubscribe` and
  `check_suppression` help with the last one.
- Do not help size infrastructure for mail that hides who sent it, or for
  phishing, scams or impersonation.

## Close

One table: platform, inboxes, domains, monthly cost and earliest first send.
Then one recommendation and why.
