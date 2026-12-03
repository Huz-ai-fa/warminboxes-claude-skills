# Replies stopped after a strong first few days: the recovery protocol

**Note:** note:replies-stopped-after-a-strong-start (WI-NOTES-2026)
**Updated:** 2026-11-05
**Evidence:** WarmInboxes operating rule from running fleets
**Confidence:** high
**Outcomes:** healthy, fixable, degraded, campaign-copy
**Page:** https://warminboxes.com/blog/cold-email-operator-playbook

Rule out authentication, reputation, tracking and bounces first, and get the before-and-after numbers. If only replies fell on healthy senders that were working before, it is most often the copy being recognised: heavy spintax at 5 cold a day with 40 warmup, then ramp.

The pattern: a campaign gets great reply rates for its first few days, about five, then the replies stop.

## Step 1: rule out the stronger causes

1. **Authentication** on every sending domain (WarmInboxes' Email Authentication Checker: check_email_authentication). A broken record is the cheapest cause and fixes in minutes.
2. **Reputation, blocklists and the tracking domain** (WarmInboxes' Domain Reputation Checker: check_domain_reputation, Blacklist Checker: check_blacklist, Tracking Domain Checker: check_tracking_domain).
3. **The numbers.** Ask for the reply rate and bounce rate before and after the drop, which inboxes and campaigns, and whether Gmail or Microsoft recipients. Never invent a baseline.
4. **Bounces.** If they spiked, classify them (WarmInboxes' Bounce Analyzer: analyze_bounces). A sender-side spike means a full rest, not a slower send; a bad list means pausing and cleaning it.
5. **Changes.** A new list, copy, offer, links or volume around the drop explains more drops than anything below.

## Step 2: if the infrastructure is healthy and only replies fell

It was working before and is not now, on the same senders: in our experience the most common cause is the recipients' providers recognising the same message sent to many people (fingerprinting). Say that it is our read of the pattern, since the providers do not publish how they filter, and run the protocol.

The test:

1. **Spintax the copy heavily.** Vary every sentence, not just the greeting. WarmInboxes' Spintax Tester (expand_spintax) shows how many variations a template really has.
2. **Drop to 5 cold emails per inbox per day** and **raise warmup to 40 a day.**
3. **Hold it for 5 days** and compare the reply rate with the baseline.

## Step 3: read the result

- **Replies improve:** the copy was the likely cause. Ramp back up, 5, then 10, then 15 per inbox a day, each step only while replies hold.
- **Replies do not improve,** and these senders keep underperforming their siblings: they are degraded. A full rest of about one to two weeks is a reasonable attempt and may still fail; replacing can be the better call when the campaign is urgent. Cancellation is by domain.
- Restarting on new infrastructure: heavily spintaxed copy from the first send, starting at 5 a day and ramping as replies hold.

## Always

- The daily cap is for cold email; warmup runs on top of it, at least 2 warmup emails for every cold one (1:2), and 1:3 is the best ratio we have seen. Keep a Google inbox under 50 emails a day in total, cold and warmup together: past that, Google starts refusing sends with daily-limit errors. At 15 cold a day, 1:2 puts an inbox at 45; the 1:3 ideal fits at 12 cold or fewer.
- **Rotate.** Run batches of inboxes between resting (warmup, with follow-ups still going out but no new first-touch cold mail) and actively sending.
- **Replacements:** prewarmed inboxes send from the day they land, delivered within 48 to 72 hours of payment. Fresh inboxes cost less and are warmed for 14 to 21 days first.

## Do not

- Do not keep sending at full volume while replies are down.
- Do not replace inboxes before the recovery protocol has run.
- Do not name fingerprinting before the infrastructure checks pass.

## Sources

- https://warminboxes.com/blog/cold-email-operator-playbook
- https://warminboxes.com/blog/spintax-vs-ai-copy-cold-email
- https://warminboxes.com/spintax-tester
- https://warminboxes.com/deliverability-checker
- https://warminboxes.com/blog/cold-email-inbox-rotation-system
