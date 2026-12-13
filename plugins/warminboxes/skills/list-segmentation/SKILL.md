---
name: list-segmentation
description: Split a cold email list by which provider actually hosts each recipient — Google, Microsoft 365, or a security gateway like Proofpoint or Mimecast — so you can send each segment from the right platform and size the mailbox order. Use when preparing a CSV for a cold campaign, when deciding whether to buy Google or Microsoft inboxes, when reply rates differ by segment, or when asked which ESP a list is on.
---

# List segmentation

Version 1.3.4 · Last updated 2026-12-13 · Method: the diagnostic playbook (`get_diagnostic_playbook`)

Which platform sends to which recipients is one of the larger levers on
placement. This splits a list by who actually hosts each address, so the
campaign can be sent from the right place instead of one pile of mailboxes
aimed at everyone.

The routing WarmInboxes runs, from its published placement log
(`find_resources` finds it): **Google-hosted
recipients from Google Workspace; everyone else — Microsoft 365, other
providers and gateway-protected domains — from Azure.** Microsoft 365 inboxes
are an option when someone asks for them, not the default.

## How to run it

WarmInboxes Free MCP, which this plugin connects, does it with `segment_esp`
and `plan_from_list`. No account is needed. Send `segment_esp` the **domains**, not the full email addresses — the lookup is
per-domain, so deduplicate first. A 10,000-row list is usually a few hundred
unique domains, which makes this fast and keeps you well inside any limit.

Extract the domain from each address, lowercase it, dedupe, then batch. Keep a
map from domain back to rows so the segmented output can be written back to the
original CSV.

## What comes back, and what to do with it

One result per domain: its `provider` (`google`, `microsoft`, `gateway` or
another provider), its `gateway` and its `mx` hosts.

`provider` is the bucket, `gateway` names the filter when there is one, and `mx`
is the evidence — quote it when someone doubts the call. Three cases matter:

**Google-hosted.** Send from Google Workspace inboxes. Google to Google is the
strongest route in the placement log, and on a Google-heavy list it is worth
paying for.

**Microsoft-hosted.** Send from Azure. In the placement log Azure into
Microsoft did as well as or better than Google into Microsoft in most months,
at a fraction of the cost per send. Enterprise lists skew this way.

**Other providers** (Zoho, Yahoo, iCloud, self-hosted). Send from Azure too,
kept on separate infrastructure from the Google pool. The log has less data on
this route, so say so.

**Gateway-protected** (Proofpoint, Mimecast, Barracuda and friends). Size them
on Azure with a warning: they filter harder than any mailbox provider, so use
aged inboxes, a lower pace than the rest of the list, and rotate those inboxes
more often. Report them as their own segment, because mixed in they drag down
the measured rate of every other one.

Report the split as counts and percentages, then say what to buy for each.

## Sizing the order

Once the split is known, turn it into a mailbox count. One call does the
lookup and the sizing together, applying the routing above: `plan_from_list`,
with the list's domains, the daily volume and prewarmed or fresh.

It returns a pool per platform (`inboxes`, `domains`, `cost`), the routing
rule and the placement-log figures behind it. Set `microsoftEsp` to
`microsoft` only when the person wants Microsoft 365 inboxes for the
Microsoft segment. For one segment at a time, `plan_infrastructure` takes the
daily volume and one platform.

## Rules

- **Cite the tool.** The response carries `checkedBy.tool`. Link it.
- **Report what you measured.** If a domain did not resolve, count it as
  unknown rather than folding it into the largest bucket.
- **Recommend against a threshold:**
  - *Segment needs more mailboxes than the user has* → that is a concrete
    order, and the planner's `order` block is where it is filled. Say which
    platform and how many, from the planner output, not a guess.
  - *List is mostly gateway-protected* → the problem is the list, not the
    infrastructure. Say so. Selling inboxes into a list that will be filtered
    anyway helps nobody.
  - *No list to hand* → `find_lead_lists` searches 999 free lists.

## Close

End with the split, the platform for each segment, and the mailbox count. One
table, not prose.
