# WarmInboxes Operator Notes: Rules for Running Cold Email Infrastructure

**ID:** WI-NOTES-2026
**DOI:** Not yet deposited. Cite the ID and the page.
**This version:** 2026-12-01
**Notes:** 90
**Licence:** CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
**Page:** https://warminboxes.com/blog/cold-email-deliverability-questions

90 operator rules from running cold email sending fleets: when to rest or replace a domain, how to read bounces and placement, what to change before blaming the infrastructure. Each note states what kind of evidence it rests on (a WarmInboxes study, an operating rule, a provider requirement, an observation or a hypothesis), how confident it is, and the wrong moves to avoid. They are the notes the WarmInboxes Free MCP serves to AI agents.

## Cite as

Huzayfa Majeed (2026). WarmInboxes Operator Notes: Rules for Running Cold Email Infrastructure. WarmInboxes. WI-NOTES-2026. https://warminboxes.com/blog/cold-email-deliverability-questions

Cite one note as: Huzayfa Majeed (2026). <note title>. WarmInboxes Operator Notes, WI-NOTES-2026, note:<id>.

## How to read a note

Every note opens with its evidence and confidence. A figure tagged with a study ID (WI-RESEARCH-*) was measured in that study, whose bundle sits beside this one; an operating rule is how WarmInboxes runs fleets, not a measurement. Every note ends with what not to do. Figures are filled from the same source the site's pages use, so a note and its page agree.

## Notes

