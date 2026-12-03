# Does open tracking hurt cold email deliverability? Should I turn it off?

**Note:** note:q14-disable-open-tracking (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/cold-email-open-tracking

We run open tracking off across the whole fleet and optimise on replies, bounces and placement. If someone insists on it, use a clean custom tracking domain and treat opens as noisy.

Check whether the sender uses a shared tracking domain or a custom one (WarmInboxes' Tracking Domain Checker: check_tracking_domain), and what the HTML carries (WarmInboxes' Email Link & Pixel Scanner: analyze_email_html).

WarmInboxes runs open tracking off fleet-wide: the pixel and its tracking domain are something filters see, and in our fleets they act as a strong fingerprint; and the data is unreliable since privacy protection and scanners began opening mail. Optimise on replies, bounces and placement.

If the person needs opens anyway: a clean custom tracking domain, never a shared platform host, and the numbers read as a rough trend.

## Do not

- Do not track opens: in our fleets the pixel acts as a strong fingerprint.
- Do not use a shared platform tracking host.

## Sources

- https://warminboxes.com/blog/cold-email-open-tracking
- https://warminboxes.com/blog/custom-tracking-domain-vs-no-tracking
