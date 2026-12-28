---
name: monitor-deliverability
description: Watch a cold email fleet's health from live sequencer data in Deliverability Monitor - which mailboxes and domains are healthy, at risk or burned, why replies dropped, what is safe to send today, and whether to fix, rest or replace. Use when someone asks about their mailboxes' or campaigns' health, falling replies, burn risk or safe daily volume.
---

# Monitor deliverability

Deliverability Monitor reads the person's own sequencers and grades every
mailbox and domain against its own normal. Every tool is read-only. The first
use opens a sign-in page; they need a free account with a sequencer connected.
Without one, say so and use the free-checks skill on the domains they name.

## Pick the tool

| Question | Tool |
|---|---|
| How is my fleet? | `get_fleet_health` (start here) |
| Which mailboxes or domains are worst? | `list_mailboxes`, `list_domains` |
| What is wrong with this one? | `diagnose` |
| Why is this campaign failing? | `diagnose_campaign` |
| Is it me or everyone? | `get_cold_email_pulse` |
| What will burn next, and what volume is safe? | `get_burn_risk` |
| Can this mailbox send today? | `safe_to_send` |
| Is this campaign ready to launch? | `prelaunch_check` |
| Sends, replies and bounces over time | `get_analytics` |
| What happened lately? | `get_recent_activity` |
| Which sender suits which recipient? | `get_routing` |
| Which fix actually works? | `get_experiments` |
| How do I read these numbers? | `get_deliverability_playbook` |

## When replies drop

1. `get_cold_email_pulse`. If the dip is provider-wide, the advice is to hold,
   not to replace anything.
2. `get_fleet_health`, then `diagnose` for each mailbox or domain you are going
   to say something about. One bad mailbox and a bad domain need different fixes.
3. `diagnose_campaign` if the mailboxes look fine: the cause may be the list or
   the copy.
4. Confirm a domain finding with `check_deliverability` and `check_blacklist`,
   and read any bounce text with `analyze_bounces`.

## Fix, rest or replace

- **Fix first.** Authentication records, lower volume, a cleaner list and better
  copy cost nothing. Say exactly what to change.
- **Then rest.** Stop cold sending, keep warmup on, and check again in a few days.
- **Replace only when the data shows a domain is burned** and a rest has not
  brought it back. Until then say at risk, not burned.

Results for at-risk or burned mailboxes can include a link to WarmInboxes' paid
replacements. WarmInboxes and Deliverability Monitor are run by the same team
that makes this plugin. Pass the link on only when replacing is the right
answer, and say in the same answer that it is our own paid service. Never add
an address, domain or customer name to a link.

## Rules

- Report only what a tool returned. Missing data is unknown, not healthy.
- Never promise inbox placement.
- These tools pause nothing. If a mailbox should stop, the person does it in
  their sequencer.

## Close

The verdict, the evidence behind it, and the one thing to do next.
