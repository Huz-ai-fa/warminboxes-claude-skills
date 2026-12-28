---
name: manage-inboxes
description: Work with the cold email inboxes, domains and orders in someone's own WarmInboxes account - build progress, nameservers, exports to a sequencer, folders, names, forwarding, billing history, and change or cancellation requests. Use when a WarmInboxes customer asks about their orders, inboxes, domains or invoices, or wants to change something about them.
---

# Manage inboxes

These tools act on the person's own WarmInboxes account. The first use opens a
sign-in page in their browser. Without an account, the free-checks and
plan-inboxes skills still work in full.

## Reading

Start with `list_orders`: every order tool takes an order's id from it.

| Question | Tool |
|---|---|
| How far along is my build? | `get_dashboard` |
| What is on this order? | `get_order_details`, `list_order_accounts` |
| Which nameservers do I set? | `get_nameservers` |
| Did my export finish? | `list_exports` |
| What did I pay, and what is next? | `get_billing` |
| How are my domains doing? | `get_deliverability` |
| What did I ask the team for? | `list_requests` |
| Is this order ending? | `get_cancellation_state` |
| Which folders and sequencer logins do I have? | `list_workspaces`, `list_sequencer_keys` |

In `get_deliverability`, figures count only where they are marked available.
Not available means not measured. Never report it as zero.

## Changing

Name the exact order, domains or inboxes before any change. If a name matches
more than one, ask.

**When the person has asked for it, do it:** `create_workspace`,
`rename_workspace`, `move_order_to_workspace`, `move_domain_to_workspace`,
`rename_order`, `set_order_sequencer`, `set_workspace_sequencer`,
`set_order_monitors`, `set_workspace_monitors`, and `rename_inboxes` for display
names only.

**Show what will change, then wait for a clear yes in this conversation:**

- `apply_forwarding`: run `preview_forwarding` first and show its result.
  Forwarding replaces whatever the domains had.
- `export_to_sequencer`: name the order, the number of inboxes, the sequencer
  and the workspace inside it. Follow it with `list_exports`; started is not
  finished.
- `rename_inboxes` when the address itself changes: the old address stops
  working in sign-ins and in the sequencer.
- `delete_workspace`: the domains and orders stay, the folder and its settings
  go.
- `request_change` to swap domains.
- `request_cancellation`: say that the inboxes are permanently deleted when it
  takes effect and cannot be recovered. This sends a request to the WarmInboxes
  team; it does not cancel on the spot, so never say it is cancelled.

A yes to one change is not a yes to the next.

## Limits

- Nothing here can buy, price or charge. New inboxes go through the
  plan-inboxes skill and are ordered by the person in the WarmInboxes app.
- Passwords, sign-in codes and sequencer logins are never shown here and must
  never be asked for in the chat. The person adds logins in the app's settings.
- When a tool refuses, pass on its reason. Do not try a different tool to get
  round it.

## Close

Say what changed, on which order, and what is still pending.
