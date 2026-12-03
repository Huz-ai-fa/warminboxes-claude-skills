# I have a new list, new copy or a new offer. How do I test it without burning good infrastructure?

**Note:** note:q50-test-without-burning (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** campaign-copy, list-data
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Start every meaningful new variable at 5 cold sends per inbox a day, then 10, then 15, only while it stays healthy, and only then scale wider. Audit the list and copy, check links and tracking, confirm authentication and split the list by provider before launch.

## What counts as a new variable

New copy, a new list, a new ICP, a new offer, a new sequence, a new link strategy, a new recipient provider segment.

## Before launch

Audit the list (WarmInboxes' CSV List Cleaner: clean_csv, Email Verifier: verify_email) and the copy (WarmInboxes' Spam Checker: analyze_cold_email), check links and tracking (WarmInboxes' Tracking Domain Checker: check_tracking_domain), confirm authentication, split the list by provider (WarmInboxes' ESP Segmenter: segment_esp), and run the campaign through WarmInboxes' Pre-Send Checker (audit_campaign). Then send the real email at least three times to your own or a colleague's workspace on the recipients' provider: if most land in spam, fix that before any prospect sees it.

## The ramp

5, then 10, then 15 cold sends per inbox a day, each step only while replies and bounces hold. Only then scale wider.

A warm mailbox does not make an untested campaign safe. The cheapest time to find bad data or bad copy is at 5 sends a day, not after it has touched every sending domain.

## Do not

- Do not launch a new variable at full volume across the fleet.
- Do not treat a warm mailbox as proof an untested campaign is safe.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/pre-send-checker
