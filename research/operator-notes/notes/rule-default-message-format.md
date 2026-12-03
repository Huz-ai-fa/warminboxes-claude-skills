# The default cold email: short, text-first, no images, no links where possible

**Note:** note:rule-default-message-format (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** campaign-copy
**Page:** https://warminboxes.com/blog/when-to-add-link-cold-email

Cold email should look like ordinary business correspondence: short, text-first, no images, no links where possible, a reply-based ask and a plain text signature. Links, images and rich media are exceptions with a cost, not the default.

The default, for every first cold email:

- short;
- text-first, with only the minimal HTML an email client adds;
- no images, logo banners or image signatures;
- no links where possible, and no tracking pixel;
- a reply-based ask ("worth a quick chat?"), not a click;
- a plain text signature.

The goal is to read like a person writing to a person, not a newsletter. Every link, image or tracker is another thing a filter scores and another domain whose reputation the message carries.

**Links are an exception.** They can be justified for deep personalisation, a personalised video, high-value account-based outreach, material the person asked for, or after they reply. When a link is used: check the linked domain and its redirects, check it on SURBL (WarmInboxes' SURBL Checker: check_surbl), check any tracking (WarmInboxes' Tracking Domain Checker: check_tracking_domain), and keep volume lower. After a reply, links cost nothing.

## Do not

- Do not send cold email like a newsletter.
- Do not add images, links or a tracking pixel to a first email.

## Sources

- https://warminboxes.com/blog/when-to-add-link-cold-email
- https://warminboxes.com/blog/plain-text-url-vs-hyperlink-cold-email
- https://warminboxes.com/blog/cold-email-open-tracking
