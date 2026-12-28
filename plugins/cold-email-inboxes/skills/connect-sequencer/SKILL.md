---
name: connect-sequencer
description: Move finished WarmInboxes inboxes into Instantly, Smartlead, PlusVibe or EmailBison, confirm every one connected, and switch on monitoring. Use when a WarmInboxes customer asks to export, connect or upload their inboxes to a sequencer, or says inboxes are missing from it.
---

# Connect a sequencer

Take a built order into the person's own sequencer, and prove it arrived. This
needs their WarmInboxes sign-in.

## Steps

1. **Find the order.** `list_orders`, then `get_dashboard`. If domains are still
   being built, say how far they are. If they wait on nameservers, use
   `get_nameservers` and give the person the exact values to set.
2. **Check the login.** `list_sequencer_keys` shows which sequencers have one
   saved. If theirs is missing, ask them to save it in the WarmInboxes app under
   Settings, then come back. Never accept a login or key in the chat.
3. **Confirm.** Name the order, the number of inboxes, the sequencer and the
   workspace inside it. Wait for a clear yes.
4. **Export.** `export_to_sequencer`. It starts the work and returns at once.
5. **Follow it.** `list_exports` shows how many have connected and whether it
   finished. Report that count. Started is not finished.
6. **Offer monitoring.** If they want it, `set_order_monitors` turns on the
   reconnection and deliverability monitors for the order.

`set_order_sequencer` only records which sequencer an order uses. It moves no
inboxes, so never present it as an export.

## When inboxes are missing

- Read `list_exports` first. If one is still running, wait for it; do not start
  a second.
- If it failed, give the reason as written. A refused login is fixed by saving
  the right one in the app.
- If it finished and the count is short, name the gap and suggest writing to
  WarmInboxes support with the order. Do not guess at the cause.

## Close

Inboxes connected out of the total, on which order, and what is left.
