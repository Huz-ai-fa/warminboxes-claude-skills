# Opt-outs: reply-based for ordinary low-volume cold email, one-click where the rules require it

**Note:** note:rule-reply-opt-out (WI-NOTES-2026)
**Updated:** 2026-11-06
**Evidence:** A mailbox provider or legal requirement; Working hypothesis, not proven
**Confidence:** medium
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/one-click-unsubscribe-vs-reply-opt-out

Our preference for ordinary, personalised B2B cold email under the bulk thresholds is a reply-based opt-out ('reply no and I won't follow up'). It is a preference, not legal advice: bulk senders to Gmail or Yahoo need one-click unsubscribe, and local law can require more.

**Operator preference.** For ordinary, low-volume, person-to-person-style B2B cold email, we prefer a reply-based opt-out, for example: "If this isn't relevant, just reply no and I won't follow up." It keeps the message text-first and link-free, gives a clear human opt-out, and creates a reply rather than a silent click. Honour every one, across every tool, with a global suppression list. Vary the word you ask for across sends ("reply no", "busy", "later", "not now") with spintax, so the opt-out line does not become a fixed phrase that fingerprints the copy.

**Obligations, which override the preference where they apply.**

- Google treats senders of roughly 5,000 or more messages a day to personal Gmail accounts as bulk senders, and their marketing or subscribed mail must support one-click unsubscribe (RFC 8058 headers). Yahoo requires one-click for promotional and marketing mail, and a body link alone does not satisfy it.
- CAN-SPAM applies to all commercial email: a working opt-out honoured within 10 days, a physical postal address, truthful headers.
- Local law can add more.

So before telling anyone to leave out one-click unsubscribe, check their jurisdiction, bulk-sender status, the providers they send to, and how the mail is classified (WarmInboxes' Bulk Sender Requirements Checker: check_bulk_sender_requirements, Header Analyzer: analyze_headers; Unsubscribe Generator, generate_unsubscribe, writes a compliant footer). Never turn the preference into universal legal advice.

That reply-based opt-outs send a better signal to filters than one-click links is a WarmInboxes hypothesis, not an established fact.

## Claims

- [provider_requirement] Google and Yahoo require one-click unsubscribe from bulk senders of marketing mail, and CAN-SPAM applies to all commercial email.
- [hypothesis] Reply-based opt-outs send a better signal to filters than one-click links.

## Do not

- Do not tell anyone to leave out one-click unsubscribe where it is required.
- Do not use the same opt-out word in every email.
- Do not present the reply opt-out as better for filters; that is a hypothesis.

## Sources

- https://warminboxes.com/blog/one-click-unsubscribe-vs-reply-opt-out
- https://warminboxes.com/blog/google-5000-email-rule-subdomains
- https://warminboxes.com/blog/can-spam-b2b-physical-address