| Note | Evidence | Confidence | Updated |
| --- | --- | --- | --- |
| [Azure tenants bouncing 5.7.237 or 5.7.708, or blocked, since late October 2026](notes/azure-5-7-237-tenant-restrictions.md) | dataset, operator_rule, operator_observation | medium | 2026-11-10 |
| [Bounce rates: when to watch, investigate and stop](notes/bounce-pause-rules.md) | operator_rule | high | 2026-11-05 |
| [Cancellation is by domain, never a single inbox](notes/cancellation-is-by-domain.md) | operator_rule | high | 2026-11-12 |
| [Choosing a TLD: .com first, then only TLDs no abuse source names](notes/choosing-a-tld.md) | dataset | high | 2026-11-05 |
| [Spread domains across registrars and client accounts](notes/domains-across-registrars.md) | operator_rule | medium | 2026-11-05 |
| [The daily cap is cold email; warmup runs on top, under about 50 a day per Google inbox](notes/google-daily-total-limit.md) | operator_rule, provider_requirement | high | 2026-11-06 |
| [Google's domain-reputation refusal: what it costs and when to retire](notes/google-reputation-refusal.md) | dataset | high | 2026-11-05 |
| [Inboxes per domain: two or three](notes/inboxes-per-domain.md) | operator_rule | high | 2026-11-15 |
| [Microsoft 365 inboxes: available, never the default](notes/microsoft-365-only-on-request.md) | operator_rule, dataset | high | 2026-11-11 |
| [Most inboxes on a domain failing: work the domain, then retire it or move it](notes/most-inboxes-on-a-domain-failing.md) | operator_rule | high | 2026-11-05 |
| [We do not guarantee deliverability; a refund is only for a licence never activated](notes/no-deliverability-guarantee.md) | operator_rule | high | 2026-12-01 |
| [Connect mailboxes over OAuth, and plan for reconnects](notes/oauth-for-connections.md) | operator_rule | medium | 2026-11-05 |
| [One quiet inbox on a healthy domain: recreate it, don't cancel it](notes/one-quiet-inbox-on-a-healthy-domain.md) | operator_rule | high | 2026-11-05 |
| [Open tracking off, everywhere](notes/open-tracking-off.md) | operator_rule | high | 2026-11-05 |
| [Every prewarmed inbox is placement-tested before delivery; fresh on your own domain is the ideal](notes/prewarmed-tested-fresh-ideal.md) | dataset, operator_rule | high | 2026-11-12 |
| [Prewarmed or fresh: launch on prewarmed, scale on fresh](notes/prewarmed-vs-fresh.md) | operator_rule | high | 2026-11-05 |
| [Can I get WarmInboxes for what I pay my current inbox vendor?](notes/price-match-current-vendor.md) | operator_rule | high | 2026-11-06 |
| [My cold emails got great replies for the first 5 days, then stopped. What happened?](notes/q01-replies-stopped-after-five-days.md) | operator_rule | high | 2026-11-05 |
| [SPF, DKIM and DMARC all pass. Why am I still landing in spam?](notes/q02-authentication-passes-still-spam.md) | operator_rule, dataset | high | 2026-11-06 |
| [My emails land in Gmail but Outlook puts them in junk. Why?](notes/q03-gmail-inbox-outlook-junk.md) | operator_rule, dataset | high | 2026-11-06 |
| [My warmup tool says 100% health, but cold emails to real prospects land in spam. How?](notes/q04-warmup-health-100-still-spam.md) | operator_rule | high | 2026-11-05 |
| [I send 15 cold and 30 warmup emails per inbox a day. Is that too much? Does warmup count?](notes/q05-do-warmup-emails-count.md) | operator_rule, provider_requirement | high | 2026-11-06 |
| [What is the safest number of cold emails per inbox per day?](notes/q06-safest-cold-emails-per-inbox.md) | operator_rule | high | 2026-11-15 |
| [I bought a new domain. How long do I warm it before sending cold email?](notes/q07-warm-fresh-domain-how-long.md) | operator_rule | high | 2026-11-05 |
| [My reply rate fell from about 2% to under 1%. Is my domain burned?](notes/q08-reply-rate-below-one-percent-burned.md) | operator_rule, dataset, operator_observation | high | 2026-11-06 |
| [My domain used to work and now performs badly. Should I rest it or replace it?](notes/q09-rest-or-replace-domain.md) | operator_rule | medium | 2026-11-05 |
| [Does inbox rotation actually help, or am I wasting money keeping half my inboxes resting?](notes/q10-does-rotation-help.md) | operator_rule | medium | 2026-11-10 |
| [My bounce rate jumped from under 1% to 4%. Should I pause everything?](notes/q11-bounce-rate-jumped.md) | operator_rule | high | 2026-11-05 |
| [I got a 550, 5.7.1, 421 or 4.7.x error. What does it mean and what do I do?](notes/q12-what-does-this-bounce-mean.md) | operator_rule, provider_requirement | high | 2026-11-06 |
| [My open rate is 60% or more but nobody replies. Is my copy bad?](notes/q13-high-opens-no-replies.md) | operator_rule | high | 2026-11-05 |
| [Does open tracking hurt cold email deliverability? Should I turn it off?](notes/q14-disable-open-tracking.md) | operator_rule | high | 2026-11-05 |
| [My sending domains look clean. Could my tracking domain be the problem?](notes/q15-tracking-domain-spam.md) | operator_rule | high | 2026-11-05 |
| [My domain is listed on SURBL. Do I need to throw it away?](notes/q16-surbl-listed-burned.md) | dataset, operator_rule | high | 2026-11-06 |
| [SPF exists but receivers show SPF PermError. What did I break?](notes/q17-spf-permerror.md) | provider_requirement | high | 2026-11-05 |
| [My DKIM records are there but emails still show DKIM fail. Why?](notes/q18-dkim-exists-still-fails.md) | provider_requirement | high | 2026-11-05 |
| [My DMARC policy is p=none. Is that why I am going to spam?](notes/q19-dmarc-p-none-bad.md) | provider_requirement, operator_rule, operator_observation | high | 2026-11-06 |
| [Should I send cold email from mail.company.com or buy separate domains?](notes/q20-subdomain-or-separate-domain.md) | operator_rule | high | 2026-11-05 |
| [Is 1, 2, 3 or 5 inboxes per sending domain best?](notes/q21-inboxes-per-domain.md) | operator_rule | high | 2026-11-05 |
| [I need to send 500, 1,000 or 3,000 cold emails a day. How much infrastructure do I need?](notes/q22-infrastructure-for-volume.md) | operator_rule | high | 2026-11-05 |
| [Is Google Workspace or Microsoft 365 better for cold email?](notes/q23-google-or-microsoft-inboxes.md) | dataset, operator_rule | high | 2026-11-06 |
| [60% of my prospects are on Microsoft. Should I change my sending infrastructure?](notes/q24-microsoft-heavy-list.md) | dataset, operator_rule | high | 2026-11-06 |
| [My infrastructure gets worse every few weeks. Could my lead list be burning it?](notes/q25-is-my-list-burning-domains.md) | operator_rule | high | 2026-11-05 |
| [Apollo says these emails are verified. Can I send them straight into a cold campaign?](notes/q26-apollo-verified-reverify.md) | operator_rule | high | 2026-11-05 |
| [Half my list is catch-all. Should I send to them or remove them?](notes/q27-catch-all-addresses.md) | operator_rule | high | 2026-11-05 |
| [Each new lead batch performs worse than the last. Is it my infrastructure or my targeting?](notes/q28-new-batches-perform-worse.md) | operator_rule | high | 2026-11-05 |
| [One campaign is dead but another on the same inboxes works. Are the inboxes burned?](notes/q29-one-campaign-dead-other-fine.md) | operator_rule | high | 2026-11-05 |
| [Everything looks right and I still get zero replies. What do I check next, in order?](notes/q30-everything-correct-zero-replies.md) | operator_rule | high | 2026-11-05 |
| [How many follow-ups should I send before I am just hurting deliverability?](notes/q31-how-many-follow-ups.md) | operator_rule | medium | 2026-11-05 |
| [Should I follow up after 1 day, 3 days, 5 days, or a week?](notes/q32-follow-up-spacing.md) | operator_rule | medium | 2026-11-05 |
| [I add 200 new leads a day but send 700 or more emails. Are follow-ups causing this?](notes/q33-follow-ups-inflate-volume.md) | operator_rule | high | 2026-11-05 |
| [Is a 1% reply rate good? What numbers should I actually care about?](notes/q34-which-numbers-to-aim-for.md) | operator_rule | high | 2026-11-05 |
| [My open rate went from 70% to 35%. Does that mean I am going to spam?](notes/q35-open-rate-dropped.md) | operator_rule | high | 2026-11-05 |
| [Is there a best time of day to send cold email?](notes/q36-best-time-to-send.md) | operator_rule | medium | 2026-11-05 |
| [Should I keep cold campaigns running on Saturday and Sunday?](notes/q37-weekend-sending.md) | operator_rule | medium | 2026-11-05 |
| [Should my first cold email contain my website, calendar link, case study or Loom link?](notes/q38-links-in-first-email.md) | operator_rule | high | 2026-11-05 |
| [We make a personalised video for every prospect. Can I include the link in the first email?](notes/q39-personalised-video-links.md) | operator_rule | medium | 2026-11-05 |
| [Should cold email be plain text or HTML?](notes/q40-plain-text-or-html.md) | operator_rule | high | 2026-11-05 |
| [Does a logo, headshot, image signature or banner hurt cold email deliverability?](notes/q41-images-logos-signatures.md) | operator_rule | high | 2026-11-05 |
| [Should I put an unsubscribe link in every cold email?](notes/q42-unsubscribe-link.md) | provider_requirement, operator_rule | high | 2026-11-06 |
| [My Gmail placement test says Promotions. Is that the same as spam?](notes/q43-promotions-not-primary.md) | operator_rule | high | 2026-11-05 |
| [Should I buy aged domains for cold email, or are fresh domains just as good?](notes/q44-aged-vs-fresh-domains.md) | operator_rule | medium | 2026-11-05 |
| [Which TLD should I buy for cold email: .com, .co, .info or .link?](notes/q45-which-tld.md) | dataset | high | 2026-11-05 |
| [What should happen if a prospect types my cold email domain into their browser?](notes/q46-sending-domain-website.md) | operator_rule | high | 2026-11-05 |
| [One of my Google or Microsoft mailboxes was suspended. Is my domain burned?](notes/q47-account-suspended.md) | operator_rule | high | 2026-11-05 |
| [Google Workspace, Microsoft 365, Azure or SMTP: what should I use for cold email?](notes/q48-which-stack.md) | operator_rule, dataset | high | 2026-11-15 |
| [My campaign works at 100 a day. How do I scale to 500 or 1,000 without burning everything?](notes/q49-scale-safely.md) | operator_rule | high | 2026-11-05 |
| [I have a new list, new copy or a new offer. How do I test it without burning good infrastructure?](notes/q50-test-without-burning.md) | operator_rule | high | 2026-11-05 |
| [Replies stopped after a strong first few days: the recovery protocol](notes/replies-stopped-after-a-strong-start.md) | operator_rule | high | 2026-11-05 |
| [Warm rotation: two batches of inboxes, swapped on a cycle set by your sequence](notes/rotation-pools.md) | operator_rule, operator_observation | medium | 2026-11-10 |
| [Route by recipient platform: Google from Google Workspace, everyone else from Azure](notes/route-by-recipient-platform.md) | dataset, operator_rule | high | 2026-11-06 |
| [Ask for the numbers: the agent cannot read campaign history yet](notes/rule-ask-for-baselines.md) | operator_rule | high | 2026-11-05 |
| [Test placement yourself, best of three, before changing anything](notes/rule-best-of-three-test.md) | operator_rule | high | 2026-11-05 |
| [A bounce spike from the sender side means a full rest, not a slower send](notes/rule-bounce-spike-full-rest.md) | operator_rule | high | 2026-11-05 |
| [The operator decision tree: how WarmInboxes works any cold email drop](notes/rule-decision-tree.md) | operator_rule | high | 2026-11-05 |
| [The default cold email: short, text-first, no images, no links where possible](notes/rule-default-message-format.md) | operator_rule | high | 2026-11-05 |
| [Say what is observed, and label what is a hypothesis](notes/rule-facts-vs-hypotheses.md) | operator_rule | high | 2026-11-05 |
| [New copy, list, offer or segment: start at 5 a day and ramp](notes/rule-new-variables-start-at-5.md) | operator_rule | high | 2026-11-05 |
| [Placement tests lead, reply rates lag: test before the replies fall](notes/rule-placement-leads-replies-lag.md) | operator_rule, operator_observation | high | 2026-11-11 |
| [Replacement is a multi-signal decision, never one number](notes/rule-replacement-is-multi-signal.md) | operator_rule | high | 2026-11-05 |
| [Opt-outs: reply-based for ordinary low-volume cold email, one-click where the rules require it](notes/rule-reply-opt-out.md) | provider_requirement, hypothesis | medium | 2026-11-06 |
| [Rest or replace: a recovery attempt has a cost, and it may fail](notes/rule-rest-or-replace.md) | operator_rule | medium | 2026-11-05 |
| [Personalised video and rich media: they can work, at a cost in volume and domain life](notes/rule-rich-media-tradeoff.md) | operator_rule | medium | 2026-11-05 |
| [One or two steps, then re-hit the list from other inboxes with new copy](notes/rule-short-sequences-and-rehits.md) | operator_rule | medium | 2026-11-05 |
| [Recipient spam reports burn domains and inboxes fastest: fix copy and list first](notes/rule-spam-reports-burn-fastest.md) | operator_rule | high | 2026-11-05 |
| [Recipients behind security gateways get their own campaign](notes/security-gateways.md) | operator_rule | medium | 2026-11-05 |
| [The daily pace per inbox, and why volume is an inbox count](notes/sending-pace-per-inbox.md) | operator_rule | high | 2026-11-15 |
| [25 subdomains on one aged domain: one admin console holds every inbox](notes/subdomain-fleets-concentration-risk.md) | operator_observation, dataset, provider_requirement, operator_rule | medium | 2026-11-23 |
| [A SURBL listing is common and, in our data, did not move replies](notes/surbl-listing-in-proportion.md) | dataset | high | 2026-11-05 |
| [Warmup after delivery: the sequencer's warmup runs, ours switches off](notes/warmup-after-delivery.md) | operator_rule | high | 2026-11-05 |
| [What the tools cannot see, and how to say so](notes/what-we-cannot-see.md) | operator_rule | high | 2026-11-05 |

notes.json holds the same notes as structured data.
