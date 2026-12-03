# My sending domains look clean. Could my tracking domain be the problem?

**Note:** note:q15-tracking-domain-spam (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** fixable
**Page:** https://warminboxes.com/blog/custom-tracking-domain-vs-no-tracking
**Research:** https://warminboxes.com/research/surbl-blocklist-study

Yes: the tracker is in every message, so a listed or abused one drags down clean mail, and a SURBL-listed main domain makes tracked links bounce. Mostly, turn open tracking off: it is what a tracker is mainly for, and we see it act as a strong fingerprint. Keep one only for click tracking.

## Check

The tracking domain's DNS and CNAME, its SSL certificate, SURBL and other listings, whether it is a shared platform host or a custom one, and whether it is related to the sending domain.

## What to do

A bad tracking domain contaminates otherwise clean mail because its hostname appears in the message. If it is listed, shared or abused, remove tracking or replace the tracker. That is far cheaper than new inboxes, which would carry the same tracker.

## Do you need a tracking domain at all?

Mostly not. Its main use is open tracking, and we do not recommend tracking opens: in our fleets the pixel and its tracking host act as a strong fingerprint, and the opens it reports are unreliable anyway. Turn open tracking off.

It is useful for one thing: tracking link clicks, if the campaign carries a link and the clicks matter to you. Then use a custom tracking domain, never a shared platform host.

## When the main domain is on SURBL

A custom tracking domain is usually a subdomain of the sending or main domain. If that main domain is listed on SURBL, every tracked link carries the listed name, and the mail bounces heavily however clean the sending setup is. WarmInboxes' SURBL Checker (check_surbl) on the main domain comes before anything else.

## Do not

- Do not buy new inboxes while a bad tracker is in every message; they would carry it too.
- Do not keep a tracking domain for opens.
- Do not track links on a subdomain of a SURBL-listed main domain.

## Sources

- https://warminboxes.com/blog/custom-tracking-domain-vs-no-tracking
- https://warminboxes.com/tracking-domain-checker
