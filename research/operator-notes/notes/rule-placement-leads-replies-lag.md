# Placement tests lead, reply rates lag: test before the replies fall

**Note:** note:rule-placement-leads-replies-lag (WI-NOTES-2026)
**Updated:** 2026-11-11
**Evidence:** WarmInboxes operating rule from running fleets; Something WarmInboxes sees running fleets, not measured in a published study
**Confidence:** high
**Outcomes:** healthy, degraded, campaign-copy, unclear
**Page:** https://warminboxes.com/blog/cold-email-deliverability-monitoring

A placement test run properly is the leading indicator; the reply rate lags. On a 2-email drip across 2 days replies can't be read for 48 hours, and if the domain or copy has gone bad everything sent meanwhile went to spam. Test to steer, confirm with replies.

Reply rate is the truth about deliverability, but it arrives late. On a 2-email drip across 2 days, the shortest sequence anyone runs, nothing can be read off replies for at least 48 hours. If the domain's reputation has slipped or the copy has been fingerprinted, every email sent in those 48 hours goes to spam, and each one tells the provider that recipients ignore the sender. Steering by the reply rate alone is how domains burn in weeks.

A placement test is readable in minutes, and it catches two things before replies do:

- **A bad domain reputation.** Google judges cold email largely at the sending domain: every inbox on it shares its DKIM key, SPF, DMARC and From domain. A test from one inbox reads the whole domain.
- **Fingerprinted copy.** A message sent again and again gets filtered wherever it comes from. The real campaign copy landing in spam while fresh copy from the same inbox lands in the inbox says the copy is burning, not the domain.

One test is noise, so make it a leading indicator: send from the real inbox with the real copy (spintax rendered), at least three times, to mailboxes on the prospects' provider, before every launch and new variable, weekly on active domains and after any change, and compare with that domain's own past results (the note on best-of-three testing). WarmInboxes' free placement test is at burnedinbox.com (burned_inbox_guidance).

When most of three land in spam: cold sending on that inbox to zero, warmup only, test again; if it lands, ramp back at 5, then 10, then 15 cold a day while replies hold. Try fresh copy before blaming the domain. The reply rate keeps the last word: a test that says inbox while replies fall points at the list, offer or copy being weak rather than filtered; when test and replies agree, act at once.

## Claims

- [operator_rule] Steer by placement tests run best of three on the real inbox and copy, before launch, weekly and after any change, and judge by the reply rate against its own baseline.
- [operator_rule] On a 2-email drip across 2 days the reply rate cannot be read for at least 48 hours; that is arithmetic on the sequence, not a measured figure.
- [operator_observation] Placement tests catch a slipping domain reputation and fingerprinted copy before the reply rate moves. Fingerprinting of repeated copy is our read of a pattern we see running fleets; Google and Microsoft do not publish how their filters work.

## Do not

- Do not hold off on a placement test until the reply rate falls.
- Do not act on a single placement test; best of three, on the prospects' provider.
- Do not retire a domain on a test result alone; try fresh copy and confirm with the reply rate first.
- Do not present a placement test as a measure of what real prospects see; it is the early warning, replies are the verdict.

## Sources

- https://warminboxes.com/blog/cold-email-deliverability-monitoring
- https://warminboxes.com/playbooks/stop-burning-cold-email-inboxes
- https://warminboxes.com/blog/inbox-placement-tests-disagree
