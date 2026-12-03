# Should my first cold email contain my website, calendar link, case study or Loom link?

**Note:** note:q38-links-in-first-email (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** campaign-copy
**Page:** https://warminboxes.com/blog/when-to-add-link-cold-email
**Research:** https://warminboxes.com/research/surbl-blocklist-study

Prefer no links in the first message and ask for a reply. Every extra URL is another reputation and content variable. Move links later, once the recipient has engaged. Heavily personalised video is a separate operating model.

Default first email: plain text, short, no links, and a reply as the only ask.

A link in cold email is an uphill battle: on both Google and Microsoft, links from a sender the recipient has never written to can bring up a warning beside the message, so the email starts out looking less trustworthy before anyone reads it.

If the person wants links anyway, inspect them: the linked domain, redirects, tracking, and SURBL status (WarmInboxes' Email Link & Pixel Scanner: analyze_email_html, Tracking Domain Checker: check_tracking_domain, SURBL Checker: check_surbl).

- Email 1: no link.
- The follow-up (email 2): one link can be defensible if it is genuinely valuable, bare, and on a reputable domain.
- After a reply: links are free.

Heavily personalised video or link campaigns can work, but they run on a different model: see the next question.

If clicks on a later link matter, a custom tracking domain is the one good use for a tracker; never a shared platform host, and never one whose main domain is on SURBL, which makes tracked links bounce heavily.

## Do not

- Do not put a link in the first email.
- Do not track links on a shared host or a SURBL-listed domain.

## Sources

- https://warminboxes.com/blog/when-to-add-link-cold-email
- https://warminboxes.com/blog/plain-text-url-vs-hyperlink-cold-email
