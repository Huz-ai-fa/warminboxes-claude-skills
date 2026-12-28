---
name: launch-check
description: Go or no-go check before a cold email campaign starts - sending mailboxes, domains, lead list and first email together, with a fix for each problem. Use when someone is about to launch, asks whether a campaign is ready to send, or wants a pre-send review.
---

# Launch check

One answer, go or hold, from the four things that decide a launch. Run what the
person's accounts and material allow, and say what was left out.

## 1. Mailboxes

With Deliverability Monitor connected, `prelaunch_check` with the sending
mailboxes, lead count, daily target, subject and body. Use `safe_to_send` for a
mailbox it questions. Without it, mark mailbox health as not checked.

## 2. Domains

`check_deliverability` and `check_bulk_sender_requirements` for each sending
domain. Add `check_tracking_domain` if the emails track clicks.

## 3. List

`audit_campaign` takes the lead file and the sequence together. Use
`check_suppression` against their opt-out list, and `segment_esp` to see the
Google and Microsoft split. If the list was never verified, that is a finding:
`plan_verification_waterfall` shows how to do it.

If it was bought or scraped, ask why these people would expect the email, and
say that some countries require consent first.

## 4. Email

`analyze_cold_email` for the first step and `expand_spintax` if it has variants.
Confirm it says who is writing and how to opt out; `generate_unsubscribe` writes
the line and header if not.

## Decide

- **Hold** when authentication is missing, a sending mailbox is not safe to
  send, there is no way to opt out, or opted-out people are still on the list.
- **Go, with fixes** when the problems are worth fixing but stop nothing.
- **Go** when what ran came back clean.

Go means nothing checked is broken. It does not promise inbox placement.
Nothing here starts, pauses or sends a campaign: the person does that in their
sequencer.

## Close

Go or hold, then a table: area, result, fix. List anything not checked.
