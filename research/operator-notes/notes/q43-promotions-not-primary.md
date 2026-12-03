# My Gmail placement test says Promotions. Is that the same as spam?

**Note:** note:q43-promotions-not-primary (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** healthy, campaign-copy
**Page:** https://warminboxes.com/blog/inbox-placement-tests-disagree

No. Primary versus Promotions is Gmail's categorisation inside the inbox; inbox versus spam is the deliverability line. Do not replace infrastructure for a Promotions placement. Strip marketing-style formatting, links and images if the goal is person-to-person.

Explain the two boundaries:

- **Primary or Promotions:** how Gmail categorises mail that reached the inbox.
- **Inbox or Spam:** whether it was delivered to the inbox at all.

Then inspect what pushes mail towards Promotions: message format, links, images, commercial language, tracking (WarmInboxes' Email Link & Pixel Scanner: analyze_email_html, Spam Checker: analyze_cold_email).

Overly commercial copy is the usual culprit: an email that reads like an advert, with pricing, offers, urgency and calls to buy, gets categorised like one. Cold email should always try to be conversational, one person writing to another, with a reply as the ask.

To check whether it is a one-off, send the email at least three times to your own or a colleague's Gmail workspace: the majority decides.

Do not replace infrastructure because Gmail categorised a message as Promotions. If the goal is a person-to-person message, reduce the marketing-style formatting and links. Placement tests can also disagree with each other; one test is a reading, not a verdict.

## Do not

- Do not treat a Promotions placement as spam.
- Do not replace infrastructure over a Promotions placement.
- Do not write the email like an advert.

## Sources

- https://warminboxes.com/blog/inbox-placement-tests-disagree
- https://warminboxes.com/blog/plain-text-url-vs-hyperlink-cold-email
