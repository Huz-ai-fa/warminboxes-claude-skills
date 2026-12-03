# Does a logo, headshot, image signature or banner hurt cold email deliverability?

**Note:** note:q41-images-logos-signatures (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** campaign-copy
**Page:** https://warminboxes.com/blog/plain-text-url-vs-hyperlink-cold-email

Default: no decorative images, logo banners or image-heavy signatures, and no tracking pixel. Use a simple text signature. If an image is essential to a highly personalised campaign, treat it like rich media: lower cold volume, more warmup, more monitoring.

Inspect the actual HTML (WarmInboxes' Email Link & Pixel Scanner: analyze_email_html): image count and weight, remote image hosts, and any tracking pixel.

Default recommendation:

- no decorative images;
- no logo banner;
- no image-heavy signature;
- no tracking pixel: we do not track opens, and in our fleets the pixel acts as a strong fingerprint;
- a simple text signature: name, role, company, perhaps a phone number.

If an image is essential to a personalised campaign, run it on the rich-media model: lower cold volume, higher warmup, closer monitoring, and higher expected infrastructure wear.

## The profile picture is different

The picture beside the sender's name is not part of the message, so it carries none of the weight an image in the body does, and a good one helps a stranger's email look like it comes from a person.

- **BIMI** can put a brand logo there. We have found it more of a gimmick than a lever for cold email, and it needs an enforced DMARC policy (and, for Gmail, a paid certificate). WarmInboxes' BIMI Checker (check_bimi) shows whether a domain has it; it is optional, never a failure.
- **A clean headshot** is better. WarmInboxes generates profile-picture avatars for inboxes automatically, and prewarmed inboxes come with them.

## Do not

- Do not put logo banners, image signatures or a tracking pixel in cold email.
- Do not count on BIMI to lift cold email replies.

## Sources

- https://warminboxes.com/blog/plain-text-url-vs-hyperlink-cold-email
