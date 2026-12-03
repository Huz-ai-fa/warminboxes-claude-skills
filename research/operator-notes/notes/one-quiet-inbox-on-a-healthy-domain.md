# One quiet inbox on a healthy domain: recreate it, don't cancel it

**Note:** note:one-quiet-inbox-on-a-healthy-domain (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** degraded
**Page:** https://warminboxes.com/blog/one-inbox-on-domain-not-getting-replies

When most inboxes on a domain get replies and one does not, the domain is healthy and the problem is that mailbox. Recreate it under a different name and warm it, rather than cancelling it.

Receivers judge cold email mostly at the domain: every inbox on it shares its DKIM key, SPF, DMARC and From domain. So the split between a domain's inboxes says where a problem lives. With 3 inboxes on a domain:

- **All replying:** healthy. Change nothing.
- **Most replying, one silent:** a problem with that mailbox. The domain is fine.
- **One replying, most silent:** a problem with the domain or its provider (see the note on failing domains).
- **None replying:** if every domain dropped at once, it is the list, copy or volume, not the infrastructure.

## First, make sure the silence is real

At a 2% reply rate, a mailbox with nothing wrong gets no replies at all from 100 sends about one time in eight. At 15 a day that is a week. Compare like with like: similar sends, the same campaign and list slice, the mailbox still connected, replies not landing in another inbox.

## Why one mailbox goes quiet

Spam reports concentrated on that sender's slice of the list; an account restriction (a suspended Google Workspace user, a "daily user sending limit exceeded" 550 5.4.5 bounce, or Microsoft's restricted-sender list with "550 5.1.8 Access denied, bad outbound sender"); or its mail being filtered on its own. Nobody outside the receiver can see a per-mailbox reputation, so confirm with a placement test from that mailbox against a healthy sibling at burnedinbox.com, and the account status in the admin console.

## What to do

Recreate it as a new mailbox under a different name and warm it before it takes campaign volume. Not a rename: a renamed Google Workspace user keeps the same account, its history and its old address as an alias. Do not push the healthy inboxes above their cap to cover the gap.

Cancellation in the WarmInboxes app is by domain: a domain is cancelled together with all of its inboxes, and a single inbox on a domain is not cancelled on its own.

## Do not

- Do not cancel the domain because one inbox on it is quiet.
- Do not blame the domain while its other inboxes reply normally.

## Sources

- https://warminboxes.com/blog/one-inbox-on-domain-not-getting-replies
- https://warminboxes.com/research/google-sender-reputation
